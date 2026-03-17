# 064：Spring Boot启动源码解析二 🚀

![](img/731b67669fe2a61e376fee98132ed6cf_1.png)

![](img/731b67669fe2a61e376fee98132ed6cf_3.png)

![](img/731b67669fe2a61e376fee98132ed6cf_5.png)

![](img/731b67669fe2a61e376fee98132ed6cf_7.png)

![](img/731b67669fe2a61e376fee98132ed6cf_9.png)

## 概述
在本节课中，我们将继续深入解析Spring Boot的启动过程。我们将重点关注应用程序环境的准备、配置文件的加载、监听器的处理以及应用上下文的创建与初始化。通过本节的学习，你将清晰地理解Spring Boot启动时如何构建其运行环境。

---

## 环境准备与配置 🌍

![](img/731b67669fe2a61e376fee98132ed6cf_11.png)

上一节我们介绍了Spring Boot启动的初始步骤，本节中我们来看看Spring Boot如何准备其运行环境。

### 创建或获取环境对象
首先，Spring Boot需要获取或创建一个`ConfigurableEnvironment`对象。由于在之前的步骤中并未创建环境，因此这里会进行创建操作。

```java
ConfigurableEnvironment environment = getOrCreateEnvironment();
```

创建过程会根据应用程序的类型（如`SERVLET`、`REACTIVE`等）来决定具体创建哪种环境对象。对于标准的Web应用，会创建`StandardServletEnvironment`对象。

**关键点**：在创建环境对象时，其父类的构造方法会默认加载四类属性源：
1.  `servletConfigInitParams` - Servlet配置初始化参数。
2.  `servletContextInitParams` - Servlet上下文初始化参数。
3.  `systemProperties` - 系统属性。
4.  `systemEnvironment` - 系统环境变量。

这些属性为应用程序提供了基础的配置信息。

### 配置环境属性
环境对象创建后，需要对其进行配置，主要是设置类型转换服务。

```java
configureEnvironment(environment, applicationArguments.getSourceArgs());
```

![](img/731b67669fe2a61e376fee98132ed6cf_13.png)

此步骤会创建一个`ApplicationConversionService`实例，并向其中注册大量的**转换器（Converter）**和**格式化器（Formatter）**。这些组件负责处理配置文件中各种数据类型的转换（例如字符串转数字、日期格式化等），之后会被设置到环境对象中，供后续使用。

![](img/731b67669fe2a61e376fee98132ed6cf_15.png)

![](img/731b67669fe2a61e376fee98132ed6cf_17.png)

![](img/731b67669fe2a61e376fee98132ed6cf_19.png)

### 配置属性源与Profile
接下来，Spring Boot会处理自定义的配置属性源和激活的Profile。

*   **配置属性源**：此步骤会检查并添加一个名为`configurationProperties`的属性源。如果不存在，则会创建并添加到环境属性源列表中。
*   **配置Profile**：Profile用于支持多环境配置（如dev, test, prod）。此步骤会读取`spring.profiles.active`配置，将激活的Profile设置到环境中。

### 附加属性源
随后，执行`ConfigurationPropertySources.attach(environment)`方法。其核心作用是确保环境中的属性源支持`ConfigurationProperty`的抽象，以便Spring Boot的统一配置属性处理机制能够正常工作。它会将现有的属性源包装成`ConfigurationPropertySource`。

![](img/731b67669fe2a61e376fee98132ed6cf_21.png)

### 发布环境准备事件
环境配置完成后，Spring Boot会发布一个`ApplicationEnvironmentPreparedEvent`事件。

![](img/731b67669fe2a61e376fee98132ed6cf_23.png)

![](img/731b67669fe2a61e376fee98132ed6cf_25.png)

```java
listeners.environmentPrepared(environment);
```

![](img/731b67669fe2a61e376fee98132ed6cf_27.png)

![](img/731b67669fe2a61e376fee98132ed6cf_29.png)

![](img/731b67669fe2a61e376fee98132ed6cf_31.png)

![](img/731b67669fe2a61e376fee98132ed6cf_33.png)

以下是该事件触发的主要处理流程：

![](img/731b67669fe2a61e376fee98132ed6cf_35.png)

![](img/731b67669fe2a61e376fee98132ed6cf_37.png)

![](img/731b67669fe2a61e376fee98132ed6cf_39.png)

1.  **获取并过滤监听器**：从之前加载的所有监听器中，筛选出能处理`ApplicationEnvironmentPreparedEvent`事件的监听器。
2.  **执行监听器逻辑**：依次执行这些监听器的`onApplicationEvent`方法。其中最关键的是`ConfigFileApplicationListener`。

### 配置文件加载器
`ConfigFileApplicationListener`负责加载应用程序的配置文件（如`application.properties`或`application.yml`）。

![](img/731b67669fe2a61e376fee98132ed6cf_41.png)

![](img/731b67669fe2a61e376fee98132ed6cf_43.png)

![](img/731b67669fe2a61e376fee98132ed6cf_45.png)

![](img/731b67669fe2a61e376fee98132ed6cf_47.png)

