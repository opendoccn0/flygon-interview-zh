# 052：52、A到B循环依赖缓存优化源码讲解 🔄

在本节课中，我们将深入Spring框架源码，学习Spring如何利用其内置的“三级缓存”机制来解决Bean之间的循环依赖问题。我们将通过一个简单的A、B对象相互引用的例子，一步步跟踪源码执行流程，理解每个缓存的作用和Bean的创建、赋值过程。

---

## 概述

我们定义了两个简单的Java对象：`A`和`B`。`A`类中有一个`B`类型的属性，`B`类中有一个`A`类型的属性。在Spring容器启动时，这种相互引用会导致循环依赖。本节课将通过调试Spring源码，详细解析Spring是如何通过三级缓存机制优雅地解决这个问题的。

![](img/dec4d8336647e756ecfcac254901941b_1.png)

## 核心对象定义

![](img/dec4d8336647e756ecfcac254901941b_3.png)

首先，我们定义了两个核心对象。

```java
// A对象
public class A {
    private B b;
    // 省略setter/getter方法
}

![](img/dec4d8336647e756ecfcac254901941b_5.png)

![](img/dec4d8336647e756ecfcac254901941b_7.png)

// B对象
public class B {
    private A a;
    // 省略setter/getter方法
}
```

在Spring配置文件中，我们以XML方式配置了这两个Bean的相互引用。

## 调试起点：`refresh()`方法

![](img/dec4d8336647e756ecfcac254901941b_9.png)

![](img/dec4d8336647e756ecfcac254901941b_11.png)

上一节我们介绍了对象定义，本节中我们来看看Spring容器启动的核心流程。Spring容器的初始化始于`AbstractApplicationContext`类的`refresh()`方法。这个方法包含了13个关键步骤。

![](img/dec4d8336647e756ecfcac254901941b_13.png)

我们直接跳转到第12步：`finishBeanFactoryInitialization(beanFactory)`。这个方法的名字翻译过来是“完成Bean工厂的初始化”，其核心作用是**实例化所有剩余的非懒加载的单例Bean**。我们的A和B对象就是在这里开始创建的。

![](img/dec4d8336647e756ecfcac254901941b_15.png)

此时，我们可以检查BeanFactory中的三级缓存，它们都是空的：
*   **一级缓存 (`singletonObjects`)**: 存放完整的单例Bean。
*   **二级缓存 (`earlySingletonObjects`)**: 存放早期的Bean引用（半成品）。
*   **三级缓存 (`singletonFactories`)**: 存放创建Bean的工厂（Lambda表达式）。

![](img/dec4d8336647e756ecfcac254901941b_17.png)

![](img/dec4d8336647e756ecfcac254901941b_19.png)

## Bean创建流程：从A开始

![](img/dec4d8336647e756ecfcac254901941b_21.png)

![](img/dec4d8336647e756ecfcac254901941b_23.png)

Spring会遍历所有需要创建的Bean定义名称（`beanDefinitionNames`），在我们的例子中，集合里包含`["a", "b"]`。假设首先获取到的是`"a"`，于是开始创建A对象。

![](img/dec4d8336647e756ecfcac254901941b_25.png)

以下是创建A对象的关键方法调用链：

![](img/dec4d8336647e756ecfcac254901941b_27.png)

![](img/dec4d8336647e756ecfcac254901941b_29.png)

1.  **`getBean("a")`**: 尝试从容器获取名为`"a"`的Bean。
2.  **`doGetBean(...)`**: 实际执行获取Bean的逻辑。
3.  **`getSingleton("a")` (第一次调用)**: 尝试从缓存中获取A的单例对象。此时缓存为空，返回`null`。
4.  **`getSingleton("a", () -> createBean(...))` (第二次调用)**: 传入一个Lambda表达式（对象工厂），如果缓存没有，则执行它来创建Bean。
5.  **`createBean(...)`**: 创建Bean的模板方法。
6.  **`doCreateBean(...)`**: **实际执行创建Bean的核心方法**。
7.  **`createBeanInstance(...)`**: 在这个方法内部，Spring通过**反射** (`Constructor.newInstance()`) 实例化A对象，我们得到一个**半成品**对象（例如 `a@1573`），此时其`b`属性为`null`。

