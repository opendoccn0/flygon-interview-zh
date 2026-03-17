# 062：BeanFactoryPostProcessor接口详解 🧩

在本节课中，我们将要学习Spring框架中一个非常重要的扩展接口——`BeanFactoryPostProcessor`。我们将探讨它的作用、工作原理，并通过源码调试来验证其执行时机，帮助你理解Spring容器如何提供强大的扩展能力。

![](img/a3f03bb0e692e101a84a57a2488b2933_1.png)

![](img/a3f03bb0e692e101a84a57a2488b2933_3.png)

![](img/a3f03bb0e692e101a84a57a2488b2933_5.png)

## 概述

上一节我们介绍了`BeanDefinition`的加载过程。本节中我们来看看，当`BeanDefinition`加载完成后，Spring如何允许我们在对象实例化之前，对这些定义信息进行修改和增强。这正是`BeanFactoryPostProcessor`接口的核心职责。

![](img/a3f03bb0e692e101a84a57a2488b2933_7.png)

## 扩展性的重要性

很多同学在编写业务代码时，可能只关注功能的实现，而不会过多考虑扩展性。但在阅读Spring源码时，你会发现框架在很多地方都预留了“口子”，允许我们进行自定义扩展和优化。这种设计思想是我们在学习源码时最应该汲取的知识。

![](img/a3f03bb0e692e101a84a57a2488b2933_9.png)

![](img/a3f03bb0e692e101a84a57a2488b2933_11.png)

## 理解BeanFactory

![](img/a3f03bb0e692e101a84a57a2488b2933_13.png)

在学习Spring时，我们常听到`BeanFactory`。它通常被翻译为“Bean工厂”或“对象工厂”。更准确地说，`BeanFactory`是访问Spring容器的根接口。

```java
public interface BeanFactory {
    // ... 一系列获取Bean的方法
}
```

查看源码注释：`The root interface for accessing a Spring bean container.` 这说明`BeanFactory`是访问Spring容器的主要入口。

![](img/a3f03bb0e692e101a84a57a2488b2933_15.png)

### BeanFactory与ApplicationContext的关系

面试中常被问到`ApplicationContext`和`BeanFactory`的关系。实际上，`ApplicationContext`接口继承了`BeanFactory`接口，并提供了更多企业级功能（如事件发布、国际化支持等）。你可以将`ApplicationContext`视为一个功能更丰富的`BeanFactory`。

![](img/a3f03bb0e692e101a84a57a2488b2933_17.png)

![](img/a3f03bb0e692e101a84a57a2488b2933_19.png)

### 作为容器的BeanFactory

我们可以将`BeanFactory`的某个具体实现类直接视为Spring容器本身。例如，`DefaultListableBeanFactory`就是Spring默认使用的、存储所有Bean定义和实例的核心容器类。

那么，能否通过`BeanFactory`获取`BeanDefinition`呢？`BeanFactory`顶层接口没有直接提供`getBeanDefinition`方法。但我们可以查看其子类。

![](img/a3f03bb0e692e101a84a57a2488b2933_21.png)

以下是查找过程：
1.  `BeanFactory`接口本身没有`getBeanDefinition`方法。
2.  查看其子接口`ConfigurableBeanFactory`，提供了更多配置方法。
3.  继续查看其实现类`DefaultListableBeanFactory`，在这里我们找到了`getBeanDefinition`方法。

Spring源码的复杂性部分源于其多层级的接口和类继承体系。理解这一点，有助于我们更高效地阅读源码。

## BeanDefinition的属性替换时机

现在，我们回到一个具体问题。假设在XML配置文件中，我们这样定义了一个DataSource，其中使用了属性占位符：

```xml
<bean id="dataSource" class="com.zaxxer.hikari.HikariDataSource">
    <property name="username" value="${jdbc.username}"/>
    <property name="password" value="${jdbc.password}"/>
</bean>
```

