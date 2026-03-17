Spring Boot面试精讲：P172：Spring Boot的核心注解剖析

在本节课中，我们将要学习一道来自阿里的经典面试题：Spring Boot的核心注解是什么，以及它主要由哪几个注解组成。这道题主要考察面试者对Spring Boot源码的理解，对应的薪资范围通常在15K到20K之间，面向中级Java开发工程师岗位。

---

### **Spring Boot的核心注解**

首先，我们需要明确Spring Boot的核心注解是哪个。Spring Boot的核心注解是 **`@SpringBootApplication`**，这也是Spring Boot应用启动类上唯一的注解。

上一节我们明确了核心注解的身份，本节中我们来看看它的内部构成。

`@SpringBootApplication` 注解本身是一个组合注解，它一共包含了7个注解。但这7个注解中有4个是元注解（如`@Target`， `@Retention`等），因此，真正起核心作用的注解只有以下3个。

以下是构成 `@SpringBootApplication` 的三个核心注解：

1.  **`@SpringBootConfiguration`**
    这个注解从名称上就可以看出，它封装了Spring框架的 `@Configuration` 注解。`@Configuration` 注解的作用是**将当前类标记为一个配置类**，使其能够替代传统的XML配置文件，实现基于Java的配置。

2.  **`@EnableAutoConfiguration`**
    这个注解是Spring Boot自动配置功能的核心。它**开启了自动装配机制**。同时，它也允许开发者关闭某些特定的自动配置选项。其内部起核心作用的注解是 `@Import` 注解。例如，若要关闭数据源的自动配置，可以在 `@SpringBootApplication` 注解中使用排除属性：
    ```java
    @SpringBootApplication(exclude = {DataSourceAutoConfiguration.class})
    ```

3.  **`@ComponentScan`**
    这是一个组件扫描注解。**如果没有进行任何配置，它会默认扫描当前启动类所在包及其所有子包下的组件**。如果开发者进行了配置，它就会按照配置的路径进行扫描。例如：
    ```java
    @ComponentScan(“com.mashibing”)
    ```
    此时，它就会扫描 `com.mashibing` 包路径下的所有组件。

---

![](img/c94115a18298d2e595c32c2d91a7f2da_1.png)

![](img/c94115a18298d2e595c32c2d91a7f2da_2.png)

### **总结**

本节课中我们一起学习了Spring Boot的核心注解 `@SpringBootApplication`。我们了解到它并非一个单一注解，而是一个由三个核心注解组合而成的复合注解：`@SpringBootConfiguration` 负责标记配置类，`@EnableAutoConfiguration` 负责开启自动配置，`@ComponentScan` 负责组件扫描。理解这三个注解的作用，是掌握Spring Boot自动配置和启动原理的关键。