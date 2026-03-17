# 117：2PC核心源码解读 🚀

![](img/1acf767d019f79213a0ceab6003de604_1.png)

在本节课中，我们将深入学习Seata AT模式下2PC（两阶段提交）的核心源码执行流程。我们将从全局事务拦截器入手，逐步分析事务的发起、执行、提交与回滚等关键环节。

---

## 复习与背景

上一节我们介绍了`GlobalTransactionalInterceptor`全局事务拦截器，并提到其`invoke`方法是事务执行的入口。本节中，我们来看看这个入口方法内部如何驱动整个2PC流程。

Seata架构中有三个核心角色：
*   **TC (Transaction Coordinator)**: 事务协调器，即Seata Server。
*   **TM (Transaction Manager)**: 事务管理器，负责开启全局事务。
*   **RM (Resource Manager)**: 资源管理器，即各个参与事务的微服务。

在我们的案例中，`order-server`作为TM发起全局事务，`order-server`和`storage-server`作为RM参与事务。

## 全局事务扫描器与拦截器

`GlobalTransactionalScanner`继承了Spring的`AbstractAutoProxyCreator`，它是一个AOP处理器，负责扫描所有带有`@GlobalTransactional`注解的Bean，并为它们添加代理增强。其核心方法是`wrapIfNecessary`，它会为符合条件的Bean添加`GlobalTransactionalInterceptor`拦截器。

当用户请求到达时，该拦截器会首先生效，执行其`invoke`方法。

## 核心流程：`invoke`方法解析

`GlobalTransactionalInterceptor.invoke`方法是整个2PC流程的驱动器。以下是其主要逻辑步骤：

1.  **获取全局锁**：首先尝试获取全局锁，这是AT模式防止脏读/脏写的关键机制。
2.  **处理全局事务**：调用`handleGlobalTransaction`方法，这是执行全局事务的核心。
3.  **执行业务逻辑**：在全局事务上下文内执行实际的业务方法。

## 核心中的核心：`execute`方法

![](img/1acf767d019f79213a0ceab6003de604_3.png)

`handleGlobalTransaction`方法内部会调用`TransactionalTemplate.execute`方法。**这个方法封装了2PC模式完整的核心流程**，其伪代码逻辑如下：

![](img/1acf767d019f79213a0ceab6003de604_5.png)

```java
public Object execute(TransactionalExecutor business) throws Throwable {
    // 1. 获取或创建事务信息
    TransactionInfo txInfo = business.getTransactionInfo();
    // 2. 获取或创建全局事务上下文（主要获取XID）
    GlobalTransaction tx = GlobalTransactionContext.getCurrentOrCreate();

    try {
        // 3. 开启全局事务（一阶段开始）
        tx.begin(txInfo.getTimeout(), txInfo.getName());
        try {
            // 4. 执行业务逻辑
            Object rs = business.execute();
            // 5. 提交全局事务（二阶段提交）
            tx.commit();
            return rs;
        } catch (Throwable ex) {
            // 6. 发生异常，回滚全局事务（二阶段回滚）
            completeTransactionAfterThrowing(txInfo, tx, ex);
            throw ex;
        }
    } finally {
        // 7. 清理资源
        triggerAfterCompletion();
        cleanUp();
    }
}
```

![](img/1acf767d019f79213a0ceab6003de604_7.png)

![](img/1acf767d019f79213a0ceab6003de604_9.png)

这个方法清晰地对应了2PC的两个阶段：
*   **一阶段 (`tx.begin`)**: 开启事务，执行业务SQL，生成undo_log。
*   **二阶段 (`tx.commit` 或 `rollback`)**: 根据一阶段结果，全局提交或利用undo_log进行补偿回滚。

## 一阶段详解：TM如何与TC通信

在`tx.begin()`方法中，TM（客户端）需要与TC（Seata Server）通信，注册并开启一个全局事务。我们跟踪`DefaultGlobalTransaction.begin()`方法：

1.  **身份校验**：确保当前调用者是TM角色。
2.  **发起请求**：通过`TransactionalManager.begin()`方法向TC发起请求。
3.  **网络通信**：其底层默认通过Netty客户端(`TmNettyClient`)将请求发送给TC服务端。
4.  **获取XID**：TC会生成一个全局唯一的XID（事务ID）并返回给TM。此后，该XID将随着后续服务调用在链路中传递。

![](img/1acf767d019f79213a0ceab6003de604_11.png)

关键代码片段：
```java
// DefaultGlobalTransaction.begin()
if (role == GlobalTransactionRole.Launcher) {
    // 只有Launcher（即TM）才能发起begin
    if (LOGGER.isDebugEnabled()) {
        LOGGER.debug("Begin new global transaction.");
    }
    // 通过事务管理器发起begin请求，核心是获取XID
    status = transactionManager.begin(null, null, txName, timeout);
}
// TransactionManager.begin() 最终通过Netty客户端发送请求
GlobalBeginRequest request = new GlobalBeginRequest();
request.setTransactionName(txName);
request.setTimeout(timeout);
GlobalBeginResponse response = (GlobalBeginResponse) syncCall(request);
```

![](img/1acf767d019f79213a0ceab6003de604_13.png)

## 总结与下节预告

本节课我们一起学习了Seata 2PC模式的核心源码流程：

![](img/1acf767d019f79213a0ceab6003de604_15.png)

1.  我们回顾了Seata的核心角色和`GlobalTransactionalInterceptor`的起源。
2.  我们深入分析了`TransactionalTemplate.execute`方法，它揭示了2PC“一阶段准备、二阶段提交/回滚”的完整骨架。
3.  我们详细跟踪了一阶段中TM如何通过Netty与TC通信，发起全局事务并获取XID。

我们已经清楚了整体框架，但还有两个关键细节需要深入：
*   **数据源代理**：一阶段中，Seata如何通过代理数据源，拦截SQL并生成`undo_log`？
*   **二阶段回滚**：发生异常时，如何利用`undo_log`进行精确的事务补偿回滚？

![](img/1acf767d019f79213a0ceab6003de604_17.png)

下节课，我们将重点分析“数据源代理”机制，这是理解AT模式“自动”实现分支事务回滚的基础。