# 074：BeanFactory和FactoryBean的区别 🎯

在本节课中，我们将深入探讨Spring框架中两个容易混淆的核心概念：`BeanFactory`和`FactoryBean`。我们将通过对比它们的设计目的、使用方式和源码层面的区别，帮助你彻底理解这两个接口在Spring容器中所扮演的不同角色。

---

## 概述

`BeanFactory`和`FactoryBean`都是Spring框架中用于创建和管理对象的重要组件，但它们的职责和实现方式有本质区别。理解这种区别对于掌握Spring的IoC（控制反转）机制至关重要。

上一节我们介绍了Bean的生命周期和扩展点，本节中我们来看看这两个名称相似但功能不同的接口。

![](img/25a7676efb46c5a0aa5a3432dc796b78_1.png)

---

## BeanFactory：标准化的对象工厂 🏭

`BeanFactory`是Spring IoC容器的基础接口，它定义了容器最基本的功能，例如获取Bean、判断Bean是否存在、获取Bean的类型等。它是所有Spring容器的顶层接口。

**核心特点**：
*   **流水线式创建**：通过`BeanFactory`获取Bean时，Spring会遵循一套完整且复杂的Bean生命周期流程。这个过程包括实例化、属性填充、初始化、AOP代理等多个步骤。
*   **管理所有Bean**：容器中所有的Bean定义最终都由`BeanFactory`或其子类（如`ApplicationContext`）来管理和提供。

我们可以通过一个简单的代码来理解其获取Bean的方式：
```java
// 从BeanFactory中获取一个名为“myService”的Bean
MyService myService = (MyService) beanFactory.getBean("myService");
```
在这个调用背后，Spring执行了前述的完整生命周期。

---

## FactoryBean：可定制的对象工厂 🔧

`FactoryBean`是一个特殊的Bean。当一个Bean实现了`FactoryBean`接口时，容器获取到的对象不是`FactoryBean`本身，而是由它的`getObject()`方法所返回的对象。

**核心特点**：
*   **私人定制式创建**：它允许开发者以编程的方式完全控制一个Bean的创建过程，而不必遵循Spring标准的Bean生命周期。这为集成第三方库、创建复杂对象或使用动态代理等场景提供了极大的灵活性。
*   **是一个Bean**：它本身也是一个被Spring管理的Bean，但它的作用是生产另一个对象。

`FactoryBean`接口主要包含三个方法：
以下是`FactoryBean`接口定义的三个核心方法：
1.  `boolean isSingleton()`: 判断`getObject()`返回的对象是否是单例。
2.  `Class<?> getObjectType()`: 返回`getObject()`方法所创建对象的类型。
3.  `T getObject()`: **核心方法**，返回由这个工厂Bean创建的对象实例。

在`getObject()`方法中，你可以自由决定如何创建对象：
```java
public class MyFactoryBean implements FactoryBean<Dog> {
    @Override
    public Dog getObject() throws Exception {
        // 方式1：直接new
        // return new Dog();

        // 方式2：反射
        // return Dog.class.getDeclaredConstructor().newInstance();

        // 方式3：使用CGLIB动态代理（示例）
        // Enhancer enhancer = new Enhancer();
        // enhancer.setSuperclass(Dog.class);
        // enhancer.setCallback(...);
        // return (Dog) enhancer.create();

        // 这里选择方式1
        return new Dog();
    }

    @Override
    public Class<?> getObjectType() {
        return Dog.class;
    }

    @Override
    public boolean isSingleton() {
        return true; // 这里返回单例
    }
}
```
当你在容器中配置了`MyFactoryBean`，并通过`getBean(“myFactoryBean”)`获取时，你得到的是一个`Dog`对象，而不是`MyFactoryBean`的实例。如果想获取`FactoryBean`本身，需要在Bean名称前加`&`符号，如`getBean(“&myFactoryBean”)`。

---

## 核心区别总结 📊

通过以上分析，我们可以清晰地总结出两者的区别：

*   **角色与目的**：
    *   `BeanFactory`是**容器本身**，是管理所有Bean的“大管家”。
    *   `FactoryBean`是**容器中的一个特殊Bean**，是用于定制化创建某一个对象的“车间主任”。

*   **创建过程**：
    *   `BeanFactory`遵循**标准、完整、复杂**的Spring Bean生命周期（流水线生产）。
    *   `FactoryBean`提供**灵活、可定制**的对象创建方式（私人定制），开发者拥有完全控制权。

*   **获取对象**：
    *   从`BeanFactory`获取Bean，得到的是Bean定义对应的最终对象。
    *   从容器获取`FactoryBean`时，默认得到的是其`getObject()`的产品；要获取它本身，需使用`&`前缀。

![](img/25a7676efb46c5a0aa5a3432dc796b78_3.png)

---

## 本节课总结

![](img/25a7676efb46c5a0aa5a3432dc796b78_5.png)

本节课中我们一起学习了`BeanFactory`和`FactoryBean`的核心区别。
*   `BeanFactory`是IoC容器的根接口，负责以标准化流程管理所有Bean的创建与依赖注入。
*   `FactoryBean`是一个能够生产对象的特殊Bean，它通过实现`getObject()`等方法，让开发者可以自由定制某个特定对象的创建逻辑，为Spring框架提供了强大的扩展能力。

理解这一区别，有助于你在面试和实际开发中更精准地使用Spring容器的特性，并能在需要时通过`FactoryBean`实现更灵活的对象创建策略。