# 039：循环依赖的详细Debug过程 🔍

在本节课中，我们将通过一步步Debug源码的方式，深入理解Spring框架是如何解决Bean之间循环依赖问题的。我们将重点关注三级缓存（`singletonObjects`、`earlySingletonObjects`、`singletonFactories`）在创建Bean实例过程中的作用与交互逻辑。

---

## 概述与准备工作

我们从一个简单的配置文件开始，其中定义了两个相互依赖的Bean：A和B。通过分析最原始的XML配置方式，可以最清晰地理解Spring容器底层的处理逻辑，这有助于后续理解注解和配置类等更高级的用法。

以下是测试代码的核心配置：
```xml
<bean id="a" class="com.example.A">
    <property name="b" ref="b"/>
</bean>
<bean id="b" class="com.example.B">
    <property name="a" ref="a"/>
</bean>
```

我们启动应用程序并开始Debug。首先进入`AbstractApplicationContext`的`refresh()`方法，这是容器初始化的核心入口。我们跳过前期的准备工作（如环境初始化、监听器设置），直接进入`finishBeanFactoryInitialization`方法，这里才开始真正创建单例Bean。

---

## 开始创建A对象

当Spring开始创建Bean时，它会将需要创建的Bean名称（此处是“a”和“b”）放入一个集合中。创建顺序并不固定，本例中首先尝试创建A对象。

在创建任何对象之前，Spring都会先尝试从容器中获取。这触发了第一个关键方法调用。

### 关键方法调用链

以下是创建A对象过程中的核心方法调用序列：

1.  **`getBean(“a”)`**： 尝试从容器获取名为“a”的Bean。
2.  **`doGetBean(“a”)`**： 实际执行获取逻辑的方法。在Spring源码中，以`do`开头的方法通常是实际干活的。
3.  **`getSingleton(“a”)`**： 尝试从三级缓存中获取A的单例对象。此时缓存为空，返回`null`。
4.  **`createBean(“a”)`**： 由于缓存中没有，决定创建A对象。
5.  **`doCreateBean(“a”)`**： 实际创建Bean实例的方法。

进入`doCreateBean`方法后，流程分为几个关键阶段。

---

## A对象的实例化与提前暴露

在`doCreateBean`方法内部，首先调用`createBeanInstance`方法。

### 实例化A对象

此方法通过反射调用构造器，创建出A对象的原始实例。我们将其记为 **`a@1655`**。此时，它的属性`b`是`null`。
```java
// 伪代码表示实例化
A a@1655 = new A(); // 此时 a@1655.b == null
```
这个阶段对应图中“实例化A对象”的步骤，此时对象是“半成品”。

### 将A的ObjectFactory加入三级缓存

实例化之后、属性填充（`populateBean`）之前，Spring执行了一个至关重要的操作：`addSingletonFactory`。

以下是该操作的核心代码逻辑：
```java
// lambda表达式，即ObjectFactory
ObjectFactory<?> singletonFactory = () -> getEarlyBeanReference(beanName, bean);
// 放入三级缓存 singletonFactories
this.singletonFactories.put(beanName, singletonFactory);
```
**这意味着：**
*   **Key**： Bean的名称 “a”。
*   **Value**： 不是一个Bean对象，而是一个**Lambda表达式（ObjectFactory）**。这个工厂对象能在后续被调用，用于返回A的早期引用（可能是原始对象，也可能是代理对象）。

执行完这一步后，三级缓存中存放了`(“a”, ObjectFactory)`。随后，Spring会清理二级缓存中关于“a”的条目（此时为空）。

---

## 为A对象填充属性B

接下来，Spring调用`populateBean(“a”)`方法，开始为`a@1655`的属性赋值。它发现属性`b`需要注入。

### 解析属性B的引用

Spring解析出属性`b`对应的Bean名称是“b”。为了完成注入，它需要去获取B对象。于是，流程进入了**第一次“套娃”**。

它再次调用`getBean(“b”)`，这开启了与创建A对象**完全相同的流程**：
1.  `getBean(“b”)` -> `doGetBean(“b”)`
2.  调用`getSingleton(“b”)`，缓存中无B对象。
3.  决定`createBean(“b”)` -> `doCreateBean(“b”)`。
4.  实例化B对象，得到 **`b@1995`**，其属性`a`为`null`。
5.  同样地，在属性填充前，将B的ObjectFactory放入三级缓存：`(“b”, ObjectFactory)`。

此时，三级缓存中有两个条目：`(“a”, ObjectFactory)` 和 `(“b”, ObjectFactory)`。

---

## 为B对象填充属性A

现在，Spring要为`b@1995`的属性`a`赋值。它再次解析出需要注入名为“a”的Bean。

### 第二次尝试获取A对象

流程第三次进入`getBean(“a”)` -> `doGetBean(“a”)` -> `getSingleton(“a”)`。

这次，在`getSingleton`方法中，事情发生了变化：
1.  从一级缓存`singletonObjects`获取，没有。
2.  判断A正在创建中（`isSingletonCurrentlyInCreation(“a”)` 为 `true`）。
3.  从二级缓存`earlySingletonObjects`获取，没有。
4.  **从三级缓存`singletonFactories`获取，成功得到之前存放的ObjectFactory**。

