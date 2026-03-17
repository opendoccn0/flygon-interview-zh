# 072：数据源代理与undoLog生成 📚

![](img/c71a7e3838d190b6160dfdf07b9a7d80_1.png)

在本节课中，我们将深入分析Seata数据源代理的核心机制，特别是undoLog的生成过程。我们将从SQL语句的执行代理开始，逐步追踪到前镜像与后镜像的生成，并最终看到undoLog如何被写入数据库。整个过程将帮助你理解Seata AT模式第一阶段的关键实现细节。

## 数据源代理的执行入口 🔍

上一节我们介绍了数据源代理的基本结构。本节中，我们来看看SQL语句是如何通过代理对象执行的。

在`AbstractConnectionProxy`类中，重写了`createStatement`和`prepareStatement`方法。这两个方法返回的都是代理对象，例如`PreparedStatementProxy`。

![](img/c71a7e3838d190b6160dfdf07b9a7d80_3.png)

![](img/c71a7e3838d190b6160dfdf07b9a7d80_5.png)

在这些代理对象中，执行SQL的关键方法（如`execute`、`executeUpdate`、`executeQuery`）最终都会调用一个核心方法：
```java
executorTemplate.execute(...);
```
这个方法会根据SQL语句的类型，选择不同的执行器模板。这是一种典型的**模板方法模式**的应用。

![](img/c71a7e3838d190b6160dfdf07b9a7d80_7.png)

以下是主要的SQL执行器类型：
*   **UpdateExecutor**: 处理UPDATE语句。
*   **InsertExecutor**: 处理INSERT语句。
*   **DeleteExecutor**: 处理DELETE语句。
*   **SelectForUpdateExecutor**: 处理加锁的SELECT语句。
*   **PlainExecutor**: 处理普通的查询语句。

我们重点关注增、删、改对应的三个执行器。它们都继承自同一个父类：`AbstractDMLBaseExecutor`，这个父类定义了执行SQL的通用模板。

![](img/c71a7e3838d190b6160dfdf07b9a7d80_9.png)

![](img/c71a7e3838d190b6160dfdf07b9a7d80_11.png)

## 执行模板与undoLog生成流程 ⚙️

了解了执行器的结构后，我们进入核心的`execute`方法，看看undoLog是如何在业务SQL执行前后被捕获的。

在`AbstractDMLBaseExecutor.execute(...)`方法中，主要流程如下：
1.  **绑定全局事务ID**：将当前线程与全局事务ID（XID）关联。
2.  **调用`doExecute`方法**：这是一个抽象方法，由具体的子类（如`InsertExecutor`）实现其业务逻辑。但核心的undoLog处理在父类的通用流程中。

关键的`doExecute`方法（在父类中）会判断数据库的提交模式。默认情况下，MySQL是自动提交事务的。但Seata为了控制事务流程，需要将其改为手动提交。

```java
// 将自动提交改为手动提交，暂不真正提交
connectionProxy.setAutoCommit(false);
```
改为手动提交后，程序调用`executorAutoCommitFalse(...)`方法，这个方法是生成undoLog的核心：
1.  **生成前镜像（beforeImage）**：执行业务SQL**之前**，查询当前数据状态并保存。
2.  **执行业务SQL**：执行实际的INSERT/UPDATE/DELETE语句。
3.  **生成后镜像（afterImage）**：执行业务SQL**之后**，再次查询数据状态并保存。
4.  **暂存镜像**：将生成的前后镜像信息暂存起来，为后续写入数据库做准备。

至此，业务SQL已经执行，数据的前后状态也已捕获，但**事务并未真正提交**。

## 分支注册与undoLog持久化 💾

业务SQL执行完成后，接下来需要完成一阶段提交，这包括注册分支事务和持久化undoLog。

程序继续执行，调用`connectionProxy.commit()`方法。在其内部的`doCommit()`方法中，会进行以下关键操作：
1.  **注册分支事务**：向Seata服务端（TC）注册当前分支事务，获取分支事务ID（Branch ID）。
    ```java
    Long branchId = dataSourceManager.branchRegister(...);
    ```
2.  **持久化undoLog**：将之前暂存的前后镜像数据，正式写入数据库的`undo_log`表中。
    ```java
    UndoLogManager.flushUndoLogs(...);
    ```
3.  **提交本地事务**：调用原生数据库连接，执行真正的`commit`操作。
    ```java
    targetConnection.commit();
    ```

![](img/c71a7e3838d190b6160dfdf07b9a7d80_13.png)

![](img/c71a7e3838d190b6160dfdf07b9a7d80_15.png)

其中，`flushUndoLogs`方法会根据数据库类型（如MySQL）调用对应的实现类，最终通过一个INSERT语句将undoLog记录写入`undo_log`表。至此，一阶段工作完成：业务SQL已执行，undoLog已持久化，本地事务已提交。分支事务的执行结果将上报给TC。

![](img/c71a7e3838d190b6160dfdf07b9a7d80_17.png)

## 总结 📝

![](img/c71a7e3838d190b6160dfdf07b9a7d80_19.png)

本节课我们一起学习了Seata数据源代理中undoLog的生成与持久化全过程。我们从一个SQL语句通过代理对象执行开始，分析了Seata如何利用模板方法模式选择执行器，如何在业务SQL执行前后捕获数据镜像（前镜像与后镜像），以及最终如何将undoLog写入数据库并完成一阶段提交。这个过程清晰展示了Seata AT模式实现“对业务无侵入”回滚能力的基础原理。理解这个流程，对于掌握Seata分布式事务的工作机制至关重要。