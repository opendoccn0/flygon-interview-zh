# 078：debug循环依赖的前置准备 🛠️

![](img/9b2ee4a8f6cfb9ab1b805f084ea59cf6_1.png)

在本节课中，我们将要学习如何为调试Spring框架中的循环依赖问题做准备。我们将重点理解Spring容器中用于解决循环依赖的三个核心缓存结构，并熟悉后续调试过程中需要关注的关键方法。

![](img/9b2ee4a8f6cfb9ab1b805f084ea59cf6_3.png)

## 缓存结构解析 🧱

![](img/9b2ee4a8f6cfb9ab1b805f084ea59cf6_5.png)

上一节我们介绍了循环依赖的背景，本节中我们来看看Spring内部用于管理Bean的三个核心Map结构，即我们常说的“三级缓存”。

下图展示了Spring源码中定义的三个关键Map结构。在原版源码中，这些字段是私有的，但为了便于讲解和调试，图中将其改为了公有。

![](img/9b2ee4a8f6cfb9ab1b805f084ea59cf6_7.png)

![](img/9b2ee4a8f6cfb9ab1b805f084ea59cf6_1.png)

以下是这三个Map结构的详细说明：

*   **一级缓存 (`singletonObjects`)**：用于存放完全初始化好的单例Bean。它是 `ConcurrentHashMap` 类型。
*   **二级缓存 (`earlySingletonObjects`)**：用于存放早期的Bean对象（已实例化但未完全初始化）。它也是 `ConcurrentHashMap` 类型。
*   **三级缓存 (`singletonFactories`)**：用于存放单例工厂对象 (`ObjectFactory`)。它是 `HashMap` 类型。

![](img/9b2ee4a8f6cfb9ab1b805f084ea59cf6_7.png)

## 缓存间的核心区别 🔍

了解了三级缓存分别是什么之后，我们来看看它们之间有哪些关键区别。

首先，线程安全性不同。一级和二级缓存使用 `ConcurrentHashMap`，是线程安全的。三级缓存使用 `HashMap`，是非线程安全的。这个区别源于它们各自在Bean创建流程中的角色和访问模式。

其次，也是最重要的区别，在于它们存储的内容。一级和二级缓存存储的是 **Object（对象）**，而三级缓存存储的是 **ObjectFactory（对象工厂）**。

`ObjectFactory` 是一个函数式接口。如果你接触过Lambda表达式，应该知道它可以作为一个方法参数传递。当方法需要一个 `ObjectFactory` 类型的参数时，我们可以传入一个Lambda表达式。这个表达式不会立即执行，只有在调用其 `getObject()` 方法时，其中定义的逻辑才会被执行。

```java
// ObjectFactory 是一个函数式接口
@FunctionalInterface
public interface ObjectFactory<T> {
    T getObject() throws BeansException;
}
```

理解 `ObjectFactory` 是理解三级缓存价值的关键。为了方便后续理解Bean的创建流程，我们可以用下图来模拟对象在三个缓存间的流转过程。初始时，所有缓存都是空的。

![](img/9b2ee4a8f6cfb9ab1b805f084ea59cf6_9.png)

## 调试预备：关键方法记忆 🧠

在开始实际调试代码之前，我们需要记住Bean创建生命周期中六个非常关键的方法名。在后续复杂的源码跟踪中，你无需逐行阅读所有代码，只需关注这六个方法的执行顺序即可。

以下是这六个关键方法：
1.  `getBean`
2.  `doGetBean`
3.  `createBean`
4.  `doCreateBean`
5.  `createBeanInstance`
6.  `populateBean`

请务必记住这些方法名。在调试时，当一个方法执行完毕后，你可以在代码中寻找下一个方法的调用入口。源码中可能存在一些“套娃”式的调用，这是正常现象，不必感到困惑。

## 示例代码与环境准备 💻

现在，让我们准备一个简单的示例来演示循环依赖。我创建了一个 `com.mashibing` 包，其中定义了两个类：`A` 和 `B`。

`A` 类非常简单，包含一个 `B` 类型的属性，并提供了对应的setter/getter方法、构造方法和toString方法。
`B` 类同样包含一个 `A` 类型的属性及对应的setter/getter方法。

在Spring的XML配置文件中，我定义了两个Bean：
*   Bean `a`，其属性 `b` 引用了Bean `b`。
*   Bean `b`，其属性 `a` 引用了Bean `a`。

这样就构成了一个典型的循环依赖场景。配置代码如下所示：

```xml
<bean id="a" class="com.mashibing.A">
    <property name="b" ref="b"/>
</bean>
<bean id="b" class="com.mashibing.B">
    <property name="a" ref="a"/>
</bean>
```

理解这段配置是后续调试的基础。接下来，我们就可以运行这个应用程序，并开始使用调试器来跟踪Spring是如何解决这个循环依赖问题的。

---

![](img/9b2ee4a8f6cfb9ab1b805f084ea59cf6_9.png)

本节课中我们一起学习了Spring解决循环依赖的前置知识。我们明确了**一级、二级、三级缓存** (`singletonObjects`, `earlySingletonObjects`, `singletonFactories`) 的定义与区别，特别是理解了 **`ObjectFactory`** 的作用。同时，我们记住了Bean创建流程中的**六个关键方法**，并准备好了一个存在循环依赖的**示例代码**。这些准备工作将帮助我们清晰地跟踪和理解Spring处理循环依赖的完整流程。