# Spring源码解析：02：Spring的循环依赖问题？ 🔄

在本节课中，我们将深入探讨Spring框架中IOC容器的初始化流程，特别是循环依赖问题的处理机制。我们将通过分析源码，理解Spring如何管理Bean的生命周期，以及如何解决Bean之间的循环依赖问题。

## 概述 📋

Spring框架的核心是IOC（控制反转）容器，它负责管理应用中的所有Bean对象。理解IOC容器的初始化流程对于掌握Spring至关重要。本节课我们将通过源码分析，逐步揭示Spring IOC容器的启动过程。

## 源码分析流程 🔍

上一节我们介绍了Spring IOC容器的基本概念，本节中我们来看看具体的源码实现。

![](img/ec7cd7451238179d2d5429c2869c7629_1.png)

### 1. 容器初始化入口

我们首先从`ClassPathXmlApplicationContext`的构造方法开始跟踪源码。在初始化过程中，Spring会执行一系列步骤来加载和配置Bean。

以下是初始化过程中的关键步骤：

1.  **调用父类构造方法**：`super(parent)`，用于初始化父容器。
2.  **设置配置文件路径**：`setConfigLocations(configLocations)`，将配置文件路径设置到容器中。
3.  **刷新容器**：`refresh()`，这是整个初始化过程的核心方法。

### 2. 核心方法：refresh()

`refresh()`方法是Spring IOC容器初始化的核心，它包含了完整的Bean加载、实例化和初始化流程。

以下是`refresh()`方法中的主要步骤：

*   **准备刷新**：`prepareRefresh()`，设置启动时间、活动标志，初始化早期事件监听器集合。
*   **获取BeanFactory**：`obtainFreshBeanFactory()`，创建或获取内部的`BeanFactory`实例。
*   **准备BeanFactory**：`prepareBeanFactory(beanFactory)`，对BeanFactory进行一些标准配置，例如设置类加载器、注册环境Bean等。
*   **后置处理器注册**：`postProcessBeanFactory(beanFactory)`，允许子类在标准初始化后对BeanFactory进行修改。
*   **调用BeanFactory后置处理器**：`invokeBeanFactoryPostProcessors(beanFactory)`，执行所有`BeanFactoryPostProcessor`。
*   **注册Bean后置处理器**：`registerBeanPostProcessors(beanFactory)`，注册所有`BeanPostProcessor`。
*   **初始化消息源**：`initMessageSource()`，用于国际化支持。
*   **初始化事件广播器**：`initApplicationEventMulticaster()`。
*   **初始化其他特殊Bean**：`onRefresh()`，模板方法，供子类扩展。
*   **注册监听器**：`registerListeners()`。
*   **完成BeanFactory初始化**：`finishBeanFactoryInitialization(beanFactory)`，**这一步会实例化所有非懒加载的单例Bean**。
*   **完成刷新**：`finishRefresh()`，发布容器刷新完成事件。
*   **重置公共缓存**：`resetCommonCaches()`。

### 3. 关键步骤详解

#### 3.1 准备刷新 (prepareRefresh)

![](img/ec7cd7451238179d2d5429c2869c7629_3.png)

这个方法主要进行一些初始化前的准备工作。

![](img/ec7cd7451238179d2d5429c2869c7629_5.png)

![](img/ec7cd7451238179d2d5429c2869c7629_7.png)

以下是`prepareRefresh()`方法的主要操作：

![](img/ec7cd7451238179d2d5429c2869c7629_9.png)

1.  记录容器启动时间。
2.  设置容器的`active`和`closed`状态标志。
3.  初始化早期应用事件监听器集合（`earlyApplicationListeners`）和早期单例对象集合（`earlySingletonObjects`），**这两个集合对于解决循环依赖至关重要**。

#### 3.2 获取BeanFactory (obtainFreshBeanFactory)

![](img/ec7cd7451238179d2d5429c2869c7629_11.png)

![](img/ec7cd7451238179d2d5429c2869c7629_13.png)

