# Spring源码解读：03：Spring的生命周期源码解读 🧬

在本节课中，我们将深入探讨Spring框架的核心——IOC容器的生命周期。我们将通过分析源码设计思想，理解Spring如何管理Bean的创建、初始化及销毁过程，并掌握其背后强大的扩展机制。

## 概述 📋

Spring框架的强大之处在于其高度可扩展的设计。理解其生命周期，意味着我们能够在其各个关键节点进行干预和定制。本节课将从宏观设计图入手，逐步拆解Spring容器初始化的每一步，并揭示其背后的核心接口与设计模式。

## 框架设计的核心：扩展性 🔧

上一节我们介绍了Spring容器的宏观流程，本节中我们来看看其设计的首要原则。

想要成为一个优秀的框架，首先必须考虑**扩展性**。这一点至关重要。许多同学难以理解框架的精髓，往往就在于此。

有了扩展性作为基础，我们可以思考：Spring提供了哪些扩展点？回顾上面的设计图，可以总结出以下几点：

以下是Spring提供的核心扩展方式：

1.  **在对象创建之前**，能够添加某些功能。
2.  **在容器初始化之前**，能够添加某些功能。
3.  可以在**不同的阶段**发出不同的事件，从而完成一些功能。
4.  **抽象出一堆接口**来帮助扩展。

因此，这里需要理解的核心思想是：**面向接口编程**。理解这张图，就能把握这些设计要点的含义。

第三点对应的是监听器，即**观察者模式**。通过该模式，我们就能在对象初始化完成之后、完成之前等时机发出事件，进而完成各种功能。

![](img/98d6577cc2279e975f4be8a9076f232d_1.png)

![](img/98d6577cc2279e975f4be8a9076f232d_2.png)

## IOC容器的演变与核心 🏗️

在深入更复杂的生命周期图之前，我们需要明确IOC的核心是什么。

![](img/98d6577cc2279e975f4be8a9076f232d_4.png)

**IOC的核心**是通过**反射**来创建和操作对象。但理解IOC，还需要了解容器的发展历程：

1.  **直接创建**：最初，需要对象时直接使用 `new` 关键字实例化，由JVM负责垃圾回收。
2.  **工厂模式**：后来，通过工厂模式（如 `getInstance()` 方法）来创建对象，但仍需依赖工厂类。
3.  **IOC容器**：最终演变为Spring容器，它结合了**反射**和**工厂**模式来完成所有操作。

在Spring中，你几乎不需要自己 `new` 对象。一个可能的例外是在 `FactoryBean` 接口的 `getObject()` 方法中，但初学者通常不会直接使用。我们一般将Bean的定义信息交给Spring容器，由它负责实例化、属性赋值等一系列操作。

## 详尽的Spring生命周期图解读 🗺️

下面，我们将之前简化的生命周期图进行细化，它包含了Spring内部非常多的组件和交互。

无论你使用XML配置文件、注解还是配置类（如Spring Boot中的 `@Configuration`），最终目的都是将Bean的配置信息读取出来。读取时，需要一个抽象层。

这个抽象层对应的关键接口是 **`BeanDefinitionReader`**。它是一个非常重要的接口，用于加载配置信息。

读取到的配置信息最初只是一些字符串。Spring会对其进行解析，最终转换为 **Bean的定义信息（BeanDefinition）**。

获得Bean的定义信息后，下一步是实例化。但实例化并非直接进行，因为我们已经不再使用 `new` 关键字，而是通过**反射**。

反射创建对象的代码很简单，例如：
```java
// Java 8 方式
Class clazz = ...;
Object obj = clazz.newInstance();

// Java 9+ 方式
Constructor<?> constructor = clazz.getConstructor();
Object obj = constructor.newInstance();
```
然而，在真正调用 `newInstance()` 之前，Spring会执行一系列操作。这就是我们之前提到的 **`BeanPostProcessor`** 接口发挥作用的地方。

