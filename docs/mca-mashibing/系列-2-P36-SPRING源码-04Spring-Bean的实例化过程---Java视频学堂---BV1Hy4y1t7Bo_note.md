# Spring源码解析：04：Spring Bean的实例化过程 🧱

在本节课中，我们将要学习Spring框架中Bean实例化的核心流程。我们将通过一个清晰的流程图，并结合源码调试，来理解Spring如何从读取配置文件开始，一步步创建并管理Bean对象。整个过程涉及多个关键接口和步骤，我们将逐一拆解，确保初学者也能跟上思路。

## 概述 📋

Spring容器的核心功能是管理Bean的生命周期。Bean的实例化过程并非一蹴而就，它遵循一个精心设计的流程。理解这个流程，是深入理解Spring IOC（控制反转）和DI（依赖注入）的基础。我们将从最顶层的接口开始，逐步深入到具体的创建细节。

![](img/1f27513f361099c8402487780e6f1181_1.png)

![](img/1f27513f361099c8402487780e6f1181_3.png)

## 核心接口与概念 🔑

![](img/1f27513f361099c8402487780e6f1181_5.png)

在深入流程之前，我们需要先理解几个贯穿始终的核心接口，它们是构成Spring Bean工厂体系的基石。

![](img/1f27513f361099c8402487780e6f1181_7.png)

![](img/1f27513f361099c8402487780e6f1181_9.png)

### BeanFactory：工厂的蓝图

`BeanFactory` 是Spring容器最顶层的接口，定义了访问Bean的基本方法，例如 `getBean`。你可以将它视为一个工厂的蓝图或规范。

![](img/1f27513f361099c8402487780e6f1181_11.png)

```java
public interface BeanFactory {
    Object getBean(String name) throws BeansException;
    // ... 其他方法
}
```

![](img/1f27513f361099c8402487780e6f1181_13.png)

![](img/1f27513f361099c8402487780e6f1181_15.png)

### ListableBeanFactory & HierarchicalBeanFactory：增强的工厂

![](img/1f27513f361099c8402487780e6f1181_17.png)

![](img/1f27513f361099c8402487780e6f1181_19.png)

上一节我们介绍了基础的`BeanFactory`，本节中我们来看看它的两个重要子接口，它们为工厂增添了新能力。

![](img/1f27513f361099c8402487780e6f1181_21.png)

*   **ListableBeanFactory**： 提供了批量枚举Bean的能力，例如获取所有Bean的定义名称。
*   **HierarchicalBeanFactory**： 提供了父子容器的支持。子容器可以访问父容器的Bean，但父容器不能访问子容器的Bean。这在复杂的应用（如Spring MVC）中非常有用。

![](img/1f27513f361099c8402487780e6f1181_23.png)

### AutowireCapableBeanFactory：自动装配的工厂

![](img/1f27513f361099c8402487780e6f1181_25.png)

`AutowireCapableBeanFactory` 接口扩展了`BeanFactory`，增加了自动装配（Autowiring）、依赖注入（Dependency Injection）以及Bean生命周期回调（如初始化、销毁）的支持。它是实现Spring“魔法”的关键。

### ConfigurableBeanFactory：可配置的工厂

![](img/1f27513f361099c8402487780e6f1181_27.png)

`ConfigurableBeanFactory` 提供了大量配置工厂行为的方法，例如设置类加载器、属性编辑器、后置处理器等。它是一个可配置的、功能完整的Bean工厂接口。

![](img/1f27513f361099c8402487780e6f1181_29.png)

### ConfigurableListableBeanFactory：集大成者

`ConfigurableListableBeanFactory` 是上面所有接口的集大成者。它同时继承了 `ListableBeanFactory`、`AutowireCapableBeanFactory` 和 `ConfigurableBeanFactory`。在Spring内部，实际用于实例化Bean的工厂对象（如 `DefaultListableBeanFactory`）通常就是这个接口的实现类。

### FactoryBean：特殊的工厂Bean

![](img/1f27513f361099c8402487780e6f1181_31.png)

这是一个独特且重要的接口。它与`BeanFactory`不同，`BeanFactory`是管理Bean的容器，而`FactoryBean`本身就是一个Bean，但这个Bean是一个能生产其他对象的工厂。

![](img/1f27513f361099c8402487780e6f1181_33.png)

![](img/1f27513f361099c8402487780e6f1181_35.png)

![](img/1f27513f361099c8402487780e6f1181_37.png)

**它的核心在于：** 当你向Spring容器请求一个 `FactoryBean` 类型的Bean时，容器返回的不是 `FactoryBean` 本身，而是调用其 `getObject()` 方法所返回的对象。

**举个例子来理解两者的区别：**
想象女娲造人。
*   **`BeanFactory`** 就像是一个标准化的“造人工厂”，有一个固定模板，生产出来的人（对象）都一模一样。
*   **`FactoryBean`** 则允许女娲在造人时进行个性化定制。她不需要为每个特殊需求（高、矮、胖、瘦）都创建一个新模板，而是在 `getObject()` 方法里编写自定义逻辑，想造什么样的人就返回什么样的人。

