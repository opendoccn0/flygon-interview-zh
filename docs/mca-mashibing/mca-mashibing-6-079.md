# 079：循环依赖的详细debug过程 🐛

在本节课中，我们将通过一个具体的例子，一步步地调试Spring框架处理循环依赖的源码。我们将重点关注`A`和`B`两个相互依赖的Bean是如何被创建、初始化并放入不同级别缓存的。通过这个过程，你将清晰地理解Spring解决循环依赖的核心机制。

---

## 概述与准备工作

我们从一个简单的配置文件开始，其中定义了`A`和`B`两个Bean，它们互相持有对方的引用。选择配置文件方式讲解，是因为它是最原始、功能最完善的方式。理解了最麻烦的配置文件方式，再看注解或配置类就会非常轻松。

以下是配置文件的核心内容：
```xml
<bean id="a" class="com.example.A">
    <property name="b" ref="b"/>
</bean>
<bean id="b" class="com.example.B">
    <property name="a" ref="a"/>
</bean>
```

我们通过调试模式启动应用程序，并进入`AbstractApplicationContext`的`refresh()`方法。这个方法包含了容器初始化的完整流程。

上一节我们介绍了调试的起点，本节中我们来看看创建Bean对象的具体过程。

---

## 核心流程：A对象的创建与属性填充

### 1. 进入Bean创建流程

在`refresh()`方法中，我们直接跳转到`finishBeanFactoryInitialization`方法，这里是真正开始创建单例Bean的地方。此时，三个缓存（一级、二级、三级）都是空的。

我们点`F7`进入`getBean`方法，这是获取Bean的入口。

### 2. 尝试获取A对象

进入`doGetBean`方法，这是实际干活的方法。首先，它会调用`getSingleton(beanName)`尝试从缓存中获取A对象。

此时缓存为空，获取结果为`null`。这意味着必须创建A对象。

![](img/d71b80a7a029086b6f994403a1997669_1.png)

### 3. 开始创建A对象

我们找到`createBean`方法并进入，接着进入`doCreateBean`方法。在这里，我们终于到达了实际创建Bean实例的逻辑。

在`createBeanInstance`方法中，我们通过反射创建出了A对象的实例，我们称之为 `a@1655`。此时，它的`b`属性是`null`。

**关键点**：此时只是实例化了对象（分配了内存），还没有进行属性赋值（依赖注入）。

### 4. 提前暴露引用（解决循环依赖的关键）

在属性填充`populateBean`之前，有一个至关重要的操作：`addSingletonFactory`。

我们点`F7`进入这个方法。它的作用是将一个`ObjectFactory`（Lambda表达式）放入**三级缓存**。

以下是核心代码逻辑：
```java
// 在 DefaultSingletonBeanRegistry 类中
protected void addSingletonFactory(String beanName, ObjectFactory<?> singletonFactory) {
    synchronized (this.singletonObjects) {
        if (!this.singletonObjects.containsKey(beanName)) {
            // 放入三级缓存
            this.singletonFactories.put(beanName, singletonFactory);
            // 从二级缓存移除（此时本来就是空的）
            this.earlySingletonObjects.remove(beanName);
            this.registeredSingletons.add(beanName);
        }
    }
}
```

**请注意**：放入三级缓存的**不是A对象本身**，而是一个能**生产A对象（可能是原始对象，也可能是代理对象）的工厂（Lambda表达式）**。

此时，三级缓存的状态是：`key="a", value=ObjectFactory (Lambda表达式)`。

### 5. 为A对象填充属性（触发B对象的创建）

接下来，执行`populateBean`方法，开始为A对象的属性赋值。A只有一个属性`b`。

在解析属性值`b`时，Spring发现它引用的是另一个Bean `b`。因此，它需要去获取B对象。

这触发了第二次`getBean(“b”)`调用。整个流程开始“套娃”，步骤与创建A时一模一样。

---

## 核心流程：B对象的创建与属性填充

### 1. 创建B对象实例

同样地，经过`doGetBean` -> `createBean` -> `doCreateBean` -> `createBeanInstance`，我们创建出了B对象的实例 `b@1995`。此时，它的`a`属性是`null`。

### 2. 提前暴露B的引用

同样地，在填充B的属性之前，会执行`addSingletonFactory`，将B的`ObjectFactory`放入**三级缓存**。

此时，三级缓存的状态是：同时存在`a`和`b`两个`ObjectFactory`。

### 3. 为B对象填充属性（再次获取A对象）

执行`populateBean`，开始为B对象的属性`a`赋值。这触发了第三次`getBean(“a”)`调用。

---

## 核心流程：解决循环依赖的关键步骤

### 1. 从缓存中获取A对象

这次调用`getBean(“a”)`，会再次执行`getSingleton(beanName)`。此时的流程与之前不同：

