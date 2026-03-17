# 033：BeanFactory与FactoryBean的区别 🔧

![](img/57fc5cf0a56db1f98a5185cceff64632_0.png)

在本节课中，我们将深入探讨Spring框架中两个容易混淆的核心概念：`BeanFactory`和`FactoryBean`。我们将通过对比它们的功能、设计模式和使用场景，帮助你清晰地理解两者的区别，以便在面试或实际开发中能够准确应用。

---

## 概述 📖

`BeanFactory`和`FactoryBean`都是Spring框架中用于创建和管理对象的重要组件。虽然名称相似，但它们的角色和实现方式有本质区别。理解这种区别对于掌握Spring的IoC（控制反转）容器机制至关重要。

上一节我们介绍了Bean的生命周期和扩展点，本节中我们来看看这两个专门用于对象创建的接口有何不同。

---

![](img/57fc5cf0a56db1f98a5185cceff64632_2.png)

## BeanFactory：标准化的对象工厂 🏭

`BeanFactory`是Spring IoC容器的基础接口，它定义了一套完整的、标准化的对象创建与管理流程。所有Spring管理的Bean都必须遵循这个流程，即完整的Bean生命周期。

这个过程可以被视为一种“流水线式”的对象创建。虽然从表面上看步骤明确，但其内部包含了复杂的逻辑判断和扩展点（如各种`BeanPostProcessor`），因此实际实现相当精密。

**核心特点**：
*   遵循完整的Bean生命周期。
*   提供标准化的对象创建、依赖注入、初始化、销毁流程。
*   是Spring IoC容器的核心，`ApplicationContext`是其功能更丰富的子接口。

---

## FactoryBean：定制化的对象工厂 🛠️

与`BeanFactory`不同，`FactoryBean`是一个接口，允许开发者实现更灵活、定制化的对象创建逻辑。实现了`FactoryBean`接口的类本身也是一个Bean，但Spring容器获取到的对象是`FactoryBean.getObject()`方法返回的对象，而非`FactoryBean`本身。

它不强制遵循标准的Bean生命周期，更像是一种“私人定制”的对象创建方式。

**核心特点**：
*   提供定制化的对象创建逻辑。
*   实现类本身是Bean，但容器管理的是其`getObject()`方法返回的对象。
*   包含三个核心方法：

以下是`FactoryBean`接口定义的三个核心方法：

```java
public interface FactoryBean<T> {
    // 判断此FactoryBean创建的对象是否是单例
    boolean isSingleton();
    // 返回此FactoryBean创建的对象的类型
    Class<?> getObjectType();
    // 返回此FactoryBean创建的对象实例
    T getObject() throws Exception;
}
```

**使用场景示例**：
在`getObject()`方法中，你可以自由决定如何创建对象：
1.  直接`new`一个实例。
2.  通过反射（如`Constructor.newInstance()`）创建实例。
3.  使用动态代理（如CGLIB的`Enhancer`）生成代理对象。
4.  从复杂的资源（如远程服务、数据库连接池）中获取对象。

这使得`FactoryBean`非常适合用于集成第三方库或创建过程复杂的对象。

---

## 核心区别总结 ⚖️

为了更清晰地对比，以下是两者的核心区别：

| 特性 | BeanFactory | FactoryBean |
| :--- | :--- | :--- |
| **角色** | **IoC容器接口**，是对象工厂的“管理者”和“规范制定者”。 | **特殊的Bean接口**，是对象工厂的“一个具体实现者”。 |
| **创建方式** | **标准化流水线**，严格遵循Bean定义的生命周期。 | **灵活私人定制**，由开发者在其`getObject()`方法中自由实现。 |
| **获取对象** | 通过`getBean(String name)`直接获取目标Bean。 | 通过`getBean(String name)`获取的是`FactoryBean.getObject()`的返回值；要获取`FactoryBean`本身，需要在Bean名前加`&`（如`getBean("&myFactoryBean")`）。 |
| **设计目的** | 提供Spring框架最核心的依赖注入和对象管理能力。 | 扩展Spring容器的对象创建能力，用于处理非标准或复杂的实例化逻辑。 |

![](img/57fc5cf0a56db1f98a5185cceff64632_4.png)

简单来说：**`BeanFactory`是Spring的“工厂”，而`FactoryBean`是放在这个工厂里、能生产特殊产品的“一台定制机器”。**

---

![](img/57fc5cf0a56db1f98a5185cceff64632_6.png)

## 总结 🎯

本节课中我们一起学习了`BeanFactory`与`FactoryBean`的关键区别。
*   `BeanFactory`是容器根基，定义了对象创建的**标准流程**。
*   `FactoryBean`是一个扩展接口，允许开发者实现对象创建的**定制逻辑**。

![](img/57fc5cf0a56db1f98a5185cceff64632_8.png)

理解这一区别，能帮助你在面试中清晰阐述Spring的核心机制，并在实际项目中更灵活地运用Spring的IoC容器来管理各种复杂的对象。结合之前对源码的梳理，你应该对Spring如何创建和管理Bean有了更系统、更深入的认识。