![](img/731b67669fe2a61e376fee98132ed6cf_49.png)

其内部工作流程如下：
1.  通过`SpringFactoriesLoader`加载所有`EnvironmentPostProcessor`实现。
2.  遍历并执行这些处理器。最重要的处理器之一是`ConfigFileApplicationListener`自身，它内部又委托给`Loader`进行加载。
3.  `Loader`会再次通过`SpringFactoriesLoader`加载`PropertySourceLoader`，默认包括`PropertiesPropertySourceLoader`和`YamlPropertySourceLoader`，分别用于处理`.properties`和`.yml/.yaml`文件。
4.  按照预设的路径和顺序（如classpath根目录、当前目录等）查找配置文件，并将找到的配置属性加载到环境属性源中。

**结果**：执行完毕后，环境中会新增一个名为`applicationConfig`的属性源，其中包含了从配置文件中读取的所有属性。

---

## 应用上下文的创建与准备 🏗️

环境准备就绪后，下一步是创建和准备应用上下文。

### 创建应用上下文实例
Spring Boot根据应用程序类型，通过反射创建对应的应用上下文实例。对于标准的Servlet Web应用，创建的是`AnnotationConfigServletWebServerApplicationContext`。

![](img/731b67669fe2a61e376fee98132ed6cf_51.png)

![](img/731b67669fe2a61e376fee98132ed6cf_53.png)

![](img/731b67669fe2a61e376fee98132ed6cf_55.png)

```java
context = createApplicationContext();
```

![](img/731b67669fe2a61e376fee98132ed6cf_57.png)

![](img/731b67669fe2a61e376fee98132ed6cf_59.png)

**关键点**：在创建此上下文对象时，其内部会初始化两个重要组件：
*   `AnnotatedBeanDefinitionReader`：用于读取基于注解的Bean定义。
*   `ClassPathBeanDefinitionScanner`：用于扫描类路径下带有特定注解（如`@Component`, `@Service`）的类并注册为Bean定义。
同时，还会注册一些默认的**条件评估器（ConditionEvaluator）**，为后续的自动装配条件判断做准备。

![](img/731b67669fe2a61e376fee98132ed6cf_61.png)

![](img/731b67669fe2a61e376fee98132ed6cf_63.png)

### 准备应用上下文
创建上下文实例后，需要对其进行初步配置，即`prepareContext`方法。

以下是准备上下文的主要步骤：

![](img/731b67669fe2a61e376fee98132ed6cf_65.png)

![](img/731b67669fe2a61e376fee98132ed6cf_67.png)

![](img/731b67669fe2a61e376fee98132ed6cf_69.png)

1.  **设置环境**：将之前准备好的`ConfigurableEnvironment`对象设置到应用上下文中。
    ```java
    context.setEnvironment(environment);
    ```

![](img/731b67669fe2a61e376fee98132ed6cf_71.png)

![](img/731b67669fe2a61e376fee98132ed6cf_73.png)

2.  **后置处理应用上下文**：执行`postProcessApplicationContext`方法。主要工作是设置Bean名称生成器、资源加载器以及将之前创建的`ApplicationConversionService`注册到上下文中。

3.  **应用初始化器**：执行所有`ApplicationContextInitializer`的`initialize`方法。这些初始化器在Spring Boot启动早期从`spring.factories`中加载，用于在上下文刷新前对其进行定制。
    ```java
    applyInitializers(context);
    ```
    *   例如，`SharedMetadataReaderFactoryContextInitializer`会向Bean工厂注册一个`CachingMetadataReaderFactoryPostProcessor`，用于缓存元数据，提升性能。
    *   `ContextIdApplicationContextInitializer`会设置应用上下文的ID。
    *   其他初始化器会注册一些特定的`BeanFactoryPostProcessor`或`ApplicationListener`。

4.  **发布上下文准备事件**：发布`ApplicationContextInitializedEvent`事件，通知相关监听器上下文已初始化。此阶段监听器通常进行一些简单的检查或设置。

![](img/731b67669fe2a61e376fee98132ed6cf_75.png)

5.  **打印启动信息**：如果启用了启动信息日志，则会打印如“Starting Spring Boot application...”以及激活的Profile等信息。

---

## 总结
本节课我们一起学习了Spring Boot启动过程中**环境准备**和**应用上下文创建**这两个核心阶段。

*   **环境准备**：Spring Boot创建并配置了`ConfigurableEnvironment`，加载了系统属性、环境变量以及最重要的外部配置文件（`application.properties/yml`），为整个应用程序提供了运行所需的配置基础。
*   **应用上下文创建**：根据应用类型实例化了具体的`ApplicationContext`，并对其进行了初步设置，包括注入环境、执行初始化器、发布准备事件等，为接下来最关键的**上下文刷新（Refresh）** 阶段做好了准备。

![](img/731b67669fe2a61e376fee98132ed6cf_77.png)

下一节，我们将进入启动流程最核心、最复杂的环节——**应用上下文的刷新（Refresh）过程**，其中将完成Bean工厂的创建、Bean定义的加载、Bean的实例化与依赖注入等核心IoC功能。