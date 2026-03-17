# 116：源码入口 🔍

在本节课中，我们将学习如何找到Seata源码的入口，并分析客户端启动的核心流程和关键类型。我们将从Spring Boot的自动装配机制入手，逐步深入到全局事务扫描器，为后续的源码分析打下基础。

## 启动流程概述

![](img/626bc2591b25890ff985fa14983e59fc_1.png)

Seata客户端的启动可以分为以下几个核心步骤：

1.  自动加载各种Bean以及配置信息。
2.  初始化TM（事务管理器）。
3.  初始化RM（资源管理器）。
4.  代理数据源。
5.  连接TC（事务协调器）。
6.  注册RM和TM。
7.  开启全局事务。

上一节我们介绍了Seata的基本概念，本节中我们来看看源码的入口点在哪里。

## 源码入口：自动装配类

Seata本质上是一个Spring Boot应用。因此，其源码入口遵循Spring Boot的自动装配机制。启动时会自动扫描并加载 `META-INF/spring.factories` 文件中的配置类。

![](img/626bc2591b25890ff985fa14983e59fc_3.png)

在官方案例中，我们关注引入的Seata依赖包。在其 `spring.factories` 文件中，可以找到一个关键的自动配置类：

![](img/626bc2591b25890ff985fa14983e59fc_5.png)

```java
io.seata.spring.boot.autoconfigure.GlobalTransactionAutoConfiguration
```

这个 `GlobalTransactionAutoConfiguration` 类就是Seata的自动配置类。它是我们分析源码的起点。

## 核心类型：全局事务扫描器

在 `GlobalTransactionAutoConfiguration` 类中，通过 `@Bean` 注解注入了一个非常重要的组件：

```java
@Bean
public GlobalTransactionScanner globalTransactionScanner() {
    return new GlobalTransactionScanner(applicationId, txServiceGroup);
}
```

这里创建了一个 `GlobalTransactionScanner`（全局事务扫描器）对象。它的作用是扫描被 `@GlobalTransactional` 注解标注的类，这是开启分布式事务的入口点。

![](img/626bc2591b25890ff985fa14983e59fc_7.png)

![](img/626bc2591b25890ff985fa14983e59fc_9.png)

接下来，我们深入分析这个 `GlobalTransactionScanner` 类。

### GlobalTransactionScanner 的继承与实现

`GlobalTransactionScanner` 类结构复杂，它继承和实现了多个接口，以实现其核心功能：

*   **继承 `AbstractAutoProxyCreator`**：这是一个Spring AOP抽象类，具备生成代理对象的功能。这表明Seata通过AOP机制对业务方法进行增强。
*   **实现 `ApplicationListener`**：这是一个监听器接口，用于监听Spring容器的事件。
*   **实现 `InitializingBean`**：该接口允许Bean在属性设置完成后执行自定义初始化逻辑。
*   **实现 `DisposableBean`**：用于在Bean销毁时执行清理工作。
*   **实现 `ApplicationContextAware`**：用于获取Spring的 `ApplicationContext` 容器。

在类的属性中，有两个关键参数需要注意：
*   **`applicationId`**：服务名。
*   **`txServiceGroup`**：事务分组名。

### 初始化客户端：InitializingBean 的作用

`GlobalTransactionScanner` 实现了 `InitializingBean` 接口，因此会执行 `afterPropertiesSet()` 方法。这个方法是我们分析客户端初始化流程的关键。

```java
@Override
public void afterPropertiesSet() {
    // 初始化TM和RM客户端
    initClient();
}
```

在 `initClient()` 方法中，主要完成了以下工作：
1.  检查应用名称和事务分组名是否为空。
2.  调用 `TmClient.init(...)` 初始化TM（事务管理器）。
3.  调用 `RmClient.init(...)` 初始化RM（资源管理器）。

这对应了启动流程中的第2和第3步。具体的初始化细节我们将在后续章节详细分析。

### 创建代理对象：AOP 的核心

作为AOP抽象类的子类，`GlobalTransactionScanner` 重写了 `wrapIfNecessary` 方法。Spring容器中所有的Bean都会经过此方法，以判断是否需要被代理（增强）。