**核心方法：**
```java
public interface FactoryBean<T> {
    T getObject() throws Exception; // 返回工厂生产的对象
    Class<?> getObjectType(); // 返回生产对象的类型
    boolean isSingleton(); // 生产对象是否是单例
}
```
**应用场景：** 在集成第三方框架时非常常见，例如MyBatis-Spring中的 `SqlSessionFactoryBean` 就是一个 `FactoryBean`，它负责创建复杂的 `SqlSessionFactory` 对象。

![](img/1f27513f361099c8402487780e6f1181_39.png)

### Environment：环境抽象

`Environment` 接口代表应用运行的环境。它抽象了两种关键的概念：
1.  **Profiles（配置文件）**： 如 `dev`, `test`, `prod`，用于在不同环境下加载不同的Bean配置。
2.  **Properties（属性）**： 用于获取各种属性源（property sources）中的属性值，包括系统属性（`System.getProperty()`）、操作系统环境变量（`System.getenv()`）以及应用配置文件（`.properties`, `.yml`）。

![](img/1f27513f361099c8402487780e6f1181_41.png)

Spring提供了一个标准实现 `StandardEnvironment`，默认就包含了系统属性和环境变量。它是Spring进行属性占位符（如 `${db.url}`）替换的基础。

## Bean实例化流程图解 🗺️

理解了核心接口后，我们来看一张概括Bean实例化主流程的示意图。这张图将抽象的接口转化为具体的执行步骤：

```
[启动容器]
    |
    v
[读取配置文件] (XML, Java Config, 注解扫描)
    |
    v
[解析配置 -> BeanDefinition] (将配置转化为Bean的定义信息)
    |
    v
[调用 BeanFactoryPostProcessor] (对BeanDefinition进行修改，如PropertySourcesPlaceholderConfigurer处理${...})
    |
    v
[实例化Bean] (调用构造函数)
    |
    v
[填充属性] (依赖注入)
    |
    v
[调用 BeanPostProcessor.postProcessBeforeInitialization]
    |
    v
[初始化Bean] (调用InitializingBean.afterPropertiesSet, init-method)
    |
    v
[调用 BeanPostProcessor.postProcessAfterInitialization] (AOP代理在此发生！)
    |
    v
[Bean就绪，放入单例池]
```

**记住这张图！** 接下来我们对照源码，看看Spring是如何一步步实现这个流程的。

![](img/1f27513f361099c8402487780e6f1181_43.png)

## 源码流程调试 🔍

![](img/1f27513f361099c8402487780e6f1181_45.png)

让我们通过调试一个简单的基于XML配置的Spring程序，来验证上面的流程图。我们关注主干，略过次要细节。

![](img/1f27513f361099c8402487780e6f1181_47.png)

**入口：** `ClassPathXmlApplicationContext`

![](img/1f27513f361099c8402487780e6f1181_49.png)

![](img/1f27513f361099c8402487780e6f1181_51.png)

### 第一步：构造方法与环境准备

![](img/1f27513f361099c8402487780e6f1181_53.png)

当我们创建 `ClassPathXmlApplicationContext` 并传入配置文件路径时，构造方法开始工作。
1.  **父类构造**： 调用父类构造方法，初始化一些基础资源，如 `Environment` 环境对象。此时会创建 `StandardEnvironment` 并加载系统属性和环境变量。
2.  **设置配置路径**： `setConfigLocation()` 方法解析我们传入的配置文件路径（如 `jdbc.xml`）。
3.  **解析占位符**： 调用 `resolvePath()` -> `getEnvironment()` 获取环境对象，用于后续可能存在的属性占位符（`${...}`）解析。

![](img/1f27513f361099c8402487780e6f1181_55.png)

![](img/1f27513f361099c8402487780e6f1181_57.png)

**此时，`Environment` 已准备就绪。**

![](img/1f27513f361099c8402487780e6f1181_59.png)

![](img/1f27513f361099c8402487780e6f1181_61.png)

![](img/1f27513f361099c8402487780e6f1181_63.png)

### 第二步：核心刷新流程 - `refresh()`

![](img/1f27513f361099c8402487780e6f1181_65.png)

![](img/1f27513f361099c8402487780e6f1181_67.png)

这是Spring容器启动最核心的方法。我们对照流程图看关键步骤：

