# 119：数据源代理-undoLog生成 📚

![](img/0cedf2e81804911797e8a337d17f4735_1.png)

在本节课中，我们将深入分析Seata数据源代理的核心机制，特别是undoLog（回滚日志）是如何生成和写入数据库的。我们将跟随源码执行流程，一步步揭示其工作原理。

![](img/0cedf2e81804911797e8a337d17f4735_3.png)

## 概述

![](img/0cedf2e81804911797e8a337d17f4735_5.png)

上节课我们介绍了`AbstractConnectionProxy`及其创建的`Statement`代理对象。本节中，我们来看看当通过这些代理对象执行SQL时，Seata如何拦截并生成用于数据回滚的关键信息——undoLog。

## 执行入口与模板模式

![](img/0cedf2e81804911797e8a337d17f4735_7.png)

无论是`StatementProxy`还是`PreparedStatementProxy`，其执行SQL的核心方法（如`execute`、`executeUpdate`）最终都会调用`ExecutorTemplate.execute()`方法。

![](img/0cedf2e81804911797e8a337d17f4735_9.png)

![](img/0cedf2e81804911797e8a337d17f4735_11.png)

以下是关键代码路径：
```java
// 在 StatementProxy 或 PreparedStatementProxy 中
executeTemplate.execute(...);
```

`ExecutorTemplate`是一个模板类，它根据SQL语句的类型（INSERT、UPDATE、DELETE等）创建不同的具体执行器（Executor）。这里应用了**模板模式**，所有具体执行器都继承自一个共同的父类`AbstractDMLBaseExecutor`。

## 具体执行流程

![](img/0cedf2e81804911797e8a337d17f4735_13.png)

![](img/0cedf2e81804911797e8a337d17f4735_15.png)

![](img/0cedf2e81804911797e8a337d17f4735_17.png)

上一节我们介绍了执行器的选择机制，本节中我们来看看被选中的执行器（如`InsertExecutor`）具体做了什么。

进入`AbstractDMLBaseExecutor.execute()`方法，其核心步骤如下：
1.  **绑定全局事务ID**：将当前线程的全局事务ID（XID）与数据库连接绑定。
2.  **设置全局锁**：这是一个标识，表明当前操作处于全局事务中。
3.  **调用`doExecute()`**：这是执行具体业务SQL和生成undoLog的关键。

![](img/0cedf2e81804911797e8a337d17f4735_19.png)

![](img/0cedf2e81804911797e8a337d17f4735_21.png)

`doExecute()`是一个抽象方法，在其子类`AbstractDMLBaseExecutor`中实现。由于MySQL默认是自动提交事务，而Seata需要在提交前做一些准备，因此流程会进入处理自动提交的逻辑。

## 生成前后镜像

在自动提交的处理逻辑中，Seata做了以下几件重要的事情：

![](img/0cedf2e81804911797e8a337d17f4735_23.png)

以下是核心步骤：
1.  **关闭自动提交**：通过`connectionProxy.setAutoCommit(false)`将连接改为手动提交模式。这是为了暂缓真正的数据提交。
2.  **调用手动提交方法**：执行`executorForCommit.commit()`，这个方法内部完成了核心操作。
3.  **生成前镜像（Before Image）**：执行SQL**之前**，查询并保存数据快照。
4.  **执行业务SQL**：执行实际的INSERT、UPDATE或DELETE语句。
5.  **生成后镜像（After Image）**：执行SQL**之后**，再次查询并保存数据快照。
6.  **暂存undoLog**：将生成的前后镜像信息暂存起来，等待后续真正写入数据库。

![](img/0cedf2e81804911797e8a337d17f4735_25.png)

至此，用于回滚的数据（前后镜像）已经准备就绪，但业务数据**尚未提交**到数据库。

## 注册分支与提交事务

真正的提交发生在`connectionProxy.commit()`方法中。其内部的`doCommit()`方法完成了三件大事：

以下是`doCommit`方法的核心任务：
1.  **注册分支事务**：向事务协调器（TC）注册当前分支，生成分支事务ID。
2.  **写入undoLog**：调用`flushUndoLogs()`方法，将之前暂存的前后镜像信息**真正写入**到数据库的`undo_log`表中。
3.  **提交本地事务**：调用原生Connection的`commit()`方法，将业务数据变更提交到数据库。这也就是AT模式的第一阶段提交。

![](img/0cedf2e81804911797e8a337d17f4735_27.png)

## undoLog的最终落盘

![](img/0cedf2e81804911797e8a337d17f4735_29.png)

![](img/0cedf2e81804911797e8a337d17f4735_31.png)

`flushUndoLogs()`方法是undoLog写入数据库的关键。对于MySQL，其实现类`MySQLUndoLogManager`中的`insertUndoLog`方法最终会执行INSERT语句，将包含XID、分支ID、前后镜像等信息的undoLog记录插入到`undo_log`表。

## 总结

![](img/0cedf2e81804911797e8a337d17f4735_33.png)

![](img/0cedf2e81804911797e8a337d17f4735_35.png)

![](img/0cedf2e81804911797e8a337d17f4735_37.png)

本节课我们一起学习了Seata数据源代理生成undoLog的完整流程。我们了解到，Seata通过代理数据库连接和语句，在业务SQL执行前后捕获数据快照（前后镜像），并在第一阶段提交时，先将这些回滚信息写入`undo_log`表，再提交业务数据。这套机制是Seata AT模式实现全局事务回滚的基石。通过分析，我们也看到了模板模式、代理模式等设计模式在其中的巧妙应用。