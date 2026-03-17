# Spring源码解析：P38：Spring的BeanFactory和FactoryBean的区别？

![](img/33136471b8d7eb3c24db801bafd8a3c9_1.png)

在本节课中，我们将要学习Spring框架中Bean生命周期的核心流程，并深入源码，了解`BeanFactory`的初始化过程。我们将通过分析源码中的关键步骤，来理解Spring是如何加载、解析配置文件并最终创建Bean工厂的。

![](img/33136471b8d7eb3c24db801bafd8a3c9_3.png)

## 概述

Spring框架的核心是IoC容器，而`BeanFactory`是IoC容器的基础接口。理解其初始化过程，特别是`refresh()`方法，是掌握Spring启动机制的关键。本节我们将跟随源码，一步步拆解`BeanFactory`的创建与准备流程。

![](img/33136471b8d7eb3c24db801bafd8a3c9_5.png)

![](img/33136471b8d7eb3c24db801bafd8a3c9_7.png)

## Bean生命周期与源码注释

![](img/33136471b8d7eb3c24db801bafd8a3c9_9.png)

上一节我们介绍了面试中常被问到的Bean生命周期问题。本节中我们来看看，如何不依赖死记硬背，而是直接从Spring源码的官方注释中找到最权威、最清晰的答案。

![](img/33136471b8d7eb3c24db801bafd8a3c9_11.png)

![](img/33136471b8d7eb3c24db801bafd8a3c9_13.png)

在Spring源码的`AbstractAutowireCapableBeanFactory`类的`initializeBean`方法附近，官方注释详细描述了Bean的完整初始化顺序。以下是该注释中描述的核心步骤：

1.  **设置一系列`Aware`接口**：如`BeanNameAware`、`BeanClassLoaderAware`等。这些接口的目的是在Bean初始化早期，将容器中的一些属性（如Bean的名字、类加载器）注入到Bean中，方便后续使用。
2.  **执行`BeanPostProcessor`的`postProcessBeforeInitialization`方法**：在Bean初始化之前执行的后置处理器方法。
3.  **执行初始化方法**：
    *   执行`InitializingBean`接口的`afterPropertiesSet`方法。
    *   执行自定义的`init-method`方法（在XML配置中通过`init-method`属性指定）。
4.  **执行`BeanPostProcessor`的`postProcessAfterInitialization`方法**：在Bean初始化之后执行的后置处理器方法。
5.  **销毁阶段**：当`BeanFactory`关闭时，会按顺序执行：
    *   `postProcessBeforeDestruction`方法（如果实现了`DestructionAwareBeanPostProcessor`）。
    *   `DisposableBean`接口的`destroy`方法。
    *   自定义的`destroy-method`方法。

这个过程就是Bean完整的生命周期。通过阅读源码注释，我们可以获得最精准的理解，无需死记硬背。

## BeanFactory的初始化流程

理解了生命周期的理论后，我们进入实战，看看`BeanFactory`自身是如何被创建和初始化的。这个过程始于`AbstractApplicationContext`的`refresh()`方法。

### 1. 准备与销毁旧工厂

在`refresh()`方法中，第一步是调用`prepareRefresh()`。其中关键操作是`refreshBeanFactory()`。这个方法的作用是“刷新”工厂：如果已经存在一个`BeanFactory`，则先将其销毁，然后再创建一个新的。由于我们通常是首次启动，所以这一步通常不会执行销毁逻辑。

### 2. 创建DefaultListableBeanFactory

接下来，调用`createBeanFactory()`方法。这里创建的是Spring默认使用的Bean工厂实现类：**`DefaultListableBeanFactory`**。这个类是我们需要重点记住的。

![](img/33136471b8d7eb3c24db801bafd8a3c9_15.png)

创建过程并不复杂，主要步骤包括：
*   调用父类构造器，最终抵达`AbstractAutowireCapableBeanFactory`。
*   设置需要忽略的依赖接口（`ignoredDependencyInterfaces`），例如`BeanNameAware`、`BeanFactoryAware`等。这些接口的属性将由容器自动注入，不应通过常规的依赖查找来处理。
*   设置父级`BeanFactory`（本例中为`null`）。

![](img/33136471b8d7eb3c24db801bafd8a3c9_17.png)

至此，一个“空”的`DefaultListableBeanFactory`实例就创建好了。

### 3. 定制化工厂与加载Bean定义

拥有工厂实例后，Spring需要对其进行配置并加载我们的应用配置（如XML文件）。这是`refreshBeanFactory()`方法后续的核心。

以下是关键的配置步骤：

![](img/33136471b8d7eb3c24db801bafd8a3c9_19.png)

*   **设置序列化ID**。
*   **定制化BeanFactory**：通过`customizeBeanFactory(beanFactory)`方法，设置是否允许Bean定义覆盖、是否允许循环引用等属性。
*   **加载Bean定义**：这是最核心的一步，调用`loadBeanDefinitions(beanFactory)`。

#### 深入loadBeanDefinitions

