# 067：SpringBoot启动源码解析三

![](img/8557496a9e6720c88d635f1d36095244_1.png)

## 概述

在本节课中，我们将继续深入学习SpringBoot的启动源码。我们将重点分析`prepareContext`方法如何为应用上下文环境注入属性，并深入探讨`refreshContext`方法的核心流程。本节课是理解SpringBoot自动装配原理的关键前置知识。

## 准备上下文环境

上一节我们介绍了应用上下文对象的创建，本节我们来看看如何为这个上下文环境准备必要的属性和参数。

### 注入单例Bean

首先，系统会向Bean工厂注册一些核心的单例对象。

![](img/8557496a9e6720c88d635f1d36095244_3.png)

以下是注册命令行参数对象的代码片段：
```java
beanFactory.registerSingleton("springApplicationArguments", this.applicationArguments);
```

这个`applicationArguments`对象封装了启动时通过命令行传入的参数。

### 处理Banner打印

接着，系统会判断是否需要打印Banner。如果之前已经打印过，这里会将Banner对象也注册到Bean工厂中。

### 配置Bean工厂

![](img/8557496a9e6720c88d635f1d36095244_5.png)

然后，代码会判断当前的Bean工厂是否为`DefaultListableBeanFactory`类型。如果是，会设置一个重要的属性：
```java
beanFactory.setAllowBeanDefinitionOverriding(false);
```
这行代码的作用是**禁止Bean定义的重写**，确保应用的稳定性。

![](img/8557496a9e6720c88d635f1d36095244_7.png)

### 加载主类并注册Bean

![](img/8557496a9e6720c88d635f1d36095244_9.png)

接下来是`load`方法，这是本节课的一个核心。该方法负责加载资源，并根据资源类型（如Class、Resource、Package）采取不同的加载策略。

![](img/8557496a9e6720c88d635f1d36095244_11.png)

![](img/8557496a9e6720c88d635f1d36095244_13.png)

![](img/8557496a9e6720c88d635f1d36095244_15.png)

对于我们的SpringBoot主启动类（标注了`@SpringBootApplication`），它属于Class类型。系统会检查该类是否是一个组件（即是否被`@Component`或其派生注解标注）。

![](img/8557496a9e6720c88d635f1d36095244_17.png)

`@SpringBootApplication`注解本身包含了`@SpringBootConfiguration`，而`@SpringBootConfiguration`又包含了`@Configuration`，`@Configuration`最终元注解包含`@Component`。因此，通过注解的继承关系，主启动类被识别为一个组件。

![](img/8557496a9e6720c88d635f1d36095244_19.png)

![](img/8557496a9e6720c88d635f1d36095244_21.png)

![](img/8557496a9e6720c88d635f1d36095244_23.png)

![](img/8557496a9e6720c88d635f1d36095244_25.png)

![](img/8557496a9e6720c88d635f1d36095244_27.png)

识别成功后，系统会通过`registerBean`方法，将主启动类的Bean定义注册到应用上下文中。这标志着**主启动类正式成为Spring容器管理的一个Bean**。

### 触发上下文加载事件

在环境准备的最后阶段，会通过监听器发布`ApplicationPreparedEvent`事件。监听器会处理这个事件，主要完成两项工作：
1.  为属性源（PropertySource）添加排序处理器（`PropertySourcesPlaceholderPostProcessor`）。
2.  将日志系统的Bean对象注册到容器中。

至此，`prepareContext`方法的主要工作就完成了。它的核心职责是**为创建好的应用上下文对象填充必要的属性、注册核心Bean，并准备好运行环境**。

## 刷新应用上下文

环境准备就绪后，接下来便是整个启动流程中最关键的一步：`refreshContext`。这个方法直接调用了其父类`AbstractApplicationContext`的`refresh()`方法，这是Spring框架IoC容器初始化的核心。

![](img/8557496a9e6720c88d635f1d36095244_29.png)

![](img/8557496a9e6720c88d635f1d36095244_31.png)

由于`refresh()`方法流程非常复杂，我们只概述其关键步骤，这些步骤在Spring源码中已有详细阐述。

![](img/8557496a9e6720c88d635f1d36095244_33.png)

![](img/8557496a9e6720c88d635f1d36095244_35.png)

![](img/8557496a9e6720c88d635f1d36095244_37.png)

### 刷新流程概览

![](img/8557496a9e6720c88d635f1d36095244_39.png)

`refresh()`方法主要包含以下阶段：
1.  **准备刷新**：初始化上下文环境，清理缓存，并校验必需的属性。
2.  **获取Bean工厂**：确认并返回内部的`DefaultListableBeanFactory`实例。
3.  **准备Bean工厂**：对Bean工厂进行功能填充，例如设置类加载器、SPEL表达式解析器等。
4.  **后置处理Bean工厂**：允许子类在此时对Bean工厂进行额外的定制化处理。
5.  **执行BeanFactoryPostProcessor**：**这是自动装配发生的核心环节**。所有`BeanFactoryPostProcessor`的实现类会在此刻被调用，它们可以修改或注册Bean定义。SpringBoot的自动配置类就是通过此机制加载的。
6.  **注册BeanPostProcessor**：注册那些用于拦截Bean创建过程的处理器。
7.  **初始化消息源**：初始化国际化相关的资源。
8.  **初始化事件广播器**：初始化应用事件广播器。
9.  **初始化其他特殊的Bean**：留给子类扩展，用于初始化特定的Bean。
10. **注册监听器**：查找并注册所有实现了`ApplicationListener`的Bean。
11. **完成Bean工厂的初始化**：初始化所有剩余的非懒加载单例Bean。
12. **完成刷新**：发布上下文刷新完成事件，启动生命周期处理器。

