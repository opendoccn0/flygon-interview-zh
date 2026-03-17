# 071：数据源代理

![](img/c7fe820941667e6622fb3551a0468670_1.png)

在本节课中，我们将要学习Seata AT模式中的另一个核心组件——数据源代理。我们将分析数据源是如何被Seata代理的，以及代理后的数据源如何参与到SQL解析、Undo Log生成等关键流程中。

![](img/c7fe820941667e6622fb3551a0468670_3.png)

## 概述

![](img/c7fe820941667e6622fb3551a0468670_5.png)

上节课我们分析了Seata TCC模式（或称为两阶段提交，2PC）的执行流程。本节课我们将聚焦于AT模式中的关键环节：数据源代理。AT模式的核心在于两点：一是获取全局锁并开启全局事务；二是解析SQL并写入用于回滚的Undo Log快照。上节课我们通过分析 `GlobalTransactionalScanner` 类，理清了2PC的执行流程。本节课，我们将深入数据源代理的内部机制。

## 数据源代理的入口

上一节我们介绍了全局事务的扫描与拦截机制，本节中我们来看看数据源是如何被代理的。数据源代理的入口位于Seata的自动配置类中。

在Spring Boot启动时，Seata通过自动装配类 `SeataAutoConfiguration` 进行配置。其中，一个关键的Bean后置处理器 `SeataDataSourceBeanPostProcessor` 负责对数据源进行代理。

这个类实现了Spring的 `BeanPostProcessor` 接口。该接口是Spring的核心扩展点之一，它允许在Bean初始化前后执行自定义逻辑。以下是该接口的两个核心方法：

*   `postProcessBeforeInitialization`: 在Bean初始化之前执行。
*   `postProcessAfterInitialization`: 在Bean初始化之后执行。

在 `SeataDataSourceBeanPostProcessor` 的 `postProcessAfterInitialization` 方法中，进行了关键判断：

```java
if (bean instanceof DataSource && !(bean instanceof DataSourceProxy)) {
    // 对数据源进行代理
    return new DataSourceProxy((DataSource) bean);
}
```

这段代码的逻辑是：如果当前Bean是一个 `DataSource`（数据源），并且它还不是一个 `DataSourceProxy`（数据源代理对象），那么就将其包装成一个 `DataSourceProxy` 并返回。

![](img/c7fe820941667e6622fb3551a0468670_7.png)

所以，所有被Spring管理的、符合条件的数据源Bean，在初始化完成后都会被Seata替换为其代理对象。我们的分析重点也就落在了 `DataSourceProxy` 这个类上。

![](img/c7fe820941667e6622fb3551a0468670_9.png)

## DataSourceProxy 分析

`DataSourceProxy` 是数据源代理的核心类。它的主要功能可以概括为以下三点：

1.  **标识资源组ID**：为每个数据源标识一个唯一的资源组ID。
2.  **缓存表元数据**：如果配置开启，会启动定时任务线程池，定期更新数据库表的元数据信息（如表结构、主键等）并缓存到本地。这能极大提升后续SQL解析和Undo Log生成的效率，避免频繁查询数据库。
3.  **生成代理连接**：重写 `getConnection()` 方法，返回一个被代理的 `Connection` 对象。

![](img/c7fe820941667e6622fb3551a0468670_11.png)

其初始化逻辑（`init` 方法）主要就是完成上述1、2两点配置工作。而第3点则体现在其重写的 `getConnection` 方法中：

```java
@Override
public Connection getConnection() throws SQLException {
    // 获取原始连接，然后将其包装成代理连接
    Connection targetConnection = targetDataSource.getConnection();
    return new ConnectionProxy(this, targetConnection);
}
```

![](img/c7fe820941667e6622fb3551a0468670_13.png)

可以看到，通过数据源代理获取的数据库连接，实际上是一个 `ConnectionProxy` 对象。这意味着，后续所有基于此连接执行的数据库操作，都将处于Seata的监控和管理之下。

## ConnectionProxy 与 SQL 执行代理

![](img/c7fe820941667e6622fb3551a0468670_15.png)

`ConnectionProxy` 继承自 `AbstractConnectionProxy`。在面向对象设计中，抽象类通常用于封装通用逻辑。`AbstractConnectionProxy` 中就定义了创建SQL执行语句代理对象的通用方法。

![](img/c7fe820941667e6622fb3551a0468670_17.png)

当我们通过 `Connection` 对象创建 `Statement` 或 `PreparedStatement` 来执行SQL时，Seata的代理机制会再次介入。

以下是 `AbstractConnectionProxy` 中的关键方法：

```java
@Override
public Statement createStatement() throws SQLException {
    Statement targetStatement = targetConnection.createStatement();
    return new StatementProxy(this, targetStatement);
}

![](img/c7fe820941667e6622fb3551a0468670_19.png)

@Override
public PreparedStatement prepareStatement(String sql) throws SQLException {
    // 获取数据库类型、表元数据等信息...
    PreparedStatement targetPreparedStatement = targetConnection.prepareStatement(sql);
    return new PreparedStatementProxy(this, targetPreparedStatement, sql);
}
```

![](img/c7fe820941667e6622fb3551a0468670_21.png)

无论创建的是 `StatementProxy` 还是 `PreparedStatementProxy`，它们都是原生JDBC对象的代理。这样做的目的，是为了在最终执行SQL语句时，能够插入Seata的逻辑。

## StatementProxy 与 PreparedStatementProxy

`StatementProxy` 和 `PreparedStatementProxy` 是执行SQL语句的最终代理对象。它们重写了执行SQL的关键方法，如 `execute`, `executeQuery`, `executeUpdate`。

![](img/c7fe820941667e6622fb3551a0468670_23.png)

在这些被重写的方法内部，并没有直接执行SQL，而是将执行权委托给了一个名为 `ExecuteTemplate` 的类。例如：

![](img/c7fe820941667e6622fb3551a0468670_25.png)

```java
@Override
public boolean execute() throws SQLException {
    return ExecuteTemplate.execute(this, (statement, args) -> statement.execute());
}
```

`ExecuteTemplate` 是Seata中一个非常重要的执行模板。它根据SQL的类型（INSERT、UPDATE、DELETE、SELECT FOR UPDATE等），选择不同的“执行器”来执行。这些执行器才是真正完成“解析SQL”、“生成Undo Log前镜像”、“获取全局锁”、“执行真实SQL”、“生成Undo Log后镜像”等一系列AT模式核心操作的地方。

## 总结

本节课我们一起学习了Seata数据源代理的完整链条：

1.  **入口**：通过 `SeataDataSourceBeanPostProcessor` 这个Bean后置处理器，在Spring容器中将原生 `DataSource` 替换为 `DataSourceProxy`。
2.  **连接代理**：`DataSourceProxy` 的 `getConnection()` 方法返回的是 `ConnectionProxy` 对象。
3.  **语句代理**：通过 `ConnectionProxy` 创建的 `Statement` 或 `PreparedStatement`，实际是 `StatementProxy` 或 `PreparedStatementProxy`。
4.  **执行路由**：代理语句的执行方法（`execute`/`executeUpdate`等）将执行权交给 `ExecuteTemplate`，由它根据SQL类型路由到具体的执行器。

![](img/c7fe820941667e6622fb3551a0468670_27.png)

至此，我们理清了从数据源到SQL执行前的整个代理流程。下节课，我们将深入分析 `ExecuteTemplate` 及其背后的各种执行器，看看它们是如何协作完成AT模式下的SQL解析、Undo Log记录和资源锁定的。