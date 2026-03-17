# 071：Spring加载Bean的过程及框架的扩展 🚀

在本节课中，我们将要学习Spring框架如何加载Bean定义信息，以及其内部为扩展性所做的设计。理解这些底层机制，能帮助我们更好地使用和扩展Spring。

## 概述：Spring是一个容器 🏺

Spring首先是一个容器，如同水杯、水壶一样，用于装载对象。对于应用程序而言，它用来存放我们定义好的Bean对象，并且可以存放多个。那么，Spring是如何将这些Bean对象创建并管理起来的呢？

## Bean定义信息的来源 📝

Spring需要知道要创建哪些对象以及如何创建。它通过读取我们预先定义好的信息来感知。最初，我们使用XML配置文件来定义Bean。后来，为了简化操作，更多地使用了注解（如`@Component`, `@Service`）或配置类的方式。

无论是XML还是注解，它们定义的都是一种**Bean的定义信息**（Bean Definition）。例如，在XML中，一个Bean的定义可能包含`id`、`class`、`property`等属性。这些信息告诉Spring需要创建哪个类的对象，以及如何设置其属性。

```xml
<bean id="dataSource" class="com.mashibing.DataSource">
    <property name="username" value="${jdbc.username}"/>
</bean>
```

![](img/bc0165c6346fd03e6f9db9478b00ec65_1.png)

这些定义信息最终都会被Spring解析并封装成一个核心对象：**`BeanDefinition`**。这个对象承载了创建一个Bean所需的所有元数据。

## 加载Bean定义信息的过程 🔄

上一节我们介绍了Bean定义信息的概念，本节中我们来看看Spring是如何将这些信息加载到容器中的。

![](img/bc0165c6346fd03e6f9db9478b00ec65_3.png)

这个过程与我们自己处理一个配置文件时的思路是一致的：

1.  **读取文件**：首先，Spring通过IO流将配置文件（如`applicationContext.xml`）读取到内存中。
2.  **解析为结构化文档**：由于XML是具有特定格式的文件，Spring会使用解析器（如DOM或SAX）将其转换为一个`Document`对象。这个对象包含了清晰的父子节点结构。
3.  **提取并封装信息**：Spring遍历`Document`中的节点，将每个`<bean>`标签及其属性提取出来，并填充到`BeanDefinition`对象中。
4.  **注册到容器**：最后，这些`BeanDefinition`对象被注册到Spring的IoC容器里，等待后续被实例化成真正的Bean对象。

对于注解方式，流程本质相同：Spring扫描类路径，识别带有特定注解的类，然后为每个类生成对应的`BeanDefinition`对象。

**源码印证**：在Spring源码的`AbstractApplicationContext.refresh()`方法中，有一个关键步骤`loadBeanDefinitions`。在此方法内部，可以清晰地看到将`Resource`（资源）转换为`InputStream`，再解析为`Document`，最后循环解析每个元素并注册`BeanDefinition`的流程。

## 框架的可扩展性设计 ⚙️

![](img/bc0165c6346fd03e6f9db9478b00ec65_5.png)

![](img/bc0165c6346fd03e6f9db9478b00ec65_7.png)

![](img/bc0165c6346fd03e6f9db9478b00ec65_9.png)

理解了Bean的加载流程后，我们自然会思考：Spring为什么能支持XML、注解等多种配置方式？这得益于其优秀的**可扩展性**设计。

核心在于**定义规范，提供扩展点**。Spring定义了一系列接口，不同的配置方式只需实现对应的接口即可。

![](img/bc0165c6346fd03e6f9db9478b00ec65_11.png)

例如，用于加载Bean定义的核心接口是`BeanDefinitionReader`。针对不同的配置源，有其具体的实现类：
*   `XmlBeanDefinitionReader` 用于解析XML文件。
*   `AnnotatedBeanDefinitionReader` 用于解析注解。
*   理论上，如果你想用JSON或Properties文件配置Bean，只需要实现自己的`BeanDefinitionReader`即可。

以下是Spring中常见的扩展方式：

*   **实现特定接口**：如`BeanFactoryPostProcessor`、`BeanPostProcessor`，可以在Bean工厂初始化前后、Bean实例化前后进行自定义处理。
*   **继承抽象类并重写方法**：Spring提供了许多包含空实现（如`doNothing by default`）的模板方法，供子类扩展。例如`AbstractApplicationContext`中的`onRefresh()`方法。

**扩展点实例**：在Spring Boot中，内嵌Tomcat服务器的创建就是在`onRefresh()`这个扩展点中完成的。Spring Boot通过重写此方法，加入了创建Web服务器的逻辑。

## 接口与抽象类的设计思想 💡

![](img/bc0165c6346fd03e6f9db9478b00ec65_13.png)

在探讨扩展性时，我们提到了接口。这里深入思考一下接口与抽象类的核心区别，这体现了Spring框架的设计哲学。

语法上的区别（如单继承多实现、能否有实现方法等）是基础。但从设计思想上看，两者有本质不同：

*   **接口（Interface）** 体现了一种 **“自上而下”** 的思维。它先定义好一套**规范与契约**，要求所有实现者必须遵守。这是一种约束性的设计。
*   **抽象类（Abstract Class）** 体现了一种 **“自下而上”** 的思维。它是从多个具体子类中，**抽取共性**而形成的。这是一种归纳性的设计。

Spring源码中大量使用接口来定义行为规范（如`BeanFactory`），同时使用抽象类来提供通用模板（如`AbstractApplicationContext`），两者结合，构建了既灵活又稳定的框架结构。

## 总结 📚

本节课中我们一起学习了：
1.  Spring通过读取**Bean定义信息**（`BeanDefinition`）来知道需要管理哪些对象。
2.  Bean定义的加载是一个**读取 -> 解析 -> 封装 -> 注册**的标准流程。
3.  Spring框架的强大生命力源于其**可扩展性**，通过**接口定义规范**和**模板方法提供扩展点**来实现。
4.  理解**接口**（自上而下的约束）与**抽象类**（自下而上的抽象）的设计思想差异，有助于我们深入理解框架源码。

![](img/bc0165c6346fd03e6f9db9478b00ec65_15.png)

掌握这些核心原理和设计思想，而不仅仅是记忆流程，才能真正提升我们理解、使用和扩展Spring框架的能力。