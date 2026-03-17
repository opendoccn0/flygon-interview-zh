# 065：P65

![](img/67a23482ee354c023fb7aeeb65a21e38_1.png)

![](img/67a23482ee354c023fb7aeeb65a21e38_3.png)

## 📖 概述
在本节课中，我们将深入学习 Spring Boot 应用程序启动流程的第三部分。我们将重点分析 `prepareContext` 和 `refreshContext` 方法，了解 Spring 上下文环境的准备与刷新过程，并初步接触自动装配的核心原理。通过本节课的学习，你将能够理解 Spring Boot 启动过程中上下文初始化的关键步骤。

---

## 🚀 启动流程核心步骤回顾
上一节我们介绍了 Spring Boot 启动的初始阶段，包括监听器的注册和环境的准备。本节中，我们来看看上下文环境的准备与刷新。

### 1️⃣ 准备上下文环境 (`prepareContext`)
此方法负责为即将创建的 `ApplicationContext` 注入必要的属性和参数。

**核心操作如下：**
*   注册单例 Bean：将 `SpringApplicationArguments`（命令行参数）注册到 Bean 工厂。
*   打印 Banner：如果配置了 Banner，则将其打印并注册到 Bean 工厂。
*   加载主类：通过 `load` 方法，识别并注册启动类（被 `@SpringBootApplication` 注解的类）到 Spring 容器中。

![](img/67a23482ee354c023fb7aeeb65a21e38_5.png)

![](img/67a23482ee354c023fb7aeeb65a21e38_7.png)

**关键代码片段：**
```java
// 注册命令行参数对象
beanFactory.registerSingleton("springApplicationArguments", this.applicationArguments);
// 加载并注册主启动类
load(context, sources.toArray(new Object[0]));
```

![](img/67a23482ee354c023fb7aeeb65a21e38_9.png)

![](img/67a23482ee354c023fb7aeeb65a21e38_11.png)

**以下是 `load` 方法的关键判断逻辑：**
*   判断资源类型（Class、Resource 或 String）。
*   对于 Class 类型（我们的主启动类），检查其是否包含 `@Component` 注解或其派生注解（如 `@SpringBootApplication` 元注解中包含 `@Component`）。
*   验证通过后，调用 `register` 方法，将启动类的 BeanDefinition 注册到容器中。

![](img/67a23482ee354c023fb7aeeb65a21e38_13.png)

![](img/67a23482ee354c023fb7aeeb65a21e38_15.png)

![](img/67a23482ee354c023fb7aeeb65a21e38_17.png)

![](img/67a23482ee354c023fb7aeeb65a21e38_19.png)

![](img/67a23482ee354c023fb7aeeb65a21e38_21.png)

![](img/67a23482ee354c023fb7aeeb65a21e38_23.png)

![](img/67a23482ee354c023fb7aeeb65a21e38_25.png)

### 2️⃣ 刷新上下文环境 (`refreshContext`)
这是整个启动流程中最核心、最复杂的环节，它直接调用了 Spring 框架的 `AbstractApplicationContext.refresh()` 方法。此方法完成了 IoC 容器的初始化、Bean 的实例化及自动装配等核心工作。

**该方法内部执行了多个关键步骤，以下是其主要阶段：**

*   **准备刷新**：设置启动时间、激活状态、初始化属性源（PropertySources）等。
*   **准备 BeanFactory**：获取 `BeanFactory`（默认为 `DefaultListableBeanFactory`），并对其进行配置，例如设置类加载器、表达式解析器等。
*   **执行 BeanFactory 后置处理器**：**这是自动装配发生的关键阶段**。`invokeBeanFactoryPostProcessors(beanFactory)` 方法会调用所有 `BeanFactoryPostProcessor`。其中，`ConfigurationClassPostProcessor` 会解析 `@Configuration` 类，并处理 `@EnableAutoConfiguration` 注解，从而触发自动配置类的加载与注册。
*   **注册 Bean 后置处理器**：注册 `BeanPostProcessor`，它们将在 Bean 初始化前后进行干预。
*   **初始化消息源与事件广播器**：支持国际化与事件驱动模型。
*   **初始化其他特殊的单例 Bean**：初始化所有非懒加载的单例 Bean。
*   **完成刷新**：发布上下文刷新完成事件，完成容器的初始化。