以下是该方法的核心逻辑：

```java
@Override
protected Object wrapIfNecessary(Object bean, String beanName, Object cacheKey) {
    // 1. 检查是否是TCC模式
    if (TCCBeanParserUtils.isTccAutoProxy(bean, beanName, applicationContext)) {
        // 处理TCC模式的代理
        return bean;
    }
    // 2. 检查是否存在全局事务注解
    if (!GlobalTransactionScanner.class.equals(bean.getClass())) {
        if (globalTransactionalInterceptor == null) {
            globalTransactionalInterceptor = new GlobalTransactionalInterceptor(failureHandlerHook);
        }
        // 3. 添加拦截器
        Advisor advisor = new DefaultPointcutAdvisor(pointcut, globalTransactionalInterceptor);
        // ... 将advisor添加到代理工厂
    }
    return bean;
}
```

其工作流程可以概括为：
1.  **判断模式**：首先检查当前Bean是否为TCC模式，如果是，则走TCC的拦截逻辑。
2.  **检查注解**：如果不是TCC模式，则判断该类或方法上是否存在 `@GlobalTransactional` 或 `@GlobalLock` 注解。
3.  **添加拦截器**：如果存在相关注解，则为该Bean创建一个代理对象，并植入一个核心的拦截器：`GlobalTransactionalInterceptor`。

这个拦截器是后续执行全局事务逻辑的核心。

## 拦截器与事务执行

当浏览器发起请求，调用被 `@GlobalTransactional` 注解标注的方法时，请求会首先进入代理对象，并触发 `GlobalTransactionalInterceptor` 拦截器的 `invoke` 方法。

以下是 `invoke` 方法的核心逻辑：

```java
public Object invoke(final MethodInvocation methodInvocation) throws Throwable {
    // 1. 获取当前执行的方法
    Method method = methodInvocation.getMethod();
    // 2. 解析注解，获取全局事务和全局锁元数据
    GlobalTransactional globalTransactionalAnnotation = getAnnotation(method, GlobalTransactional.class);
    GlobalLock globalLockAnnotation = getAnnotation(method, GlobalLock.class);
    // 3. 判断并执行事务
    if (globalTransactionalAnnotation != null) {
        // 执行全局事务逻辑
        return handleGlobalTransaction(methodInvocation, globalTransactionalAnnotation);
    } else if (globalLockAnnotation != null) {
        // 执行全局锁逻辑（用于读隔离）
        return handleGlobalLock(methodInvocation, globalLockAnnotation);
    } else {
        // 无注解，直接执行原方法
        return methodInvocation.proceed();
    }
}
```

关键点在于 `handleGlobalTransaction` 方法，它负责处理全局事务的开启、提交或回滚。这正是Seata分布式事务管理的核心所在，我们将在下一节课中详细剖析。

## 总结

![](img/626bc2591b25890ff985fa14983e59fc_11.png)

本节课我们一起学习了Seata源码的入口和分析方法。我们首先从Spring Boot的自动装配机制入手，找到了核心配置类 `GlobalTransactionAutoConfiguration` 和全局事务扫描器 `GlobalTransactionScanner`。

我们分析了 `GlobalTransactionScanner` 的两大核心功能：
1.  **客户端初始化**：通过实现 `InitializingBean` 接口，在 `afterPropertiesSet()` 方法中初始化TM和RM客户端。
2.  **AOP代理增强**：通过重写 `wrapIfNecessary` 方法，为标注了 `@GlobalTransactional` 注解的Bean创建代理对象，并植入 `GlobalTransactionalInterceptor` 拦截器。

![](img/626bc2591b25890ff985fa14983e59fc_13.png)

最后，我们看到了事务执行的入口：当请求到来时，会由拦截器的 `invoke` 方法处理，并最终调用 `handleGlobalTransaction` 来执行全局事务逻辑。

![](img/626bc2591b25890ff985fa14983e59fc_15.png)

![](img/626bc2591b25890ff985fa14983e59fc_16.png)

下节课，我们将深入 `handleGlobalTransaction` 方法，详细分析全局事务的开启、提交和回滚全过程。