![](img/dec4d8336647e756ecfcac254901941b_31.png)

![](img/dec4d8336647e756ecfcac254901941b_33.png)

对象实例化后，一个**关键步骤**发生了：Spring执行了`addSingletonFactory(beanName, () -> getEarlyBeanReference(...))`。这个方法做了一件重要的事：

![](img/dec4d8336647e756ecfcac254901941b_35.png)

![](img/dec4d8336647e756ecfcac254901941b_37.png)

*   它将当前Bean的名称（`"a"`）和一个**Lambda表达式**（对象工厂）放入了**三级缓存**。
*   此时，三级缓存中存放的是`key="a", value=Lambda表达式`，**而不是A对象本身**。

![](img/dec4d8336647e756ecfcac254901941b_39.png)

![](img/dec4d8336647e756ecfcac254901941b_41.png)

## 属性填充与触发B的创建

A对象实例化后，下一步是进行属性填充，即调用`populateBean(...)`方法。Spring会解析A的依赖，发现它有一个类型为`B`的属性`b`。

在解析属性值`b`时，Spring发现它引用了一个名为`"b"`的Bean，于是流程再次回到起点：

1.  **`getBean("b")`**: 尝试获取B对象。
2.  同样的流程开始：`doGetBean` -> `getSingleton("b")`（缓存无）-> `createBean` -> `doCreateBean`。
3.  在`doCreateBean`中，通过反射实例化B对象（例如 `b@2171`），其`a`属性为`null`。
4.  同样，将`("b", Lambda表达式)`放入**三级缓存**。

接着，Spring开始为B对象的属性`a`赋值，于是第三次调用`getBean("a")`。

## 三级缓存发挥作用：解决循环依赖

第三次调用`getBean("a")`时，流程再次进入`getSingleton("a")`方法。这次情况不同了：

![](img/dec4d8336647e756ecfcac254901941b_43.png)

1.  **一级缓存 (`singletonObjects`)**：没有A（因为A还未完全创建好）。
2.  **二级缓存 (`earlySingletonObjects`)**：没有A。
3.  **三级缓存 (`singletonFactories`)**：**找到了key为`"a"`的Lambda表达式工厂**。

![](img/dec4d8336647e756ecfcac254901941b_45.png)

Spring会执行这个Lambda表达式（即`getEarlyBeanReference(...)`方法）。这个方法可能会对早期的A对象（半成品）进行一些处理（例如应用AOP代理），然后将其返回。

**紧接着，Spring做了一个重要操作**：
*   将这个从三级缓存工厂获取到的**早期A对象引用（半成品）**放入**二级缓存**。
*   同时，将`"a"`对应的工厂从**三级缓存中移除**。

至此，`getBean("a")`调用成功返回了A对象的早期引用（`a@1573`，`b`属性仍为`null`）。这个对象被设置给了B对象的`a`属性。于是，B对象完成了属性填充和后续初始化，成为一个**成品Bean**。

![](img/dec4d8336647e756ecfcac254901941b_47.png)

B对象创建完成后，Spring执行`addSingleton("b", bObject)`，将完整的B对象放入**一级缓存**，并清理二、三级缓存中关于`"b"`的记录。

![](img/dec4d8336647e756ecfcac254901941b_49.png)

## 完成A的创建

![](img/dec4d8336647e756ecfcac254901941b_51.png)

![](img/dec4d8336647e756ecfcac254901941b_53.png)

B对象创建完毕并返回后，最初为A对象属性`b`赋值的流程得以继续。此时，`getBean("b")`会直接从**一级缓存**中拿到完整的B对象，并将其设置给A对象的`b`属性。

![](img/dec4d8336647e756ecfcac254901941b_55.png)

A对象随之完成属性填充和初始化，也成为一个**成品Bean**。最后，Spring执行`addSingleton("a", aObject)`，将完整的A对象放入**一级缓存**，并清理相关缓存。

当Spring遍历到第二个Bean名称`"b"`时，发现它已存在于一级缓存，便直接返回，不再重复创建。