![](img/67a23482ee354c023fb7aeeb65a21e38_27.png)

![](img/67a23482ee354c023fb7aeeb65a21e38_29.png)

![](img/67a23482ee354c023fb7aeeb65a21e38_31.png)

**核心概念公式：**
```
Spring Boot 启动 ≈ SpringApplication.run()
                ≈ 创建上下文 + prepareContext() + refreshContext()
                ≈ BeanDefinition 加载注册 + BeanFactoryPostProcessor 执行 (触发自动装配) + Bean 实例化
```

![](img/67a23482ee354c023fb7aeeb65a21e38_33.png)

![](img/67a23482ee354c023fb7aeeb65a21e38_35.png)

![](img/67a23482ee354c023fb7aeeb65a21e38_37.png)

![](img/67a23482ee354c023fb7aeeb65a21e38_39.png)

![](img/67a23482ee354c023fb7aeeb65a21e38_41.png)

![](img/67a23482ee354c023fb7aeeb65a21e38_43.png)

![](img/67a23482ee354c023fb7aeeb65a21e38_45.png)

---

![](img/67a23482ee354c023fb7aeeb65a21e38_47.png)

![](img/67a23482ee354c023fb7aeeb65a21e38_49.png)

![](img/67a23482ee354c023fb7aeeb65a21e38_51.png)

![](img/67a23482ee354c023fb7aeeb65a21e38_53.png)

![](img/67a23482ee354c023fb7aeeb65a21e38_55.png)

![](img/67a23482ee354c023fb7aeeb65a21e38_57.png)

![](img/67a23482ee354c023fb7aeeb65a21e38_59.png)

![](img/67a23482ee354c023fb7aeeb65a21e38_61.png)

![](img/67a23482ee354c023fb7aeeb65a21e38_63.png)

![](img/67a23482ee354c023fb7aeeb65a21e38_65.png)

![](img/67a23482ee354c023fb7aeeb65a21e38_67.png)

![](img/67a23482ee354c023fb7aeeb65a21e38_69.png)

![](img/67a23482ee354c023fb7aeeb65a21e38_71.png)

## 🔍 自动装配原理初探
在 `refreshContext` 的 `invokeBeanFactoryPostProcessors` 阶段，`ConfigurationClassPostProcessor` 会处理主启动类上的 `@SpringBootApplication` 注解。该注解是一个组合注解，包含了 `@EnableAutoConfiguration`。

![](img/67a23482ee354c023fb7aeeb65a21e38_73.png)

![](img/67a23482ee354c023fb7aeeb65a21e38_75.png)

![](img/67a23482ee354c023fb7aeeb65a21e38_77.png)

![](img/67a23482ee354c023fb7aeeb65a21e38_79.png)

![](img/67a23482ee354c023fb7aeeb65a21e38_81.png)

![](img/67a23482ee354c023fb7aeeb65a21e38_83.png)

**`@EnableAutoConfiguration` 的关键在于导入了一个 `AutoConfigurationImportSelector`。**
这个选择器会从 `META-INF/spring.factories` 文件中读取 `org.springframework.boot.autoconfigure.EnableAutoConfiguration` 键对应的所有自动配置类的全限定名，然后经过过滤（根据条件注解如 `@ConditionalOnClass`），将符合条件的配置类加载到当前 Spring 容器中，从而实现“开箱即用”的自动装配效果。

![](img/67a23482ee354c023fb7aeeb65a21e38_85.png)

![](img/67a23482ee354c023fb7aeeb65a21e38_87.png)

![](img/67a23482ee354c023fb7aeeb65a21e38_89.png)

![](img/67a23482ee354c023fb7aeeb65a21e38_91.png)

![](img/67a23482ee354c023fb7aeeb65a21e38_92.png)

**简单流程概括：**
1.  `@SpringBootApplication` -> `@EnableAutoConfiguration`
2.  `@EnableAutoConfiguration` -> `AutoConfigurationImportSelector`
3.  `AutoConfigurationImportSelector` -> 读取 `spring.factories` -> 获取自动配置类列表
4.  过滤自动配置类 -> 注册有效的配置类到容器 -> 这些配置类定义所需的 Bean

