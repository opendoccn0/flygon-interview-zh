# 068：三级缓存解决循环依赖问题

在本节课中，我们将深入探讨Spring框架如何通过三级缓存机制来解决Bean之间的循环依赖问题。我们将从缓存访问顺序开始，逐步分析每一级缓存的作用，并最终解释为什么需要引入第三级缓存来处理涉及AOP代理的场景。

## 缓存访问顺序 🔄

上一节我们介绍了三级缓存的概念，本节中我们来看看Spring在获取Bean时，是如何按照顺序查询这些缓存的。

获取Bean数据时，按照以下顺序查询缓存：
1.  首先获取一级缓存。
2.  如果一级缓存中没有，则获取二级缓存。
3.  如果二级缓存中也没有，则获取三级缓存。

当对象最终被创建完成并放入一级缓存后，二级和三级缓存中对应的对象就需要被清空。因为一级缓存中已经存在了最终版本的对象，二级和三级缓存就没有继续存在的必要了。

## 为什么一级缓存无法解决循环依赖？ 🤔

如果只有一级缓存，能否解决循环依赖问题？答案是不能。

![](img/34d06fba57b239199220774d3d43007c_1.png)

原因是：一级缓存会将“成品对象”（完全初始化好的Bean）和“半成品对象”（仅实例化但未完成属性注入的Bean）混合存放在一起。由于它们的`key`都是Bean的名称（`beanName`），无法进行区分。

![](img/34d06fba57b239199220774d3d43007c_3.png)

有人可能会提出在`value`中增加标识位来区分状态，例如：
```java
// 假设的解决方案，但实际并不采用
map.put(beanName, new BeanWrapper(beanInstance, status)); // status=0表示半成品，1表示成品
```
这种方法需要每次取出对象后判断状态，逻辑复杂且不够优雅。而使用两个独立的缓存（一级放成品，二级放半成品）则可以清晰、高效地解决状态区分问题。

![](img/34d06fba57b239199220774d3d43007c_5.png)

## 二级缓存能否解决循环依赖？ ⚖️

那么，如果只使用一级和二级缓存，能否解决循环依赖问题呢？我们需要分情况讨论。

![](img/34d06fba57b239199220774d3d43007c_7.png)

![](img/34d06fba57b239199220774d3d43007c_9.png)

回顾整个流程，三级缓存主要在以下两个地方被使用：
1.  在 `getSingleton()` 方法中查询。
2.  在 `doCreateBean()` 方法中存放早期引用。

以下是模拟仅使用两级缓存的代码修改思路：
```java
// 修改1：在 doCreateBean 中，不放入三级缓存，直接放入二级缓存
// 移除 addSingletonFactory(beanName, () -> getEarlyBeanReference(beanName, mbd, bean));
earlySingletonObjects.put(beanName, bean); // 直接放入二级缓存

![](img/34d06fba57b239199220774d3d43007c_11.png)

// 修改2：在 getSingleton 中，只查询一级和二级缓存
Object singletonObject = this.singletonObjects.get(beanName); // 一级缓存
if (singletonObject == null) {
    singletonObject = this.earlySingletonObjects.get(beanName); // 二级缓存
}
// 不再查询三级缓存 singletonFactories
return singletonObject;
```

经过测试，**在不涉及AOP创建代理对象的情况下，仅使用两级缓存确实可以解决循环依赖问题**，程序能正常创建并打印出A和B对象。

然而，当Bean的创建过程需要AOP代理时（例如为Bean配置了切面），仅使用两级缓存就会报错。错误信息核心提示是：`Bean ‘A’ has been injected into other beans […] but has eventually been wrapped […] This means that said other beans do not use the final version of the bean`。这意味着其他Bean注入的并不是A的最终版本（即代理对象），导致了不一致。

## 为什么需要三级缓存？ 🎯

![](img/34d06fba57b239199220774d3d43007c_13.png)

因此，我们得到关键结论：**三级缓存的核心目的是为了处理存在AOP代理时的循环依赖问题。**

二级缓存（`earlySingletonObjects`）存放的是原始的早期对象引用。当某个Bean需要被AOP代理时，我们希望其他依赖它的Bean注入的是其代理对象，而非原始对象。三级缓存（`singletonFactories`）存放的是一个`ObjectFactory`，它可以在必要时**延迟创建**代理对象。

以下是三级缓存解决此问题的过程：
1.  A开始创建，实例化后将自己通过`ObjectFactory`放入三级缓存。
2.  A发现需要注入B，开始创建B。
3.  B实例化后，同样将自己通过`ObjectFactory`放入三级缓存。
4.  B需要注入A，于是从缓存中查找A。
    *   此时会通过三级缓存中的`ObjectFactory`获取对象。
    *   这个工厂会执行`getEarlyBeanReference()`方法，**在此处会判断并生成A的代理对象**（如果需要的话），然后将这个（可能是代理的）早期引用放入二级缓存，并从三级缓存移除。
5.  B成功注入A的（代理）对象，完成创建，放入一级缓存。
6.  A接着注入已创建完成的B对象，自身也完成创建。
7.  A在最终放入一级缓存前，会检查自己是否已经被提前暴露过（即二级缓存中是否存在），如果存在，则**确保返回的是同一个代理对象**，保证一致性。

这样，通过三级缓存的`ObjectFactory`进行延迟处理，Spring能够确保在循环依赖中，所有Bean最终使用的都是同一个、正确的（可能是代理的）对象实例。

## 总结 📝

本节课中我们一起学习了Spring解决循环依赖的三级缓存机制：
1.  **一级缓存（`singletonObjects`）**：存放完全初始化好的“成品”Bean。
2.  **二级缓存（`earlySingletonObjects`）**：存放提前暴露的、原始的（或早期的）Bean引用，用于解决普通循环依赖。
3.  **三级缓存（`singletonFactories`）**：存放`ObjectFactory`，其核心价值在于**延迟处理AOP代理**。当存在循环依赖且Bean需要代理时，它能够确保依赖方注入的是最终的代理对象，从而保证了Bean在容器中的一致性和正确性。

![](img/34d06fba57b239199220774d3d43007c_15.png)

三级缓存的设计是Spring容器在保证功能正确性、处理复杂场景（如AOP）与保持设计优雅之间做出的精妙权衡。