```java
public void refresh() throws BeansException, IllegalStateException {
    synchronized (this.startupShutdownMonitor) {
        // 1. 准备刷新（设置启动时间、状态标志、初始化环境属性源等）
        prepareRefresh();

        // 2. 获取BeanFactory（重要！）
        // 对于XML配置，这里会创建 `DefaultListableBeanFactory`，并加载、解析XML，将<bean>标签转化为BeanDefinition对象，注册到工厂中。
        ConfigurableListableBeanFactory beanFactory = obtainFreshBeanFactory();

        // 3. 准备BeanFactory（配置工厂的标准上下文特性，如类加载器、后置处理器等）
        prepareBeanFactory(beanFactory);

        try {
            // 4. 允许子类对BeanFactory进行后置处理（空方法，用于扩展）
            postProcessBeanFactory(beanFactory);

            // 5. 调用 BeanFactoryPostProcessor（对应流程图关键步骤！）
            // 例如，`PropertySourcesPlaceholderConfigurer` 会在这里扫描所有BeanDefinition，解析其中的 ${...} 占位符。
            invokeBeanFactoryPostProcessors(beanFactory);

            // 6. 注册 BeanPostProcessor（注意：是注册，还未调用）
            // 将这些后置处理器收集起来，以便后续Bean实例化过程中调用。
            registerBeanPostProcessors(beanFactory);

            // 7. 初始化消息源（国际化支持）
            initMessageSource();

            // 8. 初始化事件广播器
            initApplicationEventMulticaster();

            // 9. 子类扩展点（空方法）
            onRefresh();

            // 10. 注册监听器
            registerListeners();

            // 11. 完成BeanFactory的初始化 - 实例化所有非懒加载的单例Bean（对应流程图关键步骤！）
            finishBeanFactoryInitialization(beanFactory);

            // 12. 完成刷新（发布上下文刷新完成事件等）
            finishRefresh();
        } catch (BeansException ex) {
            // ... 异常处理与销毁
        }
    }
}
```

![](img/1f27513f361099c8402487780e6f1181_69.png)

![](img/1f27513f361099c8402487780e6f1181_71.png)

**流程对照：**
*   `obtainFreshBeanFactory()` 完成了 **【读取配置文件】** 和 **【解析配置 -> BeanDefinition】**。
*   `invokeBeanFactoryPostProcessors()` 完成了 **【调用 BeanFactoryPostProcessor】**。
*   `finishBeanFactoryInitialization()` 是触发Bean实例化的入口。在这个方法内部，会遍历所有非懒加载的单例Bean定义，调用 `getBean()` -> `doGetBean()` -> `createBean()` -> `doCreateBean()`，从而走完 **【实例化Bean】** -> **【填充属性】** -> **【初始化Bean】** 的完整子流程。
*   而 **【调用 BeanPostProcessor】** 的步骤，则发生在 `doCreateBean()` 的子流程中。

### 第三步：深入Bean创建 - `doCreateBean()`

在 `finishBeanFactoryInitialization()` 的驱动下，最终会调用到创建Bean的核心方法 `AbstractAutowireCapableBeanFactory.doCreateBean()`。

以下是其简化逻辑：
1.  **实例化**： `createBeanInstance()` -> 使用构造函数反射创建Bean的原始对象（对应 **【实例化Bean】**）。
2.  **属性填充**： `populateBean()` -> 进行依赖注入，为对象的属性赋值（对应 **【填充属性】**）。
3.  **初始化**：
    *   调用 `applyBeanPostProcessorsBeforeInitialization()` -> 执行所有 `BeanPostProcessor.postProcessBeforeInitialization()` 方法。
    *   调用 `invokeInitMethods()` -> 执行 `InitializingBean.afterPropertiesSet()` 和自定义的 `init-method`（对应 **【初始化Bean】**）。
    *   调用 `applyBeanPostProcessorsAfterInitialization()` -> 执行所有 `BeanPostProcessor.postProcessAfterInitialization()` 方法。**Spring AOP创建代理对象就在这一步完成！** 如果Bean需要被代理，这里返回的将是一个包装过的代理对象，而非原始对象。
4.  将最终完全初始化好的Bean对象放入单例缓存池。

![](img/1f27513f361099c8402487780e6f1181_73.png)

## 总结 🎯

本节课我们一起学习了Spring Bean实例化的完整过程。

1.  **我们从宏观接口入手**，理解了 `BeanFactory`、`FactoryBean`、`Environment` 等核心概念及其职责。
2.  **我们梳理了核心流程图**，将Bean从配置到诞生的生命周期划分为清晰的阶段：配置解析、工厂后处理、实例化、属性填充、初始化后处理。
3.  **我们通过源码调试**，验证了流程图中的关键步骤如何在 `refresh()` 方法和 `doCreateBean()` 方法中具体实现。特别是找到了：
    *   `BeanFactoryPostProcessor` 在 `invokeBeanFactoryPostProcessors()` 中调用。
    *   Bean实例化的入口在 `finishBeanFactoryInitialization()`。
    *   `BeanPostProcessor` 和 **AOP代理创建** 发生在 `doCreateBean()` 的初始化阶段。

![](img/1f27513f361099c8402487780e6f1181_75.png)

掌握这个流程，就像拥有了一张Spring容器的“地图”。无论源码多么复杂，你都能知道自己身处何处，当前在进行哪个阶段的操作。这不仅能帮助你更高效地阅读源码，也能让你在遇到问题时，更快地定位到相关的生命周期阶段。在接下来的课程中，我们将深入流程中的具体细节，例如循环依赖的解决、AOP的具体织入时机等。