`loadBeanDefinitions`方法负责读取和解析配置文件。其内部创建了一个 **`XmlBeanDefinitionReader`** 对象。这个`Reader`是“读取器”角色，专门用于解析XML格式的配置文件。

以下是`XmlBeanDefinitionReader`初始化的关键步骤：

1.  **创建Reader**：实例化`XmlBeanDefinitionReader`，并与当前的`BeanFactory`关联。
2.  **配置Reader**：
    *   设置`Environment`（环境）对象。
    *   设置`ResourceLoader`（资源加载器）。
    *   设置`EntityResolver`（实体解析器），用于处理XML的DTD或XSD验证，确保配置文件格式正确。
3.  **加载Bean定义**：调用`reader.loadBeanDefinitions(configResources)`，开始真正的解析工作。

解析过程（`doLoadBeanDefinitions`）概要：
*   将XML配置文件通过IO流读取进来。
*   使用`DocumentBuilder`解析XML，生成一个W3C `Document`对象。
*   最重要的步骤：调用`registerBeanDefinitions(doc, resource)`方法。这个方法会将`Document`中的每一个`<bean>`标签解析成一个**`BeanDefinition`** 对象，并注册到之前创建的`DefaultListableBeanFactory`中。

至此，`BeanFactory`不仅被创建，其中还填充了所有从配置文件中解析出来的Bean定义信息（`BeanDefinition`）。

### 4. 工厂的后处理

![](img/33136471b8d7eb3c24db801bafd8a3c9_21.png)

![](img/33136471b8d7eb3c24db801bafd8a3c9_23.png)

Bean定义加载完毕后，`refresh()`方法会进入`prepareBeanFactory(beanFactory)`阶段，对工厂进行后期配置。

以下是此阶段添加的一些重要组件：

*   **`BeanPostProcessor`注册**：将`ApplicationContextAwareProcessor`等内置的`BeanPostProcessor`注册到工厂中。这些处理器将在后续每个Bean的生命周期中起作用。
*   **忽略依赖接口**：再次注册一些特殊的`Aware`接口。
*   **注册可解析的依赖**：例如，注册`BeanFactory`、`ResourceLoader`等对象，使其可以被自动装配。
*   **早期注册`BeanPostProcessor`**：添加`ApplicationListenerDetector`，用于检测`ApplicationListener`类型的Bean。

![](img/33136471b8d7eb3c24db801bafd8a3c9_25.png)

这些注册的组件为后续Bean的实例化、依赖注入和生命周期管理做好了准备。

![](img/33136471b8d7eb3c24db801bafd8a3c9_27.png)

### 5. 执行BeanFactoryPostProcessor

![](img/33136471b8d7eb3c24db801bafd8a3c9_29.png)

![](img/33136471b8d7eb3c24db801bafd8a3c9_31.png)

在Bean实例化之前，Spring提供了一个重要的扩展点：**`BeanFactoryPostProcessor`**。它的作用是，在所有`BeanDefinition`加载完成后，但在Bean实例化之前，对`BeanDefinition`的元数据进行修改。

在`invokeBeanFactoryPostProcessors(beanFactory)`方法中，Spring会执行所有`BeanFactoryPostProcessor`的逻辑。这个方法代码较长，但核心逻辑是：

1.  区分并排序两种处理器：`BeanFactoryPostProcessor` 和 `BeanDefinitionRegistryPostProcessor`（后者是前者的子接口，允许直接修改`BeanDefinition`的注册信息）。
2.  按优先级顺序执行它们。例如，我们熟悉的`ConfigurationClassPostProcessor`（用于处理`@Configuration`注解）就是在这里执行的，它会扫描并注册新的`BeanDefinition`。

这是框架留给使用者的一个强大扩展点，可以用来动态修改或添加Bean定义。

## 总结

本节课中我们一起学习了Spring `BeanFactory`初始化的核心路径：

1.  **生命周期回顾**：从源码注释中明确了Bean生命周期的标准流程，包括`Aware`接口、`BeanPostProcessor`、初始化方法、销毁方法等关键阶段。
2.  **工厂创建**：Spring启动时，在`refresh()`方法中创建默认的`DefaultListableBeanFactory`实例。
3.  **配置加载**：通过`XmlBeanDefinitionReader`读取并解析XML配置文件，将每个`<bean>`标签转换为`BeanDefinition`对象，并注册到工厂中。
4.  **工厂配置**：对工厂进行后期设置，注册必要的`BeanPostProcessor`和可解析的依赖。
5.  **工厂扩展**：执行`BeanFactoryPostProcessor`，为修改Bean定义元数据提供了机会。

![](img/33136471b8d7eb3c24db801bafd8a3c9_33.png)

这个过程是Spring IoC容器启动的基石。理解它，对于掌握Spring原理、排查启动期问题以及进行高级定制都至关重要。虽然源码细节繁多，但抓住`创建工厂` -> `加载定义` -> `配置工厂` -> `扩展处理`这条主线，就能清晰地把握整体脉络。