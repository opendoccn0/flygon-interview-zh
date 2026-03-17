# 070：2PC核心源码解读 🔍

![](img/168b1edbce7b8bd64f9d7ec7ac2b2a91_1.png)

在本节课中，我们将深入学习Seata AT模式下2PC（两阶段提交）的核心源码执行流程。我们将从全局事务拦截器入手，逐步分析事务的发起、与TC的通信以及核心的`execute`方法，理解整个分布式事务的生命周期。

---

## 复习：Seata的核心角色与启动流程

上一节我们介绍了全局事务拦截器的入口，本节中我们来看看2PC的核心执行路径。

首先，我们简单回顾一下Seata的三个核心角色：
*   **TC (Transaction Coordinator)**: 事务协调器，即Seata Server，负责协调全局事务。
*   **TM (Transaction Manager)**: 事务管理器，负责开启、提交或回滚全局事务。
*   **RM (Resource Manager)**: 资源管理器，负责管理分支事务资源，即各个具体的微服务。

在我们的案例中，`Order Server`作为TM发起全局事务，`Stock Server`作为RM参与事务。

Spring Boot应用启动时，通过自动配置类`GlobalTransactionAutoConfiguration`会注入一个关键的Bean：`GlobalTransactionScanner`（全局事务扫描器）。它的作用是扫描所有带有`@GlobalTransactional`注解的Bean，并为它们创建代理以增强事务功能。

`GlobalTransactionScanner`继承了Spring AOP的核心类`AbstractAutoProxyCreator`，因此它天生就与Spring容器集成，负责在Bean初始化后为其添加事务拦截器。

---

## 核心入口：GlobalTransactionInterceptor

当用户请求到达被`@GlobalTransactional`注解的方法时，事务拦截器`GlobalTransactionInterceptor`的`invoke`方法会被触发。

以下是`invoke`方法的核心逻辑步骤：
1.  获取并解析`@GlobalTransactional`注解的属性（如超时时间`timeout`，默认为60秒），将其封装为事务信息对象。
2.  判断是否存在全局事务注解。如果存在，则执行全局事务流程；如果不存在，则执行与**全局锁**相关的处理（用于防止脏读/脏写，确保事务隔离性）。

**关键方法**：`handleGlobalTransaction`
这个方法负责获取事务信息并执行全局事务。其内部调用了最核心的`execute`方法。

---

## 2PC核心流程：execute方法详解

`execute`方法是整个2PC阶段执行的核心，它定义了全局事务的完整生命周期。

```java
// 伪代码，展示execute方法的核心步骤
execute() {
    // 1. 获取事务信息
    TransactionInfo txInfo = getTransactionInfo();
    // 2. 开始执行全局事务 (1PC阶段)
    beginTransaction(txInfo);
    try {
        // 执行业务逻辑...
        // 3. 发生异常则回滚 (2PC阶段 - Rollback)
        if (exception) {
            rollbackTransaction(txInfo);
        } else {
            // 4. 无异常则提交 (2PC阶段 - Commit)
            commitTransaction(txInfo);
        }
    } finally {
        // 5. 清理资源
        cleanup(txInfo);
    }
}
```

具体分析如下：

### 步骤一：获取事务信息
*   主要目的是获取全局事务的唯一标识`XID`。
*   根据配置的**事务传播行为**（与Spring事务传播行为一致）执行不同逻辑。
*   如果当前不存在事务，则创建一个新的事务上下文。

![](img/168b1edbce7b8bd64f9d7ec7ac2b2a91_3.png)

### 步骤二：开始执行全局事务（1PC阶段）
这是TM向TC发起“开启全局事务”请求的关键步骤。调用路径为：`beginTransaction` -> `tx.begin()` -> `DefaultTransactionManager.begin()`。

![](img/168b1edbce7b8bd64f9d7ec7ac2b2a91_5.png)

以下是TM与TC通信的关键代码片段：
```java
// 通过Netty客户端向TC发送请求
TmNettyClient.getInstance().sendSyncRequest(request);
```
在此阶段，TM通过Netty通信告知TC开始一个新的全局事务，TC会生成并返回全局唯一的`XID`。这是一个典型的**模板方法模式**应用，在`begin`调用前后预留了钩子方法（`triggerBeforeBegin`、`triggerAfterBegin`）供扩展。

### 步骤三与四：回滚或提交（2PC阶段）
*   **发生异常回滚**：如果业务执行过程中出现异常，TM会通知TC进行全局回滚。TC会协调所有RM，让它们根据**阶段一生成的undo_log**进行数据补偿，恢复至事务前状态。
*   **全局提交**：如果业务正常执行，TM会通知TC进行全局提交。TC会协调所有RM，让它们删除对应的**undo_log**，完成事务。

> **注意**：undo_log的生成与管理，依赖于对数据源（DataSource）的代理。这涉及到AT模式“一阶段”的核心操作：解析SQL、生成前后镜像数据快照。我们将在下节课详细分析数据源代理机制。

![](img/168b1edbce7b8bd64f9d7ec7ac2b2a91_7.png)

### 步骤五：清理资源
无论事务最终提交还是回滚，最后都需要清理当前线程绑定的事务上下文等资源。

![](img/168b1edbce7b8bd64f9d7ec7ac2b2a91_9.png)

---

## 总结

![](img/168b1edbce7b8bd64f9d7ec7ac2b2a91_11.png)

本节课我们一起学习了Seata 2PC模式的核心源码执行流程。

我们首先回顾了Seata的核心角色和`GlobalTransactionScanner`的启动扫描机制。然后，我们深入分析了全局事务拦截器`GlobalTransactionInterceptor`，并重点剖析了承载整个2PC流程的`execute`方法。

我们明确了：
*   **1PC阶段**：包含“获取事务信息”和“开始执行全局事务”。TM在此阶段与TC通信，开启全局事务。
*   **2PC阶段**：包含“全局回滚”或“全局提交”。TM根据业务执行结果，通知TC完成最终的事务决议。

![](img/168b1edbce7b8bd64f9d7ec7ac2b2a91_13.png)

通过本次分析，我们清楚了TM如何发起全局事务并与TC交互的代码路径。下一节课，我们将深入探讨AT模式“一阶段”的另一个关键机制——**数据源代理**，了解undo_log是如何生成和工作的，从而完整理解事务回滚的底层原理。