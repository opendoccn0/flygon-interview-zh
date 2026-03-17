# 167：@ComponentScan注解解析 🧭

在本节课中，我们将要学习Spring框架中一个核心注解——`@ComponentScan`。我们将探讨它的作用、基本用法以及它在Spring Boot中的实际应用场景。

## 概述

`@ComponentScan`注解是Spring框架中的一个关键配置注解，它用于定义Spring容器在启动时需要扫描的包路径，以自动发现和注册Bean。

## 注解的基本作用

上一节我们介绍了`@ComponentScan`注解的概述，本节中我们来看看它的具体作用。

`@ComponentScan`注解主要用于指定Spring框架扫描组件的路径。被`@ComponentScan`修饰的Java类，如果没有在其中明确指定要扫描的包，那么它默认扫描的路径是当前这个Java类所在的包及其所有子包。

![](img/052dc14b57301c8168256eceb5ba80df_1.png)

以下是该注解的核心功能点：
*   **路径扫描**：自动扫描指定包及其子包下的所有类。
*   **Bean注册**：发现带有`@Component`、`@Service`、`@Repository`、`@Controller`等注解的类，并将它们注册为Spring容器管理的Bean。
*   **自动装配**：为这些Bean完成依赖注入。

## 在Spring Boot中的应用

了解了基本作用后，我们来看看`@ComponentScan`在Spring Boot项目中是如何被使用的。

在Spring Boot的源码中，有一个核心注解叫做`@SpringBootApplication`。点开这个注解的源码，我们会发现它是一组注解的复合体，其中就包含了`@ComponentScan`注解。

这意味着，当你在主启动类上使用`@SpringBootApplication`时，实际上已经隐式地使用了`@ComponentScan`，其默认扫描范围就是主启动类所在的包。

## 注解的配置与使用

上一节我们看到了`@ComponentScan`在Spring Boot中的默认集成，本节中我们来看看如何显式地配置和使用它。

`@ComponentScan`注解内部可以定义许多属性信息。如果你想扫描的包不在当前默认路径下，你可以显式地使用`@ComponentScan`来指定。

以下是基本的配置语法：
```java
@ComponentScan("com.example.demo")
```
这行代码会指示Spring扫描`com.example.demo`包及其所有子包。

如果需要扫描多个包，可以使用逗号进行分隔：
```java
@ComponentScan({"com.example.service", "com.example.controller"})
```

## 总结

![](img/052dc14b57301c8168256eceb5ba80df_3.png)

本节课中我们一起学习了`@ComponentScan`注解。我们了解到它是Spring框架中用于自动扫描和注册Bean的核心注解，其默认扫描路径是声明该注解的类所在的包。在Spring Boot中，它被集成在`@SpringBootApplication`注解内。同时，我们也学习了如何通过`basePackages`等属性显式地指定一个或多个需要扫描的包路径，从而灵活地控制Spring容器的组件发现范围。