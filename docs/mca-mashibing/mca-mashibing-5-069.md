# 069：源码入口 🔍

在本节课中，我们将学习如何找到Seata源码的入口，并分析客户端启动的核心流程。我们将从Spring Boot的自动配置开始，逐步深入到全局事务扫描器的核心逻辑。

## 概述

![](img/8888d98b03a26d8ed1fc1f0fe9b050f8_1.png)

Seata客户端的启动遵循一系列标准步骤。理解这些步骤是分析源码的基础。一个典型的Seata客户端启动流程如下：

1.  自动加载各种Bean以及配置信息。
2.  初始化事务管理器（TM）。
3.  初始化资源管理器（RM）。
4.  代理数据源。
5.  连接事务协调器（TC），并注册RM和TM。
6.  开启全局事务。

在分析源码时，我们需要将之前讲解的AT模式案例代入，以便更好地理解各个组件的作用。

![](img/8888d98b03a26d8ed1fc1f0fe9b050f8_3.png)

## 源码入口：自动配置类

既然Seata是一个Spring Boot项目，其启动时必然会通过`spring.factories`文件自动扫描并加载配置类。这是我们寻找源码入口的第一个关键点。

以下是Seata自动配置的核心类：

![](img/8888d98b03a26d8ed1fc1f0fe9b050f8_5.png)

```java
org.springframework.boot.autoconfigure.EnableAutoConfiguration=\
  io.seata.spring.boot.autoconfigure.SeataAutoConfiguration,\
  io.seata.spring.boot.autoconfigure.GlobalTransactionAutoConfiguration
```

其中，`GlobalTransactionAutoConfiguration` 是我们需要重点关注的第一块源码入口，因为它与开启全局事务的 `@GlobalTransactional` 注解直接相关。

## 核心组件：全局事务扫描器

进入 `GlobalTransactionAutoConfiguration` 类后，我们可以看到它通过 `@Bean` 注解注入了一个核心组件：`GlobalTransactionScanner`。

```java
@Bean
public GlobalTransactionScanner globalTransactionScanner(...) {
    return new GlobalTransactionScanner(applicationId, txServiceGroup, ...);
}
```

这个 `GlobalTransactionScanner` 就是全局事务扫描器。它的作用是扫描被 `@GlobalTransactional` 注解标注的类，并为这些类生成代理对象，植入事务拦截器。

上一节我们介绍了源码的自动配置入口，本节中我们来看看这个核心的扫描器具体做了哪些事情。

### 扫描器的继承关系与职责

`GlobalTransactionScanner` 本身结构复杂，承担了多项职责：

1.  **继承自AOP抽象类**：它继承了 `AbstractAutoProxyCreator`。这表明它具备AOP（面向切面编程）的能力，能够为Bean生成代理对象并进行功能增强。在后续的源码学习中，你会发现AOP对于实现各种代理和增强变得越来越重要。
2.  **实现监听器接口**：它实现了 `ApplicationListener` 接口，用于监听Spring容器的事件。
3.  **管理Bean生命周期**：它实现了 `InitializingBean` 和 `DisposableBean` 接口，用于在Bean初始化和销毁时执行特定逻辑。

以下是该扫描器需要关注的两个核心属性：
*   **`applicationId`**： 服务名。
*   **`txServiceGroup`**： 事务分组名。

### 初始化客户端：TM与RM

在 `GlobalTransactionScanner` 实现的 `ApplicationListener` 接口方法中，我们找到了客户端初始化的关键调用。

```java
@Override
public void onApplicationEvent(WebServerInitializedEvent event) {
    initClient();
}
```

`initClient()` 方法内部会进行一系列检查，并最终调用以下两个核心方法：
*   `TmClient.init(applicationId, txServiceGroup, ...)`： 初始化事务管理器（TM）。
*   `RmClient.init(applicationId, txServiceGroup, ...)`： 初始化资源管理器（RM）。

这一步对应了我们之前提到的客户端启动流程中的第2和第3步。

### 生成代理对象与植入拦截器

`GlobalTransactionScanner` 的核心功能在于其AOP能力。它重写了父类 `AbstractAutoProxyCreator` 的 `wrapIfNecessary` 方法。Spring容器中所有的Bean都会经过此方法，以判断是否需要被代理。

以下是该方法内的关键逻辑：

1.  **检查TCC模式**：首先判断当前Bean是否是TCC模式的代理对象。如果是，则植入TCC对应的拦截器。
2.  **检查全局事务注解**：如果不是TCC模式，则检查Bean上是否存在 `@GlobalTransactional` 或 `@GlobalLock` 注解。
3.  **添加拦截器**：如果发现存在全局事务注解，则为该Bean添加一个关键的拦截器：`GlobalTransactionalInterceptor`。

这个过程意味着，当我们使用 `@GlobalTransactional` 注解标注一个方法（例如订单服务的创建订单方法）时，`GlobalTransactionScanner` 会为该Bean生成一个代理对象。这个代理对象在执行业务方法时，会先经过 `GlobalTransactionalInterceptor` 拦截器的处理。

## 事务拦截器：执行入口

那么，这个拦截器具体在什么时候、做什么事情呢？这就要回到我们之前的案例。

当浏览器发起请求，调用被 `@GlobalTransactional` 注解标注的方法（如 `OrderService.createOrder()`）时，请求会进入代理对象，并触发 `GlobalTransactionalInterceptor.invoke()` 方法。

以下是 `invoke` 方法的核心逻辑：

1.  **获取元数据**：获取当前执行的方法、`@GlobalTransactional` 注解信息以及 `@GlobalLock` 注解信息。这里验证了我们之前课程中提到的“全局锁”概念，它用于在分布式事务中管理数据访问隔离。
2.  **判断与执行**：根据是否获取到全局事务注解，来决定是执行全局事务逻辑，还是只执行本地业务逻辑。

至此，我们找到了开启全局事务的最终执行入口。后续的源码分析将重点深入 `GlobalTransactionalInterceptor` 内部，看它如何“执行全局事务”。

![](img/8888d98b03a26d8ed1fc1f0fe9b050f8_7.png)

## 总结

本节课我们一起学习了如何寻找和分析Seata源码的入口：

![](img/8888d98b03a26d8ed1fc1f0fe9b050f8_9.png)

1.  我们从Spring Boot的 `spring.factories` 和自动配置类 `GlobalTransactionAutoConfiguration` 入手。
2.  重点分析了核心组件 `GlobalTransactionScanner`。它有两个主要职责：
    *   在Bean生命周期中初始化TM和RM客户端。
    *   利用AOP机制，为标注了 `@GlobalTransactional` 的Bean生成代理对象并植入事务拦截器 `GlobalTransactionalInterceptor`。
3.  最终，我们定位到全局事务的触发执行入口是拦截器的 `invoke` 方法。当外部请求调用代理方法时，便会进入此方法处理分布式事务逻辑。

![](img/8888d98b03a26d8ed1fc1f0fe9b050f8_11.png)

![](img/8888d98b03a26d8ed1fc1f0fe9b050f8_13.png)

我们当前的分析就像画出了一张地图的主干道，看到了 `GlobalTransactionScanner` 分出的两条主要“分支”：一条是客户端初始化的分支，另一条是AOP代理与拦截的分支。在接下来的课程中，我们将沿着“执行全局事务”这条分支继续深入，逐步揭开Seata分布式事务管理的核心面纱。