![](img/67a23482ee354c023fb7aeeb65a21e38_94.png)

![](img/67a23482ee354c023fb7aeeb65a21e38_96.png)

![](img/67a23482ee354c023fb7aeeb65a21e38_98.png)

![](img/67a23482ee354c023fb7aeeb65a21e38_100.png)

![](img/67a23482ee354c023fb7aeeb65a21e38_102.png)

![](img/67a23482ee354c023fb7aeeb65a21e38_104.png)

![](img/67a23482ee354c023fb7aeeb65a21e38_106.png)

![](img/67a23482ee354c023fb7aeeb65a21e38_108.png)

![](img/67a23482ee354c023fb7aeeb65a21e38_110.png)

![](img/67a23482ee354c023fb7aeeb65a21e38_112.png)

![](img/67a23482ee354c023fb7aeeb65a21e38_114.png)

![](img/67a23482ee354c023fb7aeeb65a21e38_116.png)

---

![](img/67a23482ee354c023fb7aeeb65a21e38_118.png)

![](img/67a23482ee354c023fb7aeeb65a21e38_120.png)

![](img/67a23482ee354c023fb7aeeb65a21e38_122.png)

![](img/67a23482ee354c023fb7aeeb65a21e38_123.png)

![](img/67a23482ee354c023fb7aeeb65a21e38_125.png)

![](img/67a23482ee354c023fb7aeeb65a21e38_127.png)

![](img/67a23482ee354c023fb7aeeb65a21e38_129.png)

![](img/67a23482ee354c023fb7aeeb65a21e38_131.png)

![](img/67a23482ee354c023fb7aeeb65a21e38_133.png)

![](img/67a23482ee354c023fb7aeeb65a21e38_135.png)

![](img/67a23482ee354c023fb7aeeb65a21e38_137.png)

![](img/67a23482ee354c023fb7aeeb65a21e38_139.png)

![](img/67a23482ee354c023fb7aeeb65a21e38_141.png)

![](img/67a23482ee354c023fb7aeeb65a21e38_143.png)

## 📝 总结
本节课我们一起学习了 Spring Boot 启动过程中两个至关重要的阶段：`prepareContext` 和 `refreshContext`。

![](img/67a23482ee354c023fb7aeeb65a21e38_145.png)

![](img/67a23482ee354c023fb7aeeb65a21e38_147.png)

![](img/67a23482ee354c023fb7aeeb65a21e38_149.png)

![](img/67a23482ee354c023fb7aeeb65a21e38_151.png)

![](img/67a23482ee354c023fb7aeeb65a21e38_153.png)

![](img/67a23482ee354c023fb7aeeb65a21e38_155.png)

*   **`prepareContext`** 主要完成了启动类 BeanDefinition 的注册，为容器刷新做好了准备。
*   **`refreshContext`** 是 Spring 容器初始化的核心，它触发了 Bean 工厂后置处理器的执行，而**自动装配的核心逻辑正是在这个阶段（通过 `BeanFactoryPostProcessor`）被触发和完成的**。

![](img/67a23482ee354c023fb7aeeb65a21e38_157.png)

![](img/67a23482ee354c023fb7aeeb65a21e38_159.png)

![](img/67a23482ee354c023fb7aeeb65a21e38_161.png)

![](img/67a23482ee354c023fb7aeeb65a21e38_163.png)

![](img/67a23482ee354c023fb7aeeb65a21e38_165.png)

![](img/67a23482ee354c023fb7aeeb65a21e38_167.png)

![](img/67a23482ee354c023fb7aeeb65a21e38_169.png)

![](img/67a23482ee354c023fb7aeeb65a21e38_171.png)

理解 `refresh()` 方法的流程是理解 Spring 及 Spring Boot 框架如何工作的基石。虽然细节繁多，但抓住 `BeanFactoryPostProcessor` 这个扩展点，就能把握住自动装配的命脉。在接下来的课程中，我们将深入自动装配的源码，详细分析其加载和过滤机制。