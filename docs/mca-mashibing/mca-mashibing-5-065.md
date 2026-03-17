# 065：SpringBoot启动源码解析一

![](img/090a0ea702f5642e9484c79b41ad8454_1.png)

![](img/090a0ea702f5642e9484c79b41ad8454_3.png)

![](img/090a0ea702f5642e9484c79b41ad8454_5.png)

![](img/090a0ea702f5642e9484c79b41ad8454_7.png)

## 概述
在本节课中，我们将要学习SpringBoot应用程序的启动过程。我们将从主函数开始，一步步深入源码，了解SpringBoot是如何初始化、加载配置并最终启动应用的。这个过程涉及多个关键步骤，包括创建应用上下文、加载监听器、准备环境等。通过本节课的学习，你将能够理解SpringBoot启动的核心流程。

![](img/090a0ea702f5642e9484c79b41ad8454_9.png)

![](img/090a0ea702f5642e9484c79b41ad8454_11.png)

![](img/090a0ea702f5642e9484c79b41ad8454_13.png)

## 启动流程详解

![](img/090a0ea702f5642e9484c79b41ad8454_15.png)

![](img/090a0ea702f5642e9484c79b41ad8454_16.png)

![](img/090a0ea702f5642e9484c79b41ad8454_18.png)

![](img/090a0ea702f5642e9484c79b41ad8454_19.png)

![](img/090a0ea702f5642e9484c79b41ad8454_21.png)

![](img/090a0ea702f5642e9484c79b41ad8454_22.png)

![](img/090a0ea702f5642e9484c79b41ad8454_23.png)

![](img/090a0ea702f5642e9484c79b41ad8454_25.png)

### 第一步：主函数与`run`方法
SpringBoot应用程序的启动入口通常是一个标准的Java主函数。在这个主函数中，我们调用`SpringApplication.run()`方法。

![](img/090a0ea702f5642e9484c79b41ad8454_27.png)

![](img/090a0ea702f5642e9484c79b41ad8454_29.png)

![](img/090a0ea702f5642e9484c79b41ad8454_31.png)

```java
public static void main(String[] args) {
    SpringApplication.run(DemoApplication.class, args);
}
```

![](img/090a0ea702f5642e9484c79b41ad8454_33.png)

![](img/090a0ea702f5642e9484c79b41ad8454_35.png)

当我们调用`run`方法时，SpringBoot会创建一个`SpringApplication`对象，并执行其内部的启动逻辑。

![](img/090a0ea702f5642e9484c79b41ad8454_37.png)

![](img/090a0ea702f5642e9484c79b41ad8454_39.png)

### 第二步：创建`SpringApplication`对象
在`run`方法内部，首先会实例化一个`SpringApplication`对象。这个对象的构造函数会执行一系列初始化操作。

![](img/090a0ea702f5642e9484c79b41ad8454_41.png)

![](img/090a0ea702f5642e9484c79b41ad8454_43.png)

![](img/090a0ea702f5642e9484c79b41ad8454_45.png)

![](img/090a0ea702f5642e9484c79b41ad8454_47.png)

![](img/090a0ea702f5642e9484c79b41ad8454_49.png)

以下是`SpringApplication`构造函数中执行的关键步骤：

![](img/090a0ea702f5642e9484c79b41ad8454_51.png)

![](img/090a0ea702f5642e9484c79b41ad8454_53.png)

![](img/090a0ea702f5642e9484c79b41ad8454_55.png)

![](img/090a0ea702f5642e9484c79b41ad8454_57.png)

![](img/090a0ea702f5642e9484c79b41ad8454_59.png)

1.  **设置资源加载器**：初始化一个资源加载器，用于后续加载类路径资源。
2.  **判断应用程序类型**：判断当前应用是传统的Servlet Web应用（`SERVLET`）、响应式Web应用（`REACTIVE`）还是非Web应用（`NONE`）。这个判断基于类路径中是否存在特定的类。
    *   **公式/判断逻辑**：通过检查类路径中是否存在`DispatcherServlet`、`DispatcherHandler`等类来确定应用类型。
3.  **获取并设置初始化器**：从`META-INF/spring.factories`配置文件中读取`ApplicationContextInitializer`接口的实现类，实例化它们，并保存起来。这些初始化器用于在应用上下文刷新之前进行一些定制操作。
4.  **获取并设置监听器**：同样从`spring.factories`文件中读取`ApplicationListener`接口的实现类，实例化它们。这些监听器用于监听Spring应用生命周期中的各种事件。
5.  **推断主应用类**：通过分析运行时栈信息，找到包含`main`方法的类，即我们的启动类。

上一节我们介绍了主函数的入口，本节中我们来看看`SpringApplication`对象的创建过程。以下是创建过程中加载的关键组件列表：

*   **初始化器**：用于在容器刷新前进行环境准备或上下文修改。
*   **监听器**：用于监听和响应应用启动、环境准备、上下文加载等事件。

### 第三步：执行`run`方法
`SpringApplication`对象创建完成后，会调用其`run`方法，这是启动过程的核心。

![](img/090a0ea702f5642e9484c79b41ad8454_61.png)

![](img/090a0ea702f5642e9484c79b41ad8454_63.png)

![](img/090a0ea702f5642e9484c79b41ad8454_65.png)

![](img/090a0ea702f5642e9484c79b41ad8454_67.png)

`run`方法内部按顺序执行了以下主要步骤：

![](img/090a0ea702f5642e9484c79b41ad8454_69.png)

![](img/090a0ea702f5642e9484c79b41ad8454_71.png)

![](img/090a0ea702f5642e9484c79b41ad8454_72.png)