### 调用ObjectFactory获取早期引用

Spring调用`ObjectFactory.getObject()`，这实际执行了`getEarlyBeanReference(“a”, a@1655)`方法。

此方法的核心作用是**决定返回A的原始对象还是代理对象**：
*   如果A被AOP切面代理，这里会创建并返回代理对象。
*   本例中A没有代理，因此直接返回原始对象 **`a@1655`**。

### 升级缓存：从三级到二级

![](img/88a145177bb8fd83c438ea8bbf888cfd_1.png)

获取到A的早期引用（`a@1655`）后，Spring立即执行两个操作：
1.  **放入二级缓存**： `this.earlySingletonObjects.put(“a”, a@1655)`。
2.  **移除三级缓存**： `this.singletonFactories.remove(“a”)`。

![](img/88a145177bb8fd83c438ea8bbf888cfd_3.png)

**为什么这样做？**
因为查找顺序是 一级 -> 二级 -> 三级。既然二级缓存中已经有了A的引用（即使是半成品），就没有必要再保留三级缓存中的工厂对象了。这保证了后续再需要A的早期引用时，能直接从二级缓存快速获取。

此时，A对象（半成品`a@1655`）正式被“提前暴露”给了其他Bean（这里是B）。

---

## 完成B对象的创建

现在，`getBean(“a”)`成功返回了半成品`a@1655`。Spring将其注入到`b@1995`的属性`a`中。

至此，B对象的所有属性都赋值完毕，`b@1995`变成了一个**成品对象**。Spring执行后续的初始化回调（如`InitializingBean`）后，将B对象放入**一级缓存**，并清理其二、三级缓存中的记录：
```java
// 放入一级缓存
this.singletonObjects.put(“b”, b@1995);
// 清理记录
this.earlySingletonObjects.remove(“b”);
this.singletonFactories.remove(“b”);
```

---

![](img/88a145177bb8fd83c438ea8bbf888cfd_5.png)

## 完成A对象的创建

B对象创建完成后，流程逐级返回到最初为A属性赋值的上下文。此时，`getBean(“b”)`返回了成品对象`b@1995`。Spring将其注入到`a@1655`的属性`b`中。

![](img/88a145177bb8fd83c438ea8bbf888cfd_7.png)

现在，A对象也变成了**成品对象**：`a@1655.b = b@1995`，且`b@1995.a = a@1655`。循环依赖成功解决。

同样地，Spring执行A的后续初始化，并将其放入**一级缓存**，清理相关缓存：
```java
this.singletonObjects.put(“a”, a@1655);
this.earlySingletonObjects.remove(“a”); // 移除二级缓存中的半成品
// 三级缓存在之前已被移除
```

---

## 流程收尾

最初启动时，Bean名称集合中还有“b”。Spring再次调用`getBean(“b”)`，此时直接从**一级缓存**`singletonObjects`中获取到成品`b@1995`，无需再次创建。

至此，整个容器初始化完成，所有Bean创建完毕。

---

## 核心总结与图解

本节课我们通过Debug，详细追踪了Spring解决循环依赖“A依赖B，B依赖A”的完整过程。其核心机制可总结为以下三点：

1.  **三级缓存分工明确**：
    *   **一级缓存 `singletonObjects`**： 存放完全初始化好的**成品Bean**。
    *   **二级缓存 `earlySingletonObjects`**： 存放提前暴露的**半成品Bean**（已实例化，未填充属性）。
    *   **三级缓存 `singletonFactories`**： 存放生成Bean早期引用（可能是代理）的**工厂对象**。

2.  **解决流程核心步骤**：
    *   实例化A -> 将A的工厂放入三级缓存 -> 为A填充属性B -> 触发创建B。
    *   实例化B -> 将B的工厂放入三级缓存 -> 为B填充属性A -> **从三级缓存获取A的工厂，得到A的早期引用（半成品）并升级到二级缓存** -> 完成B的创建，B成品放入一级缓存。
    *   为A注入已完成的B -> 完成A的创建，A成品放入一级缓存。

3.  **使用ObjectFactory（三级缓存）的关键原因**：
    *   并非直接暴露半成品实例，而是通过工厂对象`getEarlyBeanReference`来返回引用。这为AOP等**创建代理对象**提供了入口。如果需要代理，工厂返回的是代理对象；如果不需要，则返回原始对象。这种设计确保了依赖注入的最终一致性，无论是普通对象还是代理对象，其他Bean拿到的都是最终形态。

下图清晰地展示了整个过程中，对象在缓存间的流转状态：

![](img/88a145177bb8fd83c438ea8bbf888cfd_9.png)

![](img/88a145177bb8fd83c438ea8bbf888cfd_13.png)

![](img/88a145177bb8fd83c438ea8bbf888cfd_11.png)

通过本次学习，你不仅了解了循环依赖的解决流程，更重要的是理解了Spring三级缓存设计的精妙之处，它是保证Spring IoC容器在应对复杂依赖关系时仍能正确、高效工作的基石。