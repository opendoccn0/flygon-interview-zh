# 118：数据源代理 🛠️

![](img/e557822091c6cba64e4743d0ad3027dd_1.png)

在本节课中，我们将要学习Seata AT模式中的另一个核心组件——**数据源代理**。上节课我们分析了Seata的2PC（两阶段提交）执行流程，本节课我们将深入探讨数据源是如何被代理，以及代理后如何完成SQL解析、Undo Log记录等关键操作的。

![](img/e557822091c6cba64e4743d0ad3027dd_3.png)

## 概述

![](img/e557822091c6cba64e4743d0ad3027dd_5.png)

Seata的AT模式有两个核心点：一是获取全局锁并开启全局事务；二是解析SQL并写入用于回滚的Undo Log快照。上节课我们通过分析`GlobalTransactionalScanner`类，了解了全局事务的拦截与2PC流程。本节课我们将聚焦于**数据源代理**，它是在全局事务拦截成功后，实际执行业务SQL并生成Undo Log的关键环节。

## 数据源代理的入口

在Seata的自动配置类`SeataAutoConfiguration`中，除了我们熟知的`GlobalTransactionalScanner`，还有一个重要的Bean后置处理器：`SeataDataSourceBeanPostProcessor`。正是这个处理器负责对数据源进行代理。

`SeataDataSourceBeanPostProcessor`实现了Spring的`BeanPostProcessor`接口。该接口允许在Bean初始化前后执行自定义逻辑。以下是其核心方法：

*   `postProcessBeforeInitialization`: 在Bean初始化之前调用，此处未做重要操作。
*   `postProcessAfterInitialization`: 在Bean初始化之后调用，是数据源代理的关键。

在`postProcessAfterInitialization`方法中，会判断当前Bean是否为`DataSource`类型，并且**不是**一个代理对象（即`DataSourceProxy`）。如果满足条件，则会调用`DataSourceProxyManager.get().proxyDataSource(...)`方法，将原始数据源包装成一个`DataSourceProxy`（数据源代理对象）并返回。

**核心流程总结**：当Spring容器初始化数据源Bean时，`SeataDataSourceBeanPostProcessor`会将其拦截，并替换为Seata的`DataSourceProxy`代理对象。

## 数据源代理对象（DataSourceProxy）

`DataSourceProxy`是数据源代理的核心类。它的主要功能可以归纳为以下三点：

1.  **标识资源组ID**：为每个数据源分配一个唯一的资源组ID（Resource Group ID）。
2.  **定时更新元数据**：如果配置开启，会启动定时任务，不断更新相关表的元数据信息并缓存到本地。这能提升性能，避免每次执行SQL时都去查询数据库元数据。
3.  **生成代理连接对象**：这是最关键的一点。`DataSourceProxy`重写了`getConnection()`方法。

我们来看一下`DataSourceProxy`的初始化方法（`init`方法）和连接获取：

![](img/e557822091c6cba64e4743d0ad3027dd_7.png)

```java
// 简化示例，展示核心逻辑
public class DataSourceProxy extends AbstractDataSourceProxy {
    private void init(DataSource dataSource) {
        // 1. 设置资源组ID
        this.resourceGroupId = "default";
        // 2. 获取数据库类型（如MySQL、Oracle）
        this.dbType = getDbType(dataSource);
        // 3. 如果配置开启，初始化并启动定时更新元数据的任务
        if (ENABLE_TABLE_META_CHECKER) {
            initTableMetaExecutor();
        }
    }

    @Override
    public Connection getConnection() throws SQLException {
        // 获取原始连接
        Connection targetConnection = targetDataSource.getConnection();
        // 返回一个代理连接对象
        return new ConnectionProxy(this, targetConnection, dbType);
    }
}
```

可以看到，`getConnection()`方法返回的不再是JDBC原生的`Connection`，而是一个`ConnectionProxy`（连接代理对象）。AT模式中自动记录Undo Log和获取全局锁等操作，正是通过这个`ConnectionProxy`及其后续的代理对象完成的。

