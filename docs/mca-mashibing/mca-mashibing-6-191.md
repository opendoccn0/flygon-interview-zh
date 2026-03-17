# 191：实现方法详解 🚀

在本教程中，我们将学习如何在 Spring Boot 应用启动时自动运行特定的代码。这是高级 Java 开发面试中的一个常见问题，理解其原理对于编写中间件或自定义组件至关重要。

## 概述

面试题要求回答如何在 Spring Boot 启动时运行特定代码。这个问题考察的是开发者对 Spring 生命周期和自定义组件集成的理解。例如，在实现自定义定时任务调度器时，需要将调度器类纳入 Spring 的管理周期，这通常意味着需要将其注册到 IOC 容器中。掌握此技能对应高级 Java 开发工程师岗位。

## 核心实现方法

上一节我们介绍了问题的背景和考察点，本节中我们来看看具体的实现方案。

实现方法非常简单：通过实现 Spring 提供的特定接口，即可让代码在应用启动时自动执行。

以下是两种常用的接口：

1.  **`ApplicationRunner` 接口**
2.  **`CommandLineRunner` 接口**

这两个接口的实现方式相同，它们都只定义了一个 `run` 方法。当你的类实现其中任何一个接口，并被 Spring 管理（即成为 IOC 容器中的一个 Bean）时，其 `run` 方法就会在 Spring Boot 应用启动完成后自动执行。

### 代码示例

以下是一个实现 `CommandLineRunner` 接口的示例：

![](img/bb035d3ed56b3469f8119c9e33dbb566_1.png)

```java
import org.springframework.boot.CommandLineRunner;
import org.springframework.stereotype.Component;

@Component
public class MyStartupRunner implements CommandLineRunner {

    @Override
    public void run(String... args) throws Exception {
        // 在这里编写需要在启动时执行的特定代码
        System.out.println("Spring Boot 应用已启动，正在执行初始化任务...");
        // 例如：初始化缓存、加载配置、启动定时任务等
    }
}
```

同样，实现 `ApplicationRunner` 接口的代码结构也非常类似，其 `run` 方法接收一个 `ApplicationArguments` 参数，可以更方便地解析应用启动参数。

```java
import org.springframework.boot.ApplicationArguments;
import org.springframework.boot.ApplicationRunner;
import org.springframework.stereotype.Component;

@Component
public class MyApplicationRunner implements ApplicationRunner {

    @Override
    public void run(ApplicationArguments args) throws Exception {
        // 启动时执行的代码
        System.out.println("使用 ApplicationRunner 执行启动任务");
    }
}
```

通过实现这些接口，可以高效地将自定义初始化逻辑嵌入 Spring Boot 的启动流程中。

![](img/bb035d3ed56b3469f8119c9e33dbb566_3.png)

## 总结

本节课中我们一起学习了在 Spring Boot 启动时运行特定代码的方法。核心答案是：通过实现 **`ApplicationRunner`** 或 **`CommandLineRunner`** 接口，并将实现类交由 Spring IOC 容器管理（例如使用 `@Component` 注解）。这样，在应用启动完成后，接口中定义的 `run` 方法便会自动执行，从而完成数据初始化、资源加载或中间件启动等特定任务。这种方法简单、高效，是解决此类问题的标准实践。