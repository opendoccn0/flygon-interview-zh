# 054：为什么添加AOP操作后需添加三级缓存来解决问题 🔄

![](img/bc780aa4c49f756657a62a199dc013fc_0.png)

![](img/bc780aa4c49f756657a62a199dc013fc_2.png)

在本节课中，我们将深入探讨Spring框架中一个经典问题：为什么在引入了AOP（面向切面编程）操作后，必须使用三级缓存机制来解决循环依赖问题。我们将通过分析代码执行流程和核心设计思想，来理解这一机制的必要性。

## 概述

Spring容器在管理Bean的生命周期时，可能会遇到Bean之间相互依赖的情况，即循环依赖。当没有AOP介入时，二级缓存机制或许能解决部分问题。然而，一旦引入了AOP，需要创建代理对象，情况就变得复杂。本节将详细解释，为什么三级缓存是解决包含AOP的循环依赖问题的关键。

## 实验验证：三级缓存与AOP

上一节我们介绍了循环依赖的基本概念和二级缓存的作用。本节中我们来看看当AOP存在时，三级缓存如何发挥作用。

首先，我们通过一个实验来观察现象。将代码恢复到使用三级缓存的状态，并启用AOP配置。

```java
// 示例：启用AOP并测试循环依赖
// 假设有AService和BService相互依赖，且AService被AOP代理
@Configuration
@EnableAspectJAutoProxy
public class AppConfig {
    // ... Bean定义
}
```

运行测试，发现程序不再报错，循环依赖问题得到解决。这表明三级缓存机制确实能够处理涉及AOP代理的循环依赖场景。

![](img/bc780aa4c49f756657a62a199dc013fc_4.png)

## 核心矛盾：一个Bean，两个对象

那么，为什么AOP的引入会使得问题复杂化？关键在于理解代理对象的创建过程。

在Spring中，一个Bean如果被AOP代理，其完整的生命周期包含两个步骤：
1.  创建原始对象。
2.  基于原始对象创建代理对象。

![](img/bc780aa4c49f756657a62a199dc013fc_6.png)

这就产生了一个核心矛盾：**一个Bean名称（`beanName`）下，实际上会存在两个对象实例——原始对象和代理对象**。Spring容器作为一个“程序”，它必须确定，当其他Bean需要注入依赖时，到底应该提供哪一个对象。

程序无法智能地判断“此刻应该用代理对象”。它需要一个明确的规则。这个规则就是：**在Spring容器中，一个`beanName`最终对外暴露的、能被其他Bean引用的，必须有且仅有一个对象**。

因此，当需要创建代理对象时，就必须用这个**代理对象覆盖掉之前创建的原始对象**，以确保容器内和对外依赖注入时，引用的都是同一个（代理后的）对象。

## 三级缓存的核心：延迟决策与回调机制

如果只是简单地覆盖，问题似乎就解决了。但这里引出了另一个关键问题：**程序如何知道，以及在何时应该创建代理对象来覆盖原始对象？**

![](img/bc780aa4c49f756657a62a199dc013fc_8.png)

它需要一个判断和执行的时机。这个时机就是**Bean第一次被其他对象引用（即需要对外暴露）的时候**。此时，Spring可以检查当前这个Bean是否需要进行AOP代理。如果需要，就创建代理对象并执行覆盖；如果不需要，则直接使用原始对象。

现在，让我们回想一下三级缓存中那个关键的方法：`getEarlyBeanReference`。

![](img/bc780aa4c49f756657a62a199dc013fc_10.png)

```java
// 三级缓存中存储的ObjectFactory会调用此方法
protected Object getEarlyBeanReference(String beanName, RootBeanDefinition mbd, Object bean) {
    Object exposedObject = bean;
    if (!mbd.isSynthetic() && hasInstantiationAwareBeanPostProcessors()) {
        for (BeanPostProcessor bp : getBeanPostProcessors()) {
            if (bp instanceof SmartInstantiationAwareBeanPostProcessor) {
                SmartInstantiationAwareBeanPostProcessor ibp = (SmartInstantiationAwareBeanPostProcessor) bp;
                // 关键！在这里判断并可能返回代理对象
                exposedObject = ibp.getEarlyBeanReference(exposedObject, beanName);
            }
        }
    }
    return exposedObject;
}
```

![](img/bc780aa4c49f756657a62a199dc013fc_12.png)

以下是`getEarlyBeanReference`方法的核心作用：

*   **存储形式**：三级缓存中存储的不是`Object`实例，而是一个`ObjectFactory`（函数式接口）。这本质上是一个“回调函数”或“拉姆达表达式”。
*   **延迟执行**：存储`ObjectFactory`意味着具体的对象创建或代理判断逻辑并没有立即执行，而是被封装了起来。
*   **决策点**：当发生循环依赖，其他Bean通过`getBean()`请求依赖时，会按照一、二、三级缓存的顺序查找。最终会从三级缓存中取出这个`ObjectFactory`并执行它（即调用`getEarlyBeanReference`）。
*   **智能判断**：在执行`getEarlyBeanReference`方法的过程中，Spring会遍历所有的`BeanPostProcessor`。其中，AOP相关的处理器（如`AbstractAutoProxyCreator`）会在此刻判断当前Bean是否需要被代理。如果需要，它就**在这个方法调用链中创建并返回代理对象**；如果不需要，则返回原始对象。
*   **统一暴露**：无论最终返回的是代理对象还是原始对象，这个方法确保了对依赖方暴露的是**经过最终处理的、唯一的对象**。这个对象随后会被放入二级缓存，供其他依赖方使用。

**这就是三级缓存无法被二级缓存替代的根本原因**。二级缓存直接存储对象实例，无法嵌入这种“在首次暴露时动态判断是否创建代理”的逻辑。而三级缓存通过存储`ObjectFactory`，将决策时机推迟到必要的那一刻，从而优雅地解决了“动态代理”与“循环依赖”的矛盾。

## 设计思想总结

本节课中我们一起学习了Spring三级缓存在AOP场景下的核心作用。

![](img/bc780aa4c49f756657a62a199dc013fc_14.png)

1.  **问题起源**：AOP代理导致一个Bean对应两个对象（原始对象和代理对象），需要确保容器内对象引用的唯一性。
2.  **解决方案**：用最终确定的代理对象覆盖原始对象。
3.  **核心机制**：通过**三级缓存**存储`ObjectFactory`，将“是否创建代理”的决策延迟到Bean**第一次被循环引用**的时刻。
4.  **执行流程**：在`getEarlyBeanReference()`方法中，利用`BeanPostProcessor`机制判断并生成代理对象，从而保证对外暴露的是经过完整处理的正确对象。

Spring的这种设计体现了其框架的灵活性。它没有假设所有Bean都需要或不需要代理，而是提供了一种通用的回调机制，让相关的处理器（如AOP处理器）在运行时根据实际情况做出决定。这种设计使得Spring能够以统一的方式处理各种复杂的Bean生命周期场景。

![](img/bc780aa4c49f756657a62a199dc013fc_16.png)

> **重要提示**：Spring的三级缓存机制主要解决**单例Bean通过属性注入（setter injection）** 造成的循环依赖。对于构造函数注入（constructor injection）造成的循环依赖，此机制无法解决，因为Bean在构造阶段就必须完全实例化，无法提前暴露一个`ObjectFactory`。这是Spring明确声明的限制。