# 066：SpringBoot启动源码解析二

![](img/7f27182919c0d7b2668c044a285e7f80_1.png)

![](img/7f27182919c0d7b2668c044a285e7f80_3.png)

![](img/7f27182919c0d7b2668c044a285e7f80_5.png)

![](img/7f27182919c0d7b2668c044a285e7f80_7.png)

在本节课中，我们将要学习SpringBoot应用程序启动过程中，环境准备和应用程序上下文创建的核心步骤。我们将深入分析`prepareEnvironment`和`createApplicationContext`方法，了解SpringBoot如何加载配置、初始化关键组件，为后续的Bean加载和容器刷新做好准备。

![](img/7f27182919c0d7b2668c044a285e7f80_9.png)

上一节我们介绍了SpringApplication对象的创建和初始监听器的启动，本节中我们来看看启动过程中至关重要的环境准备和上下文创建环节。

## 环境准备 (prepareEnvironment)

![](img/7f27182919c0d7b2668c044a285e7f80_11.png)

![](img/7f27182919c0d7b2668c044a285e7f80_12.png)

环境是Spring应用程序运行的基础，它包含了系统属性、环境变量、配置文件参数等所有配置信息。`prepareEnvironment`方法负责创建并配置这个环境对象。

### 1. 获取或创建环境对象

首先，SpringBoot会根据应用程序类型（如SERVLET）创建对应的环境对象，例如`StandardServletEnvironment`。

![](img/7f27182919c0d7b2668c044a285e7f80_14.png)

```java
ConfigurableEnvironment environment = getOrCreateEnvironment();
```

在创建`StandardServletEnvironment`对象时，其父类构造方法会默认加载4个属性源：
*   `servletConfigInitParams`: Servlet配置初始化参数。
*   `servletContextInitParams`: Servlet上下文初始化参数。
*   `systemProperties`: 系统属性（JVM参数）。
*   `systemEnvironment`: 系统环境变量。

![](img/7f27182919c0d7b2668c044a285e7f80_16.png)

![](img/7f27182919c0d7b2668c044a285e7f80_18.png)

以下是创建环境对象时加载的默认属性源：
1.  Servlet配置初始化参数
2.  Servlet上下文初始化参数
3.  系统属性
4.  系统环境变量

### 2. 配置环境 (configureEnvironment)

![](img/7f27182919c0d7b2668c044a285e7f80_20.png)

此步骤主要向环境中添加一些服务，例如类型转换服务(`ConversionService`)，它包含了大量的转换器(`Converter`)和格式化器(`Formatter`)，为后续的属性绑定和类型转换提供支持。

![](img/7f27182919c0d7b2668c044a285e7f80_22.png)

```java
configureEnvironment(environment, applicationArguments.getSourceArgs());
```

### 3. 配置属性源和Profile

![](img/7f27182919c0d7b2668c044a285e7f80_24.png)

这一步会处理`PropertySource`和`Profile`。
*   `PropertySource`: 管理配置属性的来源。
*   `Profile`: 代表不同的运行环境（如dev, test, prod）。

![](img/7f27182919c0d7b2668c044a285e7f80_26.png)

方法`configurePropertySources`会添加一个名为`configurationProperties`的属性源。`configureProfiles`则会读取`spring.profiles.active`配置，设置当前激活的Profile。

![](img/7f27182919c0d7b2668c044a285e7f80_28.png)

![](img/7f27182919c0d7b2668c044a285e7f80_29.png)

![](img/7f27182919c0d7b2668c044a285e7f80_31.png)

### 4. 监听器环境准备事件

发布`ApplicationEnvironmentPreparedEvent`事件，触发相关的监听器进行环境配置。这是加载外部配置文件（如`application.yml`）的关键环节。

![](img/7f27182919c0d7b2668c044a285e7f80_33.png)

```java
listeners.environmentPrepared(environment);
```

![](img/7f27182919c0d7b2668c044a285e7f80_35.png)

![](img/7f27182919c0d7b2668c044a285e7f80_37.png)

![](img/7f27182919c0d7b2668c044a285e7f80_39.png)

![](img/7f27182919c0d7b2668c044a285e7f80_40.png)