在`BeanDefinition`加载阶段，这些占位符`${...}`会被原封不动地加载到`BeanDefinition`的`propertyValues`中，**并不会**被替换为具体的属性值。

问题来了：如果不在对象实例化前将这些占位符替换为真实值，后续的属性注入（`populateBean`）将无法进行。那么，这个替换工作发生在哪个环节？

![](img/a3f03bb0e692e101a84a57a2488b2933_23.png)

![](img/a3f03bb0e692e101a84a57a2488b2933_25.png)

**答案**：在Bean对象实例化之前，会有一个专门的扩展点来处理这件事。这个扩展点不是`BeanPostProcessor`（它主要处理Bean实例），而是`BeanFactoryPostProcessor`。

## 认识BeanFactoryPostProcessor

![](img/a3f03bb0e692e101a84a57a2488b2933_27.png)

![](img/a3f03bb0e692e101a84a57a2488b2933_29.png)

`BeanFactoryPostProcessor`和`BeanPostProcessor`是Spring中两个非常重要的扩展接口，常被称为“增强器”。

它们的核心区别在于操作对象不同：
*   `BeanFactoryPostProcessor`：针对**BeanFactory**（即`BeanDefinition`）进行后置处理。
*   `BeanPostProcessor`：针对**Bean实例**进行后置处理。

![](img/a3f03bb0e692e101a84a57a2488b2933_31.png)

如果我们想对`BeanDefinition`进行修改（例如替换属性占位符），就可以通过实现`BeanFactoryPostProcessor`接口来实现。

### 接口定义

![](img/a3f03bb0e692e101a84a57a2488b2933_33.png)

打开`BeanFactoryPostProcessor`接口，你会发现它只有一个核心方法：

![](img/a3f03bb0e692e101a84a57a2488b2933_35.png)

```java
void postProcessBeanFactory(ConfigurableListableBeanFactory beanFactory) throws BeansException;
```

![](img/a3f03bb0e692e101a84a57a2488b2933_37.png)

![](img/a3f03bb0e692e101a84a57a2488b2933_39.png)

该方法接收一个`ConfigurableListableBeanFactory`参数，通过它我们可以获取并修改容器中所有的`BeanDefinition`。

![](img/a3f03bb0e692e101a84a57a2488b2933_41.png)

### 属性占位符替换的实现

![](img/a3f03bb0e692e101a84a57a2488b2933_43.png)

Spring提供了一个该接口的实现类来专门处理属性占位符：`PropertyPlaceholderConfigurer`（或其现代版`PropertySourcesPlaceholderConfigurer`）。

![](img/a3f03bb0e692e101a84a57a2488b2933_45.png)

查看其类注释：`Abstract base class for property resource configurers that resolve placeholders in bean definition property values.` 这正是一个用于解析BeanDefinition属性值中占位符的抽象基类。

![](img/a3f03bb0e692e101a84a57a2488b2933_47.png)

**流程梳理**：
1.  配置文件被加载，生成原始的`BeanDefinition`（包含占位符）。
2.  Spring容器初始化过程中，会调用所有`BeanFactoryPostProcessor`的`postProcessBeanFactory`方法。
3.  `PropertyPlaceholderConfigurer`在这个阶段介入，读取外部属性文件，将`BeanDefinition`中的占位符替换为实际值。
4.  生成最终的、属性值已被替换的`BeanDefinition`，用于后续的Bean实例化。

![](img/a3f03bb0e692e101a84a57a2488b2933_49.png)

## 源码调试验证

![](img/a3f03bb0e692e101a84a57a2488b2933_51.png)

![](img/a3f03bb0e692e101a84a57a2488b2933_53.png)

![](img/a3f03bb0e692e101a84a57a2488b2933_55.png)

理论需要实践验证。让我们通过调试Spring源码，亲眼看看属性替换的发生时机。

![](img/a3f03bb0e692e101a84a57a2488b2933_57.png)

![](img/a3f03bb0e692e101a84a57a2488b2933_59.png)

