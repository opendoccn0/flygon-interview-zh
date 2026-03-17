# 063：Spring Boot启动源码解析一 🚀

![](img/45a9e3ffce4c854d00a1fa910b3ef9cf_1.png)

![](img/45a9e3ffce4c854d00a1fa910b3ef9cf_3.png)

## 概述
在本节课中，我们将一起学习Spring Boot应用程序的启动过程。我们将从`main`函数开始，逐步深入源码，了解Spring Boot是如何一步步初始化并启动的。通过本节课的学习，你将掌握阅读Spring Boot源码的基本方法，并理解其启动流程中的关键步骤。

---

## 启动入口与SpringApplication对象创建

![](img/45a9e3ffce4c854d00a1fa910b3ef9cf_5.png)

![](img/45a9e3ffce4c854d00a1fa910b3ef9cf_7.png)

上一节我们介绍了课程概述，本节中我们来看看Spring Boot的启动入口。

Spring Boot应用程序通常通过一个`main`函数启动，其核心代码如下：

```java
@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class, args);
    }
}
```

![](img/45a9e3ffce4c854d00a1fa910b3ef9cf_9.png)

![](img/45a9e3ffce4c854d00a1fa910b3ef9cf_11.png)

![](img/45a9e3ffce4c854d00a1fa910b3ef9cf_13.png)

![](img/45a9e3ffce4c854d00a1fa910b3ef9cf_15.png)

![](img/45a9e3ffce4c854d00a1fa910b3ef9cf_17.png)

![](img/45a9e3ffce4c854d00a1fa910b3ef9cf_19.png)

启动过程始于`SpringApplication.run(Class<?> primarySource, String... args)`这个静态方法。为了理解其内部机制，我们需要进入`run`方法内部进行调试。

![](img/45a9e3ffce4c854d00a1fa910b3ef9cf_21.png)

![](img/45a9e3ffce4c854d00a1fa910b3ef9cf_23.png)

![](img/45a9e3ffce4c854d00a1fa910b3ef9cf_25.png)

![](img/45a9e3ffce4c854d00a1fa910b3ef9cf_27.png)

进入`run`方法后，你会发现它内部又调用了另一个`run`方法。继续深入，会看到首先创建了一个`SpringApplication`对象。

![](img/45a9e3ffce4c854d00a1fa910b3ef9cf_29.png)

![](img/45a9e3ffce4c854d00a1fa910b3ef9cf_31.png)

![](img/45a9e3ffce4c854d00a1fa910b3ef9cf_33.png)

![](img/45a9e3ffce4c854d00a1fa910b3ef9cf_35.png)

![](img/45a9e3ffce4c854d00a1fa910b3ef9cf_37.png)

```java
public static ConfigurableApplicationContext run(Class<?> primarySource, String... args) {
    return run(new Class<?>[] { primarySource }, args);
}

![](img/45a9e3ffce4c854d00a1fa910b3ef9cf_39.png)

![](img/45a9e3ffce4c854d00a1fa910b3ef9cf_41.png)

![](img/45a9e3ffce4c854d00a1fa910b3ef9cf_43.png)

public static ConfigurableApplicationContext run(Class<?>[] primarySources, String[] args) {
    return new SpringApplication(primarySources).run(args);
}
```

![](img/45a9e3ffce4c854d00a1fa910b3ef9cf_45.png)

![](img/45a9e3ffce4c854d00a1fa910b3ef9cf_47.png)

![](img/45a9e3ffce4c854d00a1fa910b3ef9cf_49.png)

![](img/45a9e3ffce4c854d00a1fa910b3ef9cf_51.png)

除了使用静态方法，你也可以显式地创建`SpringApplication`对象并进行配置：

![](img/45a9e3ffce4c854d00a1fa910b3ef9cf_53.png)

```java
SpringApplication sa = new SpringApplication(DemoApplication.class);
sa.setBannerMode(Banner.Mode.OFF);
sa.run(args);
```

![](img/45a9e3ffce4c854d00a1fa910b3ef9cf_55.png)

![](img/45a9e3ffce4c854d00a1fa910b3ef9cf_57.png)

![](img/45a9e3ffce4c854d00a1fa910b3ef9cf_59.png)

![](img/45a9e3ffce4c854d00a1fa910b3ef9cf_61.png)

![](img/45a9e3ffce4c854d00a1fa910b3ef9cf_63.png)

![](img/45a9e3ffce4c854d00a1fa910b3ef9cf_65.png)

![](img/45a9e3ffce4c854d00a1fa910b3ef9cf_67.png)

创建`SpringApplication`对象是其启动流程的第一步，接下来我们进入其构造方法，看看它做了哪些初始化工作。

![](img/45a9e3ffce4c854d00a1fa910b3ef9cf_69.png)

![](img/45a9e3ffce4c854d00a1fa910b3ef9cf_71.png)

![](img/45a9e3ffce4c854d00a1fa910b3ef9cf_73.png)