其中一个重要的监听器是`ConfigFileApplicationListener`，它完成了以下工作：
*   添加`RandomValuePropertySource`，支持`${random.*}`配置。
*   使用`PropertySourceLoader`（支持properties和yaml格式）加载`application.properties`或`application.yml`等配置文件，并将其属性添加到环境中。

至此，一个包含了默认属性、系统属性、命令行参数以及外部配置文件属性的完整环境就准备就绪了。

![](img/7f27182919c0d7b2668c044a285e7f80_42.png)

## 创建并准备应用上下文 (createApplicationContext & prepareContext)

环境准备好之后，下一步就是创建IoC容器，即`ApplicationContext`。

### 1. 创建应用上下文实例

根据应用程序类型，通过反射实例化对应的上下文类。对于Web应用，通常是`AnnotationConfigServletWebServerApplicationContext`。

![](img/7f27182919c0d7b2668c044a285e7f80_44.png)

```java
protected ConfigurableApplicationContext createApplicationContext() {
    Class<?> contextClass = this.applicationContextClass;
    if (contextClass == null) {
        try {
            // 根据应用类型决定上下文类
            contextClass = Class.forName(DEFAULT_CONTEXT_CLASS);
        } catch (ClassNotFoundException ex) {
            // ... 异常处理
        }
    }
    // 通过反射创建实例
    return (ConfigurableApplicationContext) BeanUtils.instantiateClass(contextClass);
}
```

![](img/7f27182919c0d7b2668c044a285e7f80_46.png)

![](img/7f27182919c0d7b2668c044a285e7f80_48.png)

在这个上下文对象的构造过程中，会创建两个重要组件：
*   `AnnotatedBeanDefinitionReader`: 用于注册Bean定义，特别是通过注解（如`@Configuration`）定义的Bean。
*   `ClassPathBeanDefinitionScanner`: 用于扫描类路径，识别并注册组件（如`@Component`, `@Service`）。

![](img/7f27182919c0d7b2668c044a285e7f80_50.png)

### 2. 准备应用上下文 (prepareContext)

![](img/7f27182919c0d7b2668c044a285e7f80_52.png)

![](img/7f27182919c0d7b2668c044a285e7f80_54.png)

![](img/7f27182919c0d7b2668c044a285e7f80_56.png)

上下文对象创建后，还是一个“空壳”，需要为其注入必要的依赖和配置。

![](img/7f27182919c0d7b2668c044a285e7f80_58.png)

![](img/7f27182919c0d7b2668c044a285e7f80_60.png)

**a. 设置环境**
将前面准备好的环境对象设置到上下文及其内部的`reader`和`scanner`中。

```java
context.setEnvironment(environment);
```

**b. 后置处理及应用初始化器**
调用`postProcessApplicationContext`方法，主要工作是执行在启动时收集到的`ApplicationContextInitializer`。

以下是初始化器执行的关键操作：
1.  向容器中添加`BeanFactoryPostProcessor`，例如`ConfigurationWarningsPostProcessor`（用于配置警告）和`CachingMetadataReaderFactoryPostProcessor`（用于缓存元数据，提升性能）。
2.  向容器中注册一些特殊的单例Bean，例如`applicationArguments`。
3.  向事件监听器列表中添加一些特定的监听器。

![](img/7f27182919c0d7b2668c044a285e7f80_62.png)

**c. 发布上下文准备事件**
发布`ApplicationContextInitializedEvent`事件，通知相关的监听器上下文已初始化完成。

**d. 打印启动信息**
调用`logStartupInfo`方法，在控制台打印SpringBoot的Banner以及应用启动的基本信息，如PID、运行路径等。

**e. 添加特定的单例Bean**
通过`addBootstraptSingletonBeans`方法，将一些SpringBoot运行所需的特殊对象（如`applicationArguments`）注册为容器的单例Bean。

![](img/7f27182919c0d7b2668c044a285e7f80_64.png)

本节课中我们一起学习了SpringBoot启动过程中环境准备和应用上下文创建的核心阶段。我们看到了SpringBoot如何构建一个包含所有配置信息的环境，以及如何一步步创建并初始化IoC容器，为其填充必要的组件和配置。下一节，我们将进入启动流程最核心的环节——**容器的刷新(`refreshContext`)**，这是所有Bean被实例化、依赖注入以及应用最终启动完成的关键步骤。