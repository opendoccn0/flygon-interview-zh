# 145：MyBatis框架中使用的设计模式有哪些

![](img/79a780cf7dce3d2e4c2e307472256d90_0.png)

在本节课中，我们将学习MyBatis框架中应用到的几种核心设计模式。理解这些模式有助于我们深入掌握MyBatis的内部工作原理，并提升代码设计能力。

![](img/79a780cf7dce3d2e4c2e307472256d90_2.png)

## 🏗️ 建造者模式

上一节我们介绍了课程概述，本节中我们来看看第一个设计模式——建造者模式。

在MyBatis环境的初始化过程中，`SqlSessionFactoryBuilder`会调用`XMLConfigBuilder`的`build`方法，读取所有的`mybatis-config.xml`配置文件和映射文件（`Mapper.xml`），以构建MyBatis运行的核心对象——`Configuration`。随后，将这个`Configuration`对象作为参数，构建一个`SqlSessionFactory`对象。这个过程清晰地体现了建造者模式的应用。

![](img/79a780cf7dce3d2e4c2e307472256d90_4.png)

## 🏭 工厂模式

了解了建造者模式后，我们接着探讨工厂模式。

在MyBatis中，`SqlSessionFactory`使用的就是工厂模式，具体来说是一种简单的工厂模式。`SqlSession`是MyBatis工作的核心接口，通过它可以执行SQL语句、获取映射器和管理事务等。我们正是通过`SqlSessionFactory`来获取`SqlSession`实例的。

## 🔒 单例模式

接下来，我们看看MyBatis中单例模式的应用。

![](img/79a780cf7dce3d2e4c2e307472256d90_6.png)

MyBatis中有两个地方使用了单例模式：`ErrorContext`和`LogFactory`。
以下是具体说明：
*   `ErrorContext`：这是一个线程范围内的单例，用于记录该线程执行环境中的错误信息。
*   `LogFactory`：这是提供给整个MyBatis使用的日志工厂，确保全局只有一个日志工厂实例。

![](img/79a780cf7dce3d2e4c2e307472256d90_7.png)

## 🎭 代理模式

在了解了创建型模式后，我们来看一个结构型模式——代理模式。

代理模式可以被认为是MyBatis核心使用的模式。正是由于这个模式，我们只需要编写Mapper接口，而无需编写其实现类。MyBatis在后台通过动态代理技术，为我们生成接口的代理对象，从而完成具体的SQL执行逻辑。

![](img/79a780cf7dce3d2e4c2e307472256d90_9.png)

![](img/79a780cf7dce3d2e4c2e307472256d90_10.png)

## 🔌 适配器模式

最后，我们来学习适配器模式。

![](img/79a780cf7dce3d2e4c2e307472256d90_12.png)

在MyBatis的`logging`包中，定义了一个`Log`接口，该接口定义了MyBatis直接使用的日志方法。那么，`Log`接口由谁来实现呢？MyBatis提供了对多种第三方日志框架（如Log4j、SLF4J等）的实现。这些实现都适配了`Log`接口所定义的方法，从而将所有外部日志框架统一适配到MyBatis的日志包中，这就是适配器模式的典型应用。

![](img/79a780cf7dce3d2e4c2e307472256d90_13.png)

---

![](img/79a780cf7dce3d2e4c2e307472256d90_15.png)

本节课中我们一起学习了MyBatis框架中应用的五种核心设计模式：建造者模式、工厂模式、单例模式、代理模式和适配器模式。理解这些模式如何协同工作，能帮助我们更好地掌握MyBatis的架构设计精髓。