![](img/45a9e3ffce4c854d00a1fa910b3ef9cf_75.png)

---

![](img/45a9e3ffce4c854d00a1fa910b3ef9cf_77.png)

![](img/45a9e3ffce4c854d00a1fa910b3ef9cf_79.png)

![](img/45a9e3ffce4c854d00a1fa910b3ef9cf_81.png)

![](img/45a9e3ffce4c854d00a1fa910b3ef9cf_83.png)

![](img/45a9e3ffce4c854d00a1fa910b3ef9cf_85.png)

## SpringApplication构造方法解析

![](img/45a9e3ffce4c854d00a1fa910b3ef9cf_87.png)

![](img/45a9e3ffce4c854d00a1fa910b3ef9cf_89.png)

上一节我们看到了`SpringApplication`对象的创建，本节中我们来详细分析其构造方法内部都做了什么。

![](img/45a9e3ffce4c854d00a1fa910b3ef9cf_91.png)

![](img/45a9e3ffce4c854d00a1fa910b3ef9cf_92.png)

![](img/45a9e3ffce4c854d00a1fa910b3ef9cf_94.png)

![](img/45a9e3ffce4c854d00a1fa910b3ef9cf_96.png)

进入`SpringApplication`的构造方法，首先阅读类注释非常重要。注释说明了这个类用于引导和启动Spring应用，并概述了启动一个应用所需的几个关键步骤：
1.  创建一个`ApplicationContext`实例（即IoC容器）。
2.  注册命令行属性源，以便支持如`--server.port=8081`这样的启动参数。
3.  刷新应用上下文，加载所有单例Bean，并触发相关的Bean后置处理器。

以下是构造方法中执行的关键步骤：

1.  **设置资源加载器（ResourceLoader）**：初始值为`null`。
2.  **推断Web应用类型**：判断当前应用是传统的Servlet应用（`SERVLET`）、响应式Web应用（`REACTIVE`）还是非Web应用（`NONE`）。这个类型在后续创建环境时至关重要。
3.  **获取并设置初始化器（Initializers）**：从`spring.factories`配置文件中读取`ApplicationContextInitializer`的实现类并实例化。
4.  **获取并设置监听器（Listeners）**：从`spring.factories`配置文件中读取`ApplicationListener`的实现类并实例化。
5.  **推断主应用类**：通过分析运行时栈信息，找到包含`main`方法的启动类。

其中，**推断Web应用类型**和**从`spring.factories`加载组件**是两个核心环节。

### 推断Web应用类型
该方法（`WebApplicationType.deduceFromClasspath()`）会检查类路径下是否存在特定的类（如`DispatcherServlet`、`DispatcherHandler`），从而判断应用类型。对于我们常见的Spring MVC应用，通常会返回`SERVLET`。

### 从spring.factories加载组件
`spring.factories`是Spring Boot自动配置的核心文件之一，位于`META-INF`目录下。`SpringApplication`在启动时会读取该文件，获取并实例化两类关键组件：
*   **初始化器（ApplicationContextInitializer）**：用于在`ApplicationContext`刷新之前进行一些初始化操作。
*   **监听器（ApplicationListener）**：用于监听Spring应用生命周期中的各种事件。

加载过程通过`SpringFactoriesLoader.loadFactoryNames`方法完成，该方法会扫描所有jar包中的`spring.factories`文件，将指定类型的全限定类名取出，然后通过反射进行实例化，并缓存起来以提高后续读取效率。

![](img/45a9e3ffce4c854d00a1fa910b3ef9cf_98.png)

---

![](img/45a9e3ffce4c854d00a1fa910b3ef9cf_100.png)

![](img/45a9e3ffce4c854d00a1fa910b3ef9cf_102.png)

![](img/45a9e3ffce4c854d00a1fa910b3ef9cf_104.png)

![](img/45a9e3ffce4c854d00a1fa910b3ef9cf_106.png)

![](img/45a9e3ffce4c854d00a1fa910b3ef9cf_107.png)

## 启动流程核心步骤（run方法）

![](img/45a9e3ffce4c854d00a1fa910b3ef9cf_109.png)

上一节我们完成了`SpringApplication`对象的初始化，本节中我们来看看其`run`方法的核心执行流程。

![](img/45a9e3ffce4c854d00a1fa910b3ef9cf_111.png)

![](img/45a9e3ffce4c854d00a1fa910b3ef9cf_113.png)

![](img/45a9e3ffce4c854d00a1fa910b3ef9cf_115.png)

![](img/45a9e3ffce4c854d00a1fa910b3ef9cf_117.png)

创建好`SpringApplication`对象后，便会调用其`run(String... args)`方法，这是整个启动过程的核心。我们按顺序分析其中的关键步骤：

![](img/45a9e3ffce4c854d00a1fa910b3ef9cf_119.png)

### 1. 启动计时器
首先创建一个`StopWatch`对象，用于记录整个应用启动所花费的时间。