1.  **一级缓存（成品池）**：没有A对象。
2.  **二级缓存（早期暴露对象池）**：没有A对象。
3.  **三级缓存（对象工厂池）**：**有值！** 取出来的是之前放入的`ObjectFactory`。

### 2. 执行对象工厂，获取早期引用

Spring会执行这个`ObjectFactory`的`getObject()`方法。这个方法内部会调用`getEarlyBeanReference`。

`getEarlyBeanReference`是决定返回**原始对象**还是**代理对象**的关键：
*   如果A Bean被AOP切面代理，这里会返回一个代理对象。
*   在我们的简单配置中，A没有代理，所以这里直接返回原始的 `a@1655` 对象。

**重要结论**：此时获取到的A对象，其`b`属性仍然是`null`，是一个**半成品**。

### 3. 将半成品A放入二级缓存

获取到早期引用（半成品A对象）后，Spring会做两件事：
1.  将这个半成品A对象 `a@1655` 放入**二级缓存**。
2.  将A对应的`ObjectFactory`从**三级缓存**中**删除**。

**为什么删除三级缓存？** 因为查找顺序是 一级 -> 二级 -> 三级。既然二级缓存中已经有了（即使是半成品），就没有必要再保留三级缓存中的工厂了。这也解释了为什么三级缓存容量通常很小。

此时状态：
*   一级缓存：空
*   二级缓存：`key="a", value=a@1655 (半成品)`
*   三级缓存：`key="b", value=ObjectFactory`

### 4. 完成B对象的属性赋值与初始化

现在，B对象成功获取到了A对象（虽然是半成品），并完成了属性`a`的赋值。接着，B对象继续执行后续的初始化步骤（如`InitializingBean`接口调用），最终成为一个**成品**。

B对象初始化完成后，会被放入**一级缓存**。同时，从二级和三级缓存中删除B相关的条目。

此时状态：
*   一级缓存：`key="b", value=b@1995 (成品)`
*   二级缓存：`key="a", value=a@1655 (半成品)`
*   三级缓存：空

---

## 核心流程：完成A对象的创建

### 1. 回溯并完成A的属性赋值

B对象创建完成后，程序逻辑回溯到为A对象属性`b`赋值的环节。此时，我们已经能从一级缓存中获取到**成品B对象** `b@1995`。

于是，A对象的属性`b`被成功赋值。

### 2. 完成A的初始化并放入一级缓存

A对象接着完成自己的后续初始化，最终也成为一个**成品**。随后，A对象被放入**一级缓存**，并从二级缓存中删除。

最终状态：
*   一级缓存：`key="a", value=a@1655 (成品)`， `key="b", value=b@1995 (成品)`
*   二级缓存：空
*   三级缓存：空

### 3. 处理集合中剩余的Bean名

别忘了，最开始的Bean名称集合里还有`b`。当流程再次尝试获取`b`时，会直接从**一级缓存**中拿到成品B对象，无需再次创建。

至此，整个循环依赖的创建流程全部结束。

---

## 总结与核心要点

本节课中我们一起学习了Spring解决循环依赖的完整调试过程。让我们总结一下最关键的几个要点：

1.  **三级缓存的作用**：
    *   **一级缓存（SingletonObjects）**：存放完全初始化好的**成品Bean**。
    *   **二级缓存（EarlySingletonObjects）**：存放提前暴露的**半成品Bean**（已实例化，但未完成属性填充和初始化）。
    *   **三级缓存（SingletonFactories）**：存放能生产Bean的**对象工厂（ObjectFactory）**。这是解决循环依赖和**支持AOP代理**的关键。

2.  **解决循环依赖的流程**：核心在于**提前暴露引用**。在对象实例化后、属性填充前，就将一个能生产该对象的工厂放入三级缓存。当发生循环依赖时，依赖方可以通过这个工厂获取到对方的早期引用（可能是原始对象或代理对象），从而打破循环。

3.  **为什么需要三级缓存，而不是两级？** 关键在于**AOP代理**。如果只有二级缓存，存放实例化后的对象，那么对于需要AOP代理的Bean，提前暴露的就只能是原始对象，最终放入容器的也是原始对象，这与Spring AOP的语义不符。通过三级缓存中的`ObjectFactory`，Spring可以在`getEarlyBeanReference`方法中有机会返回一个代理对象，确保最终注入的和容器里的是同一个代理对象。

![](img/d71b80a7a029086b6f994403a1997669_3.png)

4.  **“套娃”式调用**：整个处理流程是高度一致的递归调用。理解了一个Bean的创建流程，就基本理解了所有。

![](img/d71b80a7a029086b6f994403a1997669_5.png)

通过这次详细的调试，你应该对Spring如何优雅地解决循环依赖有了深刻的理解。记住这个核心：**实例化 -> 提前暴露工厂 -> 属性填充（可能触发依赖Bean的创建）-> 初始化 -> 放入成品池**。