# 181：SpringBoot的run方法做了什么事情

在本节课中，我们将深入探讨SpringBoot的`run`方法，理解其核心执行流程。这对于理解SpringBoot的启动机制至关重要。

## 面试题背景

这道面试题源自阿里春招，主要考察对SpringBoot源码的理解。它常出现在初中级开发工程师的面试中，有时也会在高级开发工程师面试中遇到。其核心是考察对Spring框架源码的掌握程度。

## 源码入口分析

![](img/1ae67ac4e555ee2e7582422977835c54_1.png)

在SpringBoot工程中，`main`方法通常会调用`SpringApplication.run(...)`方法。其返回值类型为`ConfigurableApplicationContext`。

```java
ConfigurableApplicationContext context = SpringApplication.run(Application.class, args);
```

由于Java的多态特性，我们通常将其书写为`ApplicationContext`。看到这里，熟悉Spring的同学会发现，这与Spring框架中通过加载配置文件进行IOC初始化的过程非常相似，其返回值同样是`ApplicationContext`。

因此，我们可以做出一个初步的猜测：**SpringBoot的`run`方法很可能也执行了类似于Spring IOC初始化的操作**。

## 深入run方法

为了验证这个猜测，我们需要深入`run`方法的源码。点击进入`run`方法，会发现它内部又调用了另一个重载的`run`方法，经过多层调用后，最终会到达一段核心代码。

这段代码中，首先会看到一个秒表计时器，用于记录启动时间。随后，代码会进行一系列对象创建和属性设置的操作，这类似于手动填充实体类，对于理解核心流程帮助不大，我们可以暂时略过。

继续向下分析，会看到以下关键步骤：
1.  设置系统属性。
2.  启动监听器，用于监听特定的事件。
3.  准备环境配置（`environment`）。
4.  处理需要忽略的Bean（`ignored bean infer`）。
5.  打印Banner图。

## 核心：上下文创建与刷新

在完成上述准备工作后，代码进入了最核心的部分：

```java
context = createApplicationContext();
...
prepareContext(context, environment, listeners, applicationArguments, printedBanner);
refreshContext(context);
```

这里，`createApplicationContext()`方法负责创建并初始化`ApplicationContext`对象，也就是我们的IOC容器。

紧接着，`prepareContext`方法为这个上下文对象做进一步的准备工作。

最关键的一步是`refreshContext(context)`。点击进入该方法，并持续深入（例如，进入`AbstractApplicationContext`类），最终我们会遇到一个非常熟悉的方法：**`refresh()`**。

这正是Spring框架源码中**IOC容器初始化的核心方法**，它包含了著名的13个模板方法步骤。SpringBoot在此处巧妙地运用了**模板模式**，将Spring原生的初始化流程整合到了自己的启动过程中。

## 结论总结

本节课我们一起学习了SpringBoot `run`方法的执行流程。

通过源码分析，我们确认了最初的猜测：**SpringBoot的`run`方法本质上就是执行了一个完整的Spring IOC容器初始化过程**。它封装并简化了传统Spring应用的启动步骤，但其底层核心仍然是调用Spring框架的`refresh()`方法来创建和刷新`ApplicationContext`，从而完成所有Bean的加载、实例化和依赖注入。

![](img/1ae67ac4e555ee2e7582422977835c54_3.png)

因此，回答“SpringBoot的run方法做了什么”时，可以概括为：**它负责启动Spring应用，创建IOC容器，并触发其完整的初始化生命周期**。理解这一点，就掌握了SpringBoot启动过程的核心。