![](img/45a9e3ffce4c854d00a1fa910b3ef9cf_121.png)

![](img/45a9e3ffce4c854d00a1fa910b3ef9cf_123.png)

### 2. 配置无头模式
设置系统属性`java.awt.headless`为`true`。这对于服务器环境是必要的，因为它可能没有显示设备、键盘或鼠标，但某些操作（如图像处理）仍然需要这个设置。

### 3. 获取运行时监听器
调用`getRunListeners()`方法获取`SpringApplicationRunListener`的实例。这里同样利用了`spring.factories`机制，默认会加载`EventPublishingRunListener`。

**关键点**：`EventPublishingRunListener`在实例化时，会将之前从`spring.factories`加载的11个`ApplicationListener`监听器都注册到自己内部。这样，它就能作为事件发布中心，将Spring Boot启动过程中的各种事件广播给这些具体的监听器。

### 4. 发布应用启动事件
监听器准备就绪后，便发布第一个事件：`ApplicationStartingEvent`。
*   `EventPublishingRunListener`会接收到这个事件。
*   它从自己持有的监听器集合中，**过滤出能处理`ApplicationStartingEvent`事件的监听器**。在11个默认监听器中，通常只有少数几个（如日志系统初始化监听器）会对这个初始事件感兴趣。
*   然后，依次调用这些监听器的`onApplicationEvent`方法。

例如，`LoggingApplicationListener`会在此阶段初始化日志系统；`BackgroundPreinitializer`可能会启动后台线程来预初始化一些服务（如转换器、验证器）。

### 5. 准备环境
环境（`Environment`）包含了应用运行所需的所有配置属性。`prepareEnvironment()`方法负责创建和配置环境。
*   **创建环境**：根据之前推断的Web应用类型（`SERVLET`），创建一个`StandardServletEnvironment`实例。
*   **配置环境**：
    *   配置属性转换服务（`ConversionService`）。
    *   处理命令行参数（`--`开头的参数），将其作为属性源加入环境。
    *   处理`spring.profiles.active`配置，设置活动的Profile。
    *   加载默认的配置文件（如`application.properties`或`application.yml`）。**注意**：这一步是通过监听`ApplicationEnvironmentPreparedEvent`事件的监听器（如`ConfigFileApplicationListener`）来完成的，它会在环境准备好后触发，从而读取并解析我们的配置文件。

### 6. 打印Banner
环境准备完毕后，会打印Spring Boot的启动Banner。这一步发生在环境准备事件之后。

![](img/45a9e3ffce4c854d00a1fa910b3ef9cf_125.png)

![](img/45a9e3ffce4c854d00a1fa910b3ef9cf_127.png)

---

![](img/45a9e3ffce4c854d00a1fa910b3ef9cf_129.png)

![](img/45a9e3ffce4c854d00a1fa910b3ef9cf_131.png)

![](img/45a9e3ffce4c854d00a1fa910b3ef9cf_133.png)

![](img/45a9e3ffce4c854d00a1fa910b3ef9cf_135.png)

![](img/45a9e3ffce4c854d00a1fa910b3ef9cf_137.png)

## 总结

本节课我们一起学习了Spring Boot启动源码的初始部分。我们从`main`函数入口开始，跟踪了`SpringApplication`对象的创建和初始化过程，了解了它如何推断应用类型、如何通过`spring.factories`机制加载初始化器和监听器。接着，我们深入分析了`run`方法的核心步骤，包括启动计时、获取监听器、发布启动事件以及准备应用环境。

![](img/45a9e3ffce4c854d00a1fa910b3ef9cf_139.png)

![](img/45a9e3ffce4c854d00a1fa910b3ef9cf_141.png)

![](img/45a9e3ffce4c854d00a1fa910b3ef9cf_143.png)

![](img/45a9e3ffce4c854d00a1fa910b3ef9cf_145.png)

![](img/45a9e3ffce4c854d00a1fa910b3ef9cf_147.png)

![](img/45a9e3ffce4c854d00a1fa910b3ef9cf_149.png)

![](img/45a9e3ffce4c854d00a1fa910b3ef9cf_150.png)

![](img/45a9e3ffce4c854d00a1fa910b3ef9cf_151.png)

关键点在于理解**事件驱动模型**在Spring Boot启动过程中的作用。`EventPublishingRunListener`作为事件发布者，在启动的不同阶段发布不同事件（如`ApplicationStartingEvent`, `ApplicationEnvironmentPreparedEvent`），而具体的功能监听器则监听这些事件并执行相应的初始化逻辑（如初始化日志、读取配置文件）。

![](img/45a9e3ffce4c854d00a1fa910b3ef9cf_153.png)

这个过程虽然涉及较多细节，但主线清晰：**准备基础组件 -> 发布事件 -> 监听器响应事件执行具体任务 -> 为下一步（创建上下文）准备所需环境**。下节课我们将继续学习`run`方法的后续步骤，即`ApplicationContext`的创建与刷新过程。