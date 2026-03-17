# 146：Spring框架中使用的设计模式有哪些

![](img/99c074510f5ef1ad2fcef733a6fb3fac_0.png)

在本节课中，我们将学习一道来自百度的经典面试题：Spring框架中使用了哪些设计模式？这道题对应高级开发工程师岗位，薪资范围在30K左右。我们将逐一解析Spring框架中应用的各种设计模式，并了解其具体实现。

## 简单工厂模式 🏭

上一节我们介绍了课程概述，本节中我们来看看第一个设计模式：简单工厂模式。

![](img/99c074510f5ef1ad2fcef733a6fb3fac_2.png)

在Spring框架中，简单工厂模式主要体现在 `BeanFactory` 接口上。`BeanFactory` 根据传入的唯一标识（例如Bean的名称）来获取Bean对象。需要注意的是，Bean的创建时机（是在传入参数后创建，还是在传入参数前创建）需要根据具体的配置和上下文来决定。

## 工厂方法模式 🔧

![](img/99c074510f5ef1ad2fcef733a6fb3fac_4.png)

了解了简单工厂模式后，我们接下来看看工厂方法模式。

![](img/99c074510f5ef1ad2fcef733a6fb3fac_6.png)

Spring中的工厂方法模式对应 `FactoryBean` 接口。任何实现了 `FactoryBean` 接口的Bean，都被称为工厂Bean。其特点是，当Spring使用 `getBean()` 方法调用获取该Bean时，会自动调用其 `getObject()` 方法。因此，返回的并不是 `FactoryBean` 本身，而是 `getObject()` 方法所返回的对象。

## 单例模式 ⚙️

在Spring的依赖注入中，Bean实例默认是单例的。这一特性的实现发生在 `AbstractBeanFactory` 的 `getBean` 方法中，该方法内部会调用 `getSingleton` 方法来创建或获取Bean的单例实例。

![](img/99c074510f5ef1ad2fcef733a6fb3fac_8.png)

## 适配器模式 🔌

Spring MVC框架中广泛使用了适配器模式，主要体现在 `HandlerAdapter` 上。`HandlerAdapter` 使得对 `Handler`（处理器）的扩展变得更加容易。开发者只需要增加一个新的 `Handler` 和一个对应的 `HandlerAdapter` 实现即可。Spring定义了一个适配器接口，使得每一种 `Controller` 都有一种对应的适配器实现类。这个适配器会代替 `Controller` 执行相应的方法，从而在扩展 `Controller` 时，只需增加新的适配器类就能完成Spring MVC的扩展。

![](img/99c074510f5ef1ad2fcef733a6fb3fac_10.png)

## 装饰器模式 🎁

Spring框架中也使用了装饰器模式（或称包装器模式）。在类名上有两种体现：一种是类名中包含 `Wrapper`，另一种是类名中包含 `Decorator`。这两种都可以被认为是使用了装饰器模式。装饰器模式可以动态地给一个对象添加额外的职责。对于增加功能这个需求，使用装饰器模式比通过生成子类的方式更加灵活。

![](img/99c074510f5ef1ad2fcef733a6fb3fac_12.png)

## 代理模式 🕵️

![](img/99c074510f5ef1ad2fcef733a6fb3fac_14.png)

Spring AOP（面向切面编程）的底层实现就是基于动态代理模式。它允许在运行时动态地创建代理对象，从而在不修改原始代码的情况下增强其功能。

## 观察者模式 👀

![](img/99c074510f5ef1ad2fcef733a6fb3fac_16.png)

Spring基于观察者模式实现了自身的事件机制，这通常也被称为事件驱动模型或发布-订阅模型。它允许对象之间进行松耦合的通信。

![](img/99c074510f5ef1ad2fcef733a6fb3fac_18.png)

## 策略模式 🎯

最后，我们来看策略模式。Spring框架的 `Resource` 接口提供了强大的资源访问能力，但该接口本身并未提供任何访问底层资源的实现逻辑。针对不同的底层资源（如文件系统、类路径、URL等），Spring会提供不同的 `Resource` 接口实现类。每个实现类负责一种特定的资源访问逻辑，这就是策略模式的典型应用。

![](img/99c074510f5ef1ad2fcef733a6fb3fac_20.png)

---

![](img/99c074510f5ef1ad2fcef733a6fb3fac_21.png)

![](img/99c074510f5ef1ad2fcef733a6fb3fac_22.png)

本节课中我们一起学习了Spring框架中应用的八种核心设计模式：简单工厂模式、工厂方法模式、单例模式、适配器模式、装饰器模式、代理模式、观察者模式和策略模式。理解这些模式在Spring中的具体体现，不仅能帮助我们更好地回答面试问题，也能让我们更深入地理解Spring框架的设计精髓。

![](img/99c074510f5ef1ad2fcef733a6fb3fac_24.png)

需要注意的是，在面试中仅仅罗列出这些模式可能不够。为了给面试官留下更深刻的印象，建议选择其中一两个模式（如AOP的动态代理或Bean的生命周期管理），结合Spring源码进行更深入的分析和阐述。