![](img/dec4d8336647e756ecfcac254901941b_57.png)

## 核心流程与缓存状态总结

以下是整个过程中，三级缓存状态变化的可视化总结：

![](img/dec4d8336647e756ecfcac254901941b_59.png)

```mermaid
graph TD
    subgraph “创建A对象 (a@1573)”
        A1[实例化A] --> A2[**三级缓存**: 存入 (a, Lambda)]
        A2 --> A3[为属性b赋值 getBean('b')]
    end

    subgraph “创建B对象 (b@2171)”
        B1[实例化B] --> B2[**三级缓存**: 存入 (b, Lambda)]
        B2 --> B3[为属性a赋值 getBean('a')]
    end

    subgraph “解决依赖”
        C1[**getBean('a')**] --> C2{查询缓存}
        C2 -->|一级: 无| C3{二级: 无}
        C3 -->|三级: 有 Lambda| C4[执行Lambda<br/>获取早期A对象]
        C4 --> C5[**二级缓存**: 存入 (a, a@1573)]
        C5 --> C6[**三级缓存**: 移除 (a, Lambda)]
        C6 --> C7[返回早期A对象给B]
    end

    subgraph “完成创建”
        D1[B对象完成初始化] --> D2[**一级缓存**: 存入 (b, b@2171)]
        D2 --> D3[清理b的二/三级缓存]
        D3 --> D4[A对象获得b， 完成初始化]
        D4 --> D5[**一级缓存**: 存入 (a, a@1573)]
        D5 --> D6[清理a的二/三级缓存]
    end

    A3 --> B1
    B3 --> C1
    C7 --> D1
```

![](img/dec4d8336647e756ecfcac254901941b_61.png)

![](img/dec4d8336647e756ecfcac254901941b_63.png)

![](img/dec4d8336647e756ecfcac254901941b_65.png)

**各级缓存的核心职责**：
*   **一级缓存 (`singletonObjects`)**：**成品仓库**。存放完全初始化好的单例Bean，是最终被应用使用的Bean。
*   **二级缓存 (`earlySingletonObjects`)**：**半成品中转站**。存放从三级缓存工厂中取出的早期Bean引用（可能被代理包装过），用于解决循环依赖，避免重复创建代理。
*   **三级缓存 (`singletonFactories`)**：**工厂仓库**。存放创建Bean的工厂对象（Lambda）。它的存在不仅是为了检测循环依赖，更重要的是**保证在出现循环依赖时，AOP代理逻辑只执行一次**，并且最终 everywhere 使用的是同一个代理对象。

![](img/dec4d8336647e756ecfcac254901941b_67.png)

![](img/dec4d8336647e756ecfcac254901941b_69.png)

## 总结

![](img/dec4d8336647e756ecfcac254901941b_71.png)

![](img/dec4d8336647e756ecfcac254901941b_73.png)

![](img/dec4d8336647e756ecfcac254901941b_75.png)

![](img/dec4d8336647e756ecfcac254901941b_77.png)

本节课我们一起学习了Spring解决循环依赖的核心机制——三级缓存。我们通过调试源码，完整跟踪了A和B两个相互依赖的Bean的创建过程：

1.  **实例化与缓存工厂**：Bean实例化后，将其工厂放入三级缓存。
2.  **属性填充触发依赖查找**：给属性赋值时，会触发对依赖Bean的查找 (`getBean`)。
3.  **循环依赖的解决**：当发生循环依赖时，通过三级缓存中的工厂提前暴露一个“早期引用”（半成品），放入二级缓存，供其他Bean使用，从而打破循环。
4.  **完成创建与缓存升级**：依赖注入完成后，Bean初始化结束，从二级缓存升级到一级缓存（成品）。

![](img/dec4d8336647e756ecfcac254901941b_79.png)

![](img/dec4d8336647e756ecfcac254901941b_81.png)

理解这个流程的关键在于把握**“对象实例化”与“属性赋值/初始化”是分开的**，以及**三级缓存如何在不同的时间点存放和提供不同状态的Bean引用**。这套机制优雅地解决了单例Bean的循环依赖问题，是Spring框架设计精妙的体现。