1.  **启动计时器**：使用`StopWatch`记录应用启动所花费的总时间。
2.  **创建异常报告器**：准备一个集合，用于收集启动过程中可能发生的异常。
3.  **配置无头模式**：设置系统属性`java.awt.headless=true`，确保在缺少显示器、键盘等设备的服务器环境下也能进行基本的图形处理（例如生成验证码图片）。
4.  **获取运行时监听器**：获取`SpringApplicationRunListener`的实例，它用于发布应用启动过程中的各个生命周期事件。这个监听器同样是从`spring.factories`中读取的，默认实现是`EventPublishingRunListener`。
    *   **关键点**：`EventPublishingRunListener`在构造时，会将之前加载的所有`ApplicationListener`监听器都注册到自己内部，这样它就能将接收到的事件广播给所有具体的监听器。
5.  **发布`starting`事件**：监听器发布`ApplicationStartingEvent`事件。此时，那些监听此事件的监听器（例如`LoggingApplicationListener`）会开始工作，初始化日志系统。
6.  **准备环境**：这是非常关键的一步，创建并配置应用运行所需的环境（`Environment`）。
    *   **创建环境对象**：根据应用类型（如`SERVLET`）创建对应的环境对象（如`StandardServletEnvironment`）。
    *   **配置环境**：将命令行参数、系统属性、配置文件（如`application.properties`或`application.yml`）等加载到环境对象中，形成一个统一的属性源。
    *   **发布`environmentPrepared`事件**：监听器发布`ApplicationEnvironmentPreparedEvent`事件。监听此事件的监听器（例如`ConfigFileApplicationListener`）会开始工作，从类路径下加载`application`配置文件。

![](img/090a0ea702f5642e9484c79b41ad8454_74.png)

![](img/090a0ea702f5642e9484c79b41ad8454_76.png)

![](img/090a0ea702f5642e9484c79b41ad8454_78.png)

![](img/090a0ea702f5642e9484c79b41ad8454_80.png)

上一节我们介绍了`SpringApplication`对象的初始化，本节中我们来看看`run`方法执行的核心步骤。以下是环境准备阶段涉及的关键概念：

![](img/090a0ea702f5642e9484c79b41ad8454_82.png)

*   **`Environment`接口**：代表了应用运行的环境，它包含了配置属性（`PropertySource`）和激活的配置文件（`Profile`）。
*   **`PropertySource`**：属性源，可以理解为键值对的来源，例如系统属性、环境变量、配置文件等。
*   **`Profile`**：配置文件，用于区分不同环境（如开发`dev`、测试`test`、生产`prod`）的配置。

![](img/090a0ea702f5642e9484c79b41ad8454_84.png)

![](img/090a0ea702f5642e9484c79b41ad8454_86.png)

![](img/090a0ea702f5642e9484c79b41ad8454_88.png)

### 第四步：创建应用上下文
环境准备就绪后，`run`方法会根据应用类型创建对应的`ApplicationContext`（应用上下文），例如`AnnotationConfigServletWebServerApplicationContext`。这个上下文就是Spring的IoC容器。

![](img/090a0ea702f5642e9484c79b41ad8454_90.png)

![](img/090a0ea702f5642e9484c79b41ad8454_92.png)

### 第五步：准备上下文
在刷新容器之前，会进行一些上下文准备工作，例如设置环境、执行初始化器、发布`contextPrepared`事件等。

### 第六步：刷新上下文
调用上下文的`refresh()`方法。这是Spring框架最核心的方法，它负责：
*   加载Bean定义（例如通过`@ComponentScan`扫描的类，或`@Bean`注解的方法）。
*   初始化Bean工厂。
*   执行Bean工厂后置处理器（这是实现自动配置`@EnableAutoConfiguration`的关键）。
*   注册Bean后置处理器。
*   初始化消息源、事件广播器等。
*   初始化所有单例Bean（非懒加载的）。
*   发布`contextRefreshed`事件。

![](img/090a0ea702f5642e9484c79b41ad8454_94.png)

### 第七步：发布`started`与`running`事件
容器刷新完成后，监听器会依次发布`ApplicationStartedEvent`和`ApplicationReadyEvent`，标志着应用启动完成并已准备就绪。

![](img/090a0ea702f5642e9484c79b41ad8454_96.png)

![](img/090a0ea702f5642e9484c79b41ad8454_98.png)

![](img/090a0ea702f5642e9484c79b41ad8454_100.png)

![](img/090a0ea702f5642e9484c79b41ad8454_102.png)

![](img/090a0ea702f5642e9484c79b41ad8454_104.png)

## 总结
本节课中我们一起学习了SpringBoot应用程序启动源码的初始部分。我们从`main`方法出发，跟踪了`SpringApplication`对象的创建和`run`方法的执行。我们重点分析了：
1.  如何通过`spring.factories`文件加载初始化器和监听器。
2.  事件发布机制如何贯穿启动流程，驱动不同组件（如日志系统、配置文件加载器）在特定时机执行。
3.  环境（`Environment`）的创建和配置过程，它是所有配置属性的统一入口。

![](img/090a0ea702f5642e9484c79b41ad8454_106.png)

![](img/090a0ea702f5642e9484c79b41ad8454_108.png)

![](img/090a0ea702f5642e9484c79b41ad8454_110.png)

![](img/090a0ea702f5642e9484c79b41ad8454_112.png)

![](img/090a0ea702f5642e9484c79b41ad8454_114.png)

虽然我们尚未深入到自动配置（`@EnableAutoConfiguration`）和容器刷新（`refresh()`）的细节，但已经搭建起了SpringBoot启动过程的整体框架。理解这个框架是后续深入分析更复杂机制的基础。下节课我们将继续深入环境准备后的步骤，并开始接触应用上下文的创建与刷新。