1.  **准备阶段**：启动Spring容器（使用XML配置的`ClassPathXmlApplicationContext`），在`refresh()`方法处打上断点。
2.  **创建容器**：进入`refresh()`，在`obtainFreshBeanFactory()`方法中，Spring会创建`DefaultListableBeanFactory`实例作为容器。
3.  **加载定义**：随后在`loadBeanDefinitions()`方法中，配置文件被解析，`BeanDefinition`被加载到容器的`beanDefinitionMap`中。此时查看`dataSource`的`username`属性，值仍然是`${jdbc.username}`。
4.  **关键步骤**：继续执行，来到`invokeBeanFactoryPostProcessors(beanFactory)`方法。顾名思义，这个方法将**调用所有`BeanFactoryPostProcessor`**。
5.  **验证结果**：单步执行完这个方法后，再次查看`dataSource`的`username`属性。你会发现，占位符已经被替换为配置文件中配置的实际值（如`root`）。

![](img/a3f03bb0e692e101a84a57a2488b2933_61.png)

这个调试过程清晰地证明了：**属性占位符的替换工作，正是在`invokeBeanFactoryPostProcessors`方法执行期间，由特定的`BeanFactoryPostProcessor`完成的。**

## 自定义BeanFactoryPostProcessor

![](img/a3f03bb0e692e101a84a57a2488b2933_63.png)

![](img/a3f03bb0e692e101a84a57a2488b2933_65.png)

理解了原理后，我们可以自定义`BeanFactoryPostProcessor`来实现特定需求。

![](img/a3f03bb0e692e101a84a57a2488b2933_67.png)

以下是实现步骤：
1.  创建一个类，实现`BeanFactoryPostProcessor`接口。
2.  重写`postProcessBeanFactory`方法。
3.  在方法体内，通过`beanFactory`参数获取特定的`BeanDefinition`并进行修改。
4.  将该类声明为Spring管理的Bean（使用`@Component`注解或在XML中配置`<bean>`）。

![](img/a3f03bb0e692e101a84a57a2488b2933_69.png)

```java
@Component // 或通过XML配置
public class MyBeanFactoryPostProcessor implements BeanFactoryPostProcessor {
    @Override
    public void postProcessBeanFactory(ConfigurableListableBeanFactory beanFactory) throws BeansException {
        System.out.println("执行自定义BeanFactoryPostProcessor...");
        // 获取某个Bean的定义并修改
        BeanDefinition bd = beanFactory.getBeanDefinition("person");
        // 可以修改bd的属性，如：bd.getPropertyValues().add("name", "自定义值");
    }
}
```

### 执行顺序与优先级

容器中可以定义多个`BeanFactoryPostProcessor`。它们的执行顺序可以通过实现`PriorityOrdered`或`Ordered`接口来控制。Spring会先执行实现了`PriorityOrdered`的处理器，然后是`Ordered`，最后是没有实现任何顺序接口的处理器。

## 总结

![](img/a3f03bb0e692e101a84a57a2488b2933_71.png)

本节课中我们一起学习了：
1.  **`BeanFactoryPostProcessor`的作用**：它是Spring容器的一个关键扩展点，允许我们在所有Bean实例化**之前**，对`BeanDefinition`进行修改。
2.  **与`BeanPostProcessor`的区别**：前者处理Bean的定义信息，后者处理Bean的实例对象。
3.  **经典应用场景**：属性占位符（`${...}`）的解析和替换，就是由`PropertyPlaceholderConfigurer`这个`BeanFactoryPostProcessor`实现的。
4.  **自定义扩展**：我们可以通过实现该接口，在Spring容器生命周期的特定阶段插入自定义逻辑，从而极大地增强了框架的灵活性。

![](img/a3f03bb0e692e101a84a57a2488b2933_73.png)

理解`BeanFactoryPostProcessor`，是深入掌握Spring IoC容器扩展机制的重要一步。