这个方法负责创建或刷新内部的`BeanFactory`。对于`ClassPathXmlApplicationContext`，它会创建一个新的`DefaultListableBeanFactory`实例，并加载XML配置文件中定义的Bean信息，将其解析为`BeanDefinition`对象。

![](img/ec7cd7451238179d2d5429c2869c7629_15.png)

#### 3.3 调用BeanFactory后置处理器 (invokeBeanFactoryPostProcessors)

![](img/ec7cd7451238179d2d5429c2869c7629_17.png)

`BeanFactoryPostProcessor`接口允许我们在BeanFactory标准初始化之后，Bean实例化之前，对BeanDefinition进行修改或添加。这是一个非常重要的扩展点。

![](img/ec7cd7451238179d2d5429c2869c7629_19.png)

#### 3.4 注册Bean后置处理器 (registerBeanPostProcessors)

![](img/ec7cd7451238179d2d5429c2869c7629_21.png)

`BeanPostProcessor`接口允许我们在Bean实例化、依赖注入、初始化等生命周期阶段进行拦截和增强。例如，AOP代理就是通过`BeanPostProcessor`实现的。

![](img/ec7cd7451238179d2d5429c2869c7629_23.png)

![](img/ec7cd7451238179d2d5429c2869c7629_25.png)

![](img/ec7cd7451238179d2d5429c2869c7629_27.png)

#### 3.5 完成BeanFactory初始化 (finishBeanFactoryInitialization)

这是最核心的一步，Spring在这里实例化所有非懒加载的单例Bean。其核心方法是`beanFactory.preInstantiateSingletons()`。

实例化过程大致如下：

1.  获取所有Bean的名称。
2.  遍历每个Bean名称，获取其`BeanDefinition`。
3.  如果Bean不是抽象的、是单例的、并且不是懒加载的，则进行实例化。
4.  实例化过程通过`getBean(beanName)`方法触发，该方法内部会调用`doGetBean(...)`。

在`doGetBean`方法中，Spring处理循环依赖的逻辑如下：

![](img/ec7cd7451238179d2d5429c2869c7629_29.png)

*   首先尝试从缓存中获取Bean：
    *   `singletonObjects`：一级缓存，存放完全初始化好的Bean。
    *   `earlySingletonObjects`：二级缓存，存放早期暴露的Bean（已实例化但未完成属性注入和初始化）。
    *   `singletonFactories`：三级缓存，存放Bean的工厂对象（`ObjectFactory`）。
*   如果缓存中没有，则开始创建Bean：
    1.  **实例化**：调用构造方法创建Bean的原始对象。
    2.  **提前暴露引用**：将创建Bean的工厂对象（`ObjectFactory`）放入`singletonFactories`（三级缓存）。**这一步是解决循环依赖的关键**。
    3.  **属性注入**：为Bean注入依赖的其他Bean。在注入时，如果发现依赖的Bean也在创建中（存在于`singletonFactories`），则可以通过三级缓存拿到该Bean的早期引用，从而打破循环。
    4.  **初始化**：调用`BeanPostProcessor`的前后置方法、`InitializingBean`的`afterPropertiesSet`方法以及自定义的`init-method`。
    5.  **放入一级缓存**：将完全初始化好的Bean放入`singletonObjects`，并从二、三级缓存中移除。

![](img/ec7cd7451238179d2d5429c2869c7629_31.png)

**循环依赖解决的核心思想**：Spring通过“三级缓存”机制，允许Bean在尚未完成初始化时，就将其引用暴露出去，供其他依赖它的Bean使用，从而打破了循环等待。

## 总结 🎯

![](img/ec7cd7451238179d2d5429c2869c7629_33.png)

本节课我们一起学习了Spring IOC容器的初始化流程，并重点分析了Spring如何解决Bean之间的循环依赖问题。关键点在于理解`refresh()`方法的执行步骤，以及`finishBeanFactoryInitialization`中通过“三级缓存”（`singletonObjects`， `earlySingletonObjects`， `singletonFactories`）提前暴露Bean引用的机制。掌握这些原理，不仅能帮助我们更好地理解Spring框架，也能在遇到复杂的依赖问题时进行有效的调试和解决。