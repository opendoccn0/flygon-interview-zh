# 030：Spring加载Bean的过程及框架的扩展 🚀

在本节课中，我们将要学习Spring框架如何加载Bean定义信息并创建Bean对象，同时深入理解Spring框架强大的扩展能力是如何设计的。我们会从最基础的配置文件解析讲起，逐步深入到源码中的扩展点设计。

## 概述

Spring框架的核心是一个IOC容器，用于装载和管理应用程序中的对象。容器如何知道要创建哪些对象以及如何创建它们呢？这依赖于我们预先提供的Bean定义信息。本节将详细解析Spring加载这些定义信息、创建Bean对象的过程，并探讨框架为支持不同配置方式（如XML、注解）而设计的扩展机制。

## Bean定义信息的加载

上一节我们提到了IOC容器，本节中我们来看看容器是如何获取到需要管理的对象信息的。

![](img/b4cedb7573f2987ec9bfa93644d608d7_1.png)

Spring容器需要通过某种方式感知到需要创建哪些对象。无论是早期的XML配置文件，还是后来为了简化操作而广泛使用的注解或配置类，这些方式都预先定义了Bean对象的信息。容器在启动时，会加载这些定义信息。

![](img/b4cedb7573f2987ec9bfa93644d608d7_3.png)

![](img/b4cedb7573f2987ec9bfa93644d608d7_5.png)

那么，这些配置文件中定义的到底是什么呢？它被称为 **Bean的定义信息**。例如，使用反射创建对象时，必须知道对象的类名、属性值等信息。配置文件（XML或注解）的作用就是提供这些信息。

以下是一个XML配置文件的例子，它定义了一个Bean：

![](img/b4cedb7573f2987ec9bfa93644d608d7_7.png)

```xml
<bean id="userService" class="com.example.UserService">
    <property name="username" value="${jdbc.username}"/>
</bean>
```

像 `id`、`class`、`property` 的 `name` 和 `value` 等，都是Bean的定义信息。Spring框架提供了一个名为 `BeanDefinition` 的接口来承载这些信息。无论是XML还是注解，最终都会被解析并组装成 `BeanDefinition` 对象，然后加载到容器中。

## 配置文件的解析过程

理解了Bean定义信息是什么之后，我们来看看Spring是如何解析配置文件并将其转换为 `BeanDefinition` 对象的。

![](img/b4cedb7573f2987ec9bfa93644d608d7_9.png)

![](img/b4cedb7573f2987ec9bfa93644d608d7_11.png)

如果是你来实现一个XML配置文件的解析，你会怎么做？流程大致如下：
1.  使用IO流读取XML文件到内存。
2.  将读取到的字符串（XML内容）通过DOM或SAX等解析器转换为 `Document` 文档对象。
3.  遍历 `Document` 中的节点（Node），将每个节点的属性和值取出。
4.  将这些信息设置到 `BeanDefinition` 对象中。

![](img/b4cedb7573f2987ec9bfa93644d608d7_13.png)

Spring源码的实现与我们设想的流程完全一致。在 `AbstractApplicationContext` 类的 `refresh()` 方法中，有一个关键的步骤叫 `loadBeanDefinitions`（加载Bean定义）。在此过程中，Spring会将外部的XML文件转换为 `Resource` 对象，进而获取 `InputStream`，然后将其组装成 `Document` 对象，最后解析文档中的节点来创建 `BeanDefinition`。

![](img/b4cedb7573f2987ec9bfa93644d608d7_15.png)

注解的解析也是类似的原理：Spring扫描到类上的 `@Component`、`@Service` 等注解后，识别出需要管理的类，并将其转换为 `BeanDefinition` 对象。

## 框架的扩展性设计

我们已经了解了XML和注解是如何被解析的。那么，Spring是如何优雅地支持多种配置方式的呢？这得益于其优秀的扩展性设计。

思考一下，如果我们想用Properties文件或JSON文件来定义Bean，是否可行？当然可以，只需要为这种新的配置文件格式提供对应的解析方式即可。关键在于，在读取之前，Spring并不知道我们会使用哪种配置文件。

![](img/b4cedb7573f2987ec9bfa93644d608d7_17.png)

因此，Spring需要定义一个统一的规范。它提供了一个 `BeanDefinitionReader` 接口。任何需要解析配置的操作，都可以实现这个接口。这样，无论未来出现何种新的配置文件格式，只要实现对应的 `BeanDefinitionReader`，并将其注册到Spring中，就可以完成解析。

以下是Spring中扩展点的设计思想：
*   **接口（Interface）**：定义了自上而下的约束和规范。实现类必须遵循接口规定的方法。
*   **抽象类（Abstract Class）**：体现了自下而上的抽象。它将多个具体子类的公共特性抽取出来，形成复用。

Spring源码中有7000多个类，包含了大量的接口和抽象类，其核心目的之一就是为了提供丰富的扩展点，例如：
*   `BeanFactoryPostProcessor`：允许在Bean定义加载后、实例化前对其进行修改。
*   `BeanPostProcessor`：允许在Bean初始化前后执行自定义逻辑。
*   模板方法模式：在 `AbstractApplicationContext.refresh()` 方法中，就预留了像 `onRefresh()` 这样的空方法（模板方法）供子类扩展。Spring Boot内嵌Tomcat服务器的创建，就是在 `onRefresh()` 方法中完成的。

## 总结

本节课中我们一起学习了Spring加载Bean的核心流程与框架的扩展机制。
1.  Spring通过加载 **Bean定义信息（BeanDefinition）** 来知道需要管理哪些对象。
2.  对于XML配置，Spring通过IO读取、DOM解析、节点遍历的步骤将其转换为 `BeanDefinition`。注解的解析也是类似的原理。
3.  Spring框架的强大生命力源于其优秀的 **扩展性**。它通过 `BeanDefinitionReader` 等接口定义了规范，支持多种配置方式。
4.  框架中大量使用 **接口**（自上而下的规范）和 **抽象类**（自下而上的抽象）来设计扩展点，如 `BeanPostProcessor` 和模板方法 `onRefresh()`，允许开发者在不修改框架源码的情况下增强功能。

![](img/b4cedb7573f2987ec9bfa93644d608d7_19.png)

理解这些底层流程和设计思想，不仅能帮助我们在面试中脱颖而出，更能让我们深刻理解Spring生态的运作原理，从而更好地使用和扩展这个强大的框架。