![](img/8557496a9e6720c88d635f1d36095244_41.png)

![](img/8557496a9e6720c88d635f1d36095244_43.png)

![](img/8557496a9e6720c88d635f1d36095244_45.png)

![](img/8557496a9e6720c88d635f1d36095244_47.png)

![](img/8557496a9e6720c88d635f1d36095244_49.png)

![](img/8557496a9e6720c88d635f1d36095244_51.png)

### 关键步骤说明

![](img/8557496a9e6720c88d635f1d36095244_53.png)

![](img/8557496a9e6720c88d635f1d36095244_55.png)

![](img/8557496a9e6720c88d635f1d36095244_57.png)

![](img/8557496a9e6720c88d635f1d36095244_59.png)

对于SpringBoot启动而言，**第5步“执行BeanFactoryPostProcessor”** 至关重要。`ConfigurationClassPostProcessor`这个后置处理器会在此刻被调用，它负责解析`@Configuration`注解的类（包括我们的主启动类），并处理其上的`@Import`注解。

![](img/8557496a9e6720c88d635f1d36095244_61.png)

![](img/8557496a9e6720c88d635f1d36095244_63.png)

正是通过这个流程，`@SpringBootApplication`注解上的`@EnableAutoConfiguration`所导入的`AutoConfigurationImportSelector`才会生效，从而触发自动配置类的加载、筛选和Bean注册。

## 启动收尾工作

上下文刷新完成后，启动流程进入收尾阶段。

![](img/8557496a9e6720c88d635f1d36095244_65.png)

![](img/8557496a9e6720c88d635f1d36095244_67.png)

### 计时结束与后置处理

![](img/8557496a9e6720c88d635f1d36095244_69.png)

![](img/8557496a9e6720c88d635f1d36095244_71.png)

![](img/8557496a9e6720c88d635f1d36095244_73.png)

![](img/8557496a9e6720c88d635f1d36095244_75.png)

![](img/8557496a9e6720c88d635f1d36095244_77.png)

首先，启动计时器停止，并打印出应用的启动耗时。然后，会调用`afterRefresh`方法。该方法默认为空，是框架留给开发者的一个扩展点，用于在容器刷新后执行一些自定义逻辑。

![](img/8557496a9e6720c88d635f1d36095244_79.png)

![](img/8557496a9e6720c88d635f1d36095244_81.png)

![](img/8557496a9e6720c88d635f1d36095244_83.png)

![](img/8557496a9e6720c88d635f1d36095244_85.png)

![](img/8557496a9e6720c88d635f1d36095244_87.png)

### 发布启动事件

![](img/8557496a9e6720c88d635f1d36095244_89.png)

![](img/8557496a9e6720c88d635f1d36095244_91.png)

接着，监听器会陆续发布两个重要事件：
1.  `ApplicationStartedEvent`：表示应用已启动。
2.  `ApplicationReadyEvent`：表示应用已准备就绪，可以接收请求。

![](img/8557496a9e6720c88d635f1d36095244_93.png)

![](img/8557496a9e6720c88d635f1d36095244_95.png)

![](img/8557496a9e6720c88d635f1d36095244_97.png)

![](img/8557496a9e6720c88d635f1d36095244_99.png)

![](img/8557496a9e6720c88d635f1d36095244_101.png)

![](img/8557496a9e6720c88d635f1d36095244_103.png)

### 执行Runner

![](img/8557496a9e6720c88d635f1d36095244_105.png)

![](img/8557496a9e6720c88d635f1d36095244_107.png)

最后，系统会查找并执行所有实现了`ApplicationRunner`或`CommandLineRunner`接口的Bean。这是框架提供的另一个扩展点，允许开发者在应用完全启动后执行一些特定代码。

## 总结

![](img/8557496a9e6720c88d635f1d36095244_109.png)

![](img/8557496a9e6720c88d635f1d36095244_111.png)

![](img/8557496a9e6720c88d635f1d36095244_113.png)

![](img/8557496a9e6720c88d635f1d36095244_115.png)

本节课我们一起学习了SpringBoot启动源码的后半部分。我们深入分析了`prepareContext`方法如何为应用上下文注入属性和注册核心Bean，并重点概述了`refreshContext`方法（即Spring IoC容器的`refresh()`流程）的关键步骤，特别是其中**执行BeanFactoryPostProcessor**的阶段，这是理解自动装配原理的锁钥。

![](img/8557496a9e6720c88d635f1d36095244_117.png)

![](img/8557496a9e6720c88d635f1d36095244_119.png)

通过本节课的学习，我们能够清晰地看到，一个简单的`SpringApplication.run()`方法背后，隐藏着从环境准备、Bean加载、容器刷新到最终启动的完整而精密的生命周期。理解这个流程，是掌握SpringBoot框架精髓、应对高级面试和进行深度定制开发的基础。