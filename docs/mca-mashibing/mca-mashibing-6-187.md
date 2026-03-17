SpringBoot自动装配详解：P187：SpringBoot自动装配的流程是怎样的？

在本节课中，我们将要学习SpringBoot自动装配的核心流程。这是一个在高级Java开发工程师面试中常见的问题，主要考察对SpringBoot启动源码的理解。我们将以简单直白的方式，梳理其关键步骤。

上一节我们介绍了面试题的背景，本节中我们来看看SpringBoot自动装配的具体流程。

首先，SpringBoot应用的启动始于`main`方法中执行的`run`方法。这个方法会完成IOC容器的初始化工作。

与传统的Spring应用不同，SpringBoot通常不进行XML配置文件的初始化，而是进行基于注解的配置初始化。启动时，会将标注了`@Configuration`注解的Java配置类对象传递进去。

![](img/998b75f34fadff86783308a1aa15cb60_1.png)

接下来，流程会进入`@SpringBootApplication`这个核心复合注解。这个注解内部包含了许多其他注解，共同驱动了SpringBoot的自动配置行为。

![](img/998b75f34fadff86783308a1aa15cb60_3.png)

其中，真正起自动装配核心作用的是`@EnableAutoConfiguration`注解。这个注解是自动装配的“开关”。

以下是`@EnableAutoConfiguration`注解内部的关键处理步骤：

1.  该注解会通过其导入的`AutoConfigurationImportSelector`类，去加载两个关键的配置文件：`META-INF/spring.factories`和`META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports`（在SpringBoot 2.7之后，后者逐渐成为主要方式）。
2.  加载这些文件是为了获取所有候选的自动配置类全限定名列表。
3.  加载进内存后，`AutoConfigurationImportSelector`会根据条件（如`@ConditionalOnClass`， `@ConditionalOnMissingBean`等）对这些候选配置类进行筛选，排除掉当前环境不需要的配置。
4.  最终，经过筛选的、有效的自动配置类会被加载并注册到IOC容器中，完成相关组件的自动装配。

这就是SpringBoot自动装配的核心流程。它通过约定大于配置的方式，极大地简化了Spring应用的初始搭建和开发过程。

![](img/998b75f34fadff86783308a1aa15cb60_5.png)

本节课中我们一起学习了SpringBoot自动装配的流程。我们了解到，它始于`main`方法的`run`调用，经由`@SpringBootApplication`和`@EnableAutoConfiguration`注解驱动，最终通过加载和筛选`spring.factories`或`AutoConfiguration.imports`文件中定义的配置类，将必要的Bean自动注册到IOC容器中。掌握这个流程有助于深入理解SpringBoot的便利性及其底层工作原理。