这些 `BeanPostProcessor` 构成了一个处理链，贯穿Bean的实例化过程。我们可以将其理解为在Bean生命周期中插入的“增强器”。

这里需要对对象进行区分：
*   **普通对象**：我们自己定义的Bean。
*   **Spring容器对象**：Spring框架内部使用的对象，例如实现了 `BeanPostProcessor` 接口的类本身也是由容器管理的Bean。

## 工厂方法的介入与更深层的扩展 ⚙️

从Bean定义信息到实例化对象，似乎缺少一个环节。这个环节就是**工厂**。

所有的实例化逻辑实际上都封装在工厂方法中。这个“对象工厂”的核心接口就是 **`BeanFactory`**。它是Spring容器最顶层的父接口。

![](img/98d6577cc2279e975f4be8a9076f232d_6.png)

`BeanFactory` 读取Bean定义信息，通过反射生成对象，并经过一系列 `BeanPostProcessor` 的处理。但请注意，在工厂方法执行**之前**，还有一个扩展点。

![](img/98d6577cc2279e975f4be8a9076f232d_7.png)

这个扩展点允许我们在工厂创建Bean的实例**之前**，对Bean的定义信息（`BeanDefinition`）进行修改或添加。对应的接口是 **`BeanFactoryPostProcessor`**。

因此，完整的流程是：`BeanDefinitionReader` -> `BeanDefinition` -> `BeanFactoryPostProcessor` (修改定义) -> `BeanFactory` (实例化) -> `BeanPostProcessor` (处理实例)。

![](img/98d6577cc2279e975f4be8a9076f232d_9.png)

`BeanPostProcessor` 接口主要提供两个方法：`postProcessBeforeInitialization` (初始化前) 和 `postProcessAfterInitialization` (初始化后)。虽然名字包含“Post”，但它涵盖了前置和后置处理。

![](img/98d6577cc2279e975f4be8a9076f232d_11.png)

## 观察者模式：事件监听器 👂

在整个生命周期中，还有一个至关重要的机制：**事件监听器**（观察者模式）。

![](img/98d6577cc2279e975f4be8a9076f232d_13.png)

如果想在容器的不同阶段执行不同的操作，可以通过监听器来实现。Spring会在初始化过程的各个关键节点发布不同类型的事件（如 `ContextRefreshedEvent`）。监听器扮演着底层基石的角色，理解了它，才能明白许多扩展功能的实现原理。

## 特殊的工厂Bean：FactoryBean 🛠️

除了主流程，Spring还提供了一个特殊的接口：**`FactoryBean`**。

`FactoryBean` 接口非常简单，主要包含三个方法：
*   `T getObject()`：返回工厂创建的对象。
*   `boolean isSingleton()`：判断对象是否是单例。
*   `Class<?> getObjectType()`：获取对象类型。

它的核心目的同样是**扩展**。它允许用户实现复杂的对象创建逻辑。例如，在 Spring Cloud 等框架的很多组件中，都广泛使用了 `FactoryBean`。

## 总结 🎯

本节课我们一起学习了Spring IOC容器的完整生命周期：

![](img/98d6577cc2279e975f4be8a9076f232d_15.png)

![](img/98d6577cc2279e975f4be8a9076f232d_17.png)

1.  **设计核心**：理解了**扩展性**是Spring框架设计的首要原则，并通过面向接口编程实现。
2.  **流程拆解**：从配置读取（`BeanDefinitionReader`）、解析（`BeanDefinition`）、工厂前处理（`BeanFactoryPostProcessor`）、实例化（`BeanFactory`）、到Bean处理（`BeanPostProcessor`），梳理了Bean从定义到诞生的每一步。
3.  **关键机制**：认识了**观察者模式**（事件监听器）在生命周期中的基石作用，以及**`FactoryBean`** 作为一种特殊扩展方式的用途。

![](img/98d6577cc2279e975f4be8a9076f232d_19.png)

掌握这张生命周期图，你就掌握了Spring容器运作的脉络，能够在合适的扩展点介入，实现强大的定制功能。