![](img/e557822091c6cba64e4743d0ad3027dd_9.png)

## 连接代理对象（ConnectionProxy）

`ConnectionProxy`继承自`AbstractConnectionProxy`。父类`AbstractConnectionProxy`封装了许多通用逻辑，并引用了`DataSourceProxy`、`StatementProxy`和`PreparedStatementProxy`。

在`AbstractConnectionProxy`中，有两个关键方法被重写：

*   `createStatement()`: 创建执行SQL的Statement对象。
*   `prepareStatement(String sql)`: 创建防SQL注入的PreparedStatement对象。

这两个方法返回的都不是原生对象，而是Seata的代理对象：`StatementProxy` 和 `PreparedStatementProxy`。这意味着，所有通过此连接执行的SQL语句，都将由Seata的代理对象来处理。

![](img/e557822091c6cba64e4743d0ad3027dd_11.png)

**执行流程梳理**：应用代码获取连接 -> `DataSourceProxy.getConnection()`返回`ConnectionProxy` -> `ConnectionProxy.createStatement/prepareStatement`返回`StatementProxy/PreparedStatementProxy` -> 最终由代理对象执行SQL。

## SQL执行代理对象（StatementProxy/PreparedStatementProxy）

![](img/e557822091c6cba64e4743d0ad3027dd_13.png)

无论是`StatementProxy`还是`PreparedStatementProxy`，它们都包含了执行SQL的核心方法：

*   `executeQuery(String sql)`: 执行查询。
*   `executeUpdate(String sql)`: 执行更新（INSERT, UPDATE, DELETE）。
*   `execute(String sql)`: 执行SQL。

![](img/e557822091c6cba64e4743d0ad3027dd_15.png)

这些方法内部，都会将SQL语句和参数交给一个**SQL执行模板类** `ExecuteTemplate` 来处理。

![](img/e557822091c6cba64e4743d0ad3027dd_17.png)

```java
// 以PreparedStatementProxy为例
public class PreparedStatementProxy extends AbstractPreparedStatementProxy {
    @Override
    public int executeUpdate() throws SQLException {
        // 通过ExecuteTemplate执行SQL
        return ExecuteTemplate.execute(this, (statement, args) -> statement.executeUpdate());
    }
}
```

`ExecuteTemplate` 是Seata的SQL执行中枢。它会根据SQL的类型（INSERT、UPDATE、DELETE、SELECT FOR UPDATE等）和AT模式的上下文，选择对应的“执行器”来执行。这些执行器才是真正负责**解析SQL、生成Undo Log前镜像、获取全局锁、执行原生SQL、生成Undo Log后镜像**等复杂逻辑的地方。

## 总结

本节课我们一起学习了Seata数据源代理的核心机制：

1.  **入口**：通过`SeataDataSourceBeanPostProcessor`在Spring容器中拦截并代理原始数据源。
2.  **核心代理对象**：`DataSourceProxy`负责管理数据源，并在获取连接时返回`ConnectionProxy`。
3.  **连接与语句代理**：`ConnectionProxy`及其创建的`StatementProxy`/`PreparedStatementProxy`，确保所有SQL执行流经Seata。
4.  **执行枢纽**：最终所有SQL都由`ExecuteTemplate`根据类型分发到具体的执行器，从而无缝集成Undo Log记录、全局锁管理等分布式事务逻辑。

![](img/e557822091c6cba64e4743d0ad3027dd_19.png)

通过这一系列的代理，Seata实现了对业务代码**无侵入**的分布式事务支持。开发者只需像使用普通数据源一样操作数据库，背后的Undo Log记录、资源锁定等均由数据源代理层自动完成。下节课，我们将深入分析`ExecuteTemplate`和各类SQL执行器，看它们如何具体完成AT模式下的关键操作。