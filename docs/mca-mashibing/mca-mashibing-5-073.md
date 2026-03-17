# 073：Seata服务端（TC）源码解读 🔍

![](img/0bd0499f9b1ee2f9504d5d862d4aaa20_1.png)

在本节课中，我们将要学习Seata服务端（TC）的核心源码。我们将重点关注当客户端发起全局事务提交请求时，服务端是如何接收并处理这个请求的，特别是它如何将全局事务信息持久化到数据库中。

---

上一节我们介绍了Seata客户端（TM/RM）发起全局事务提交的流程。本节中我们来看看，当这个请求到达Seata服务端（TC）后，TC是如何进行处理的。

## 服务端入口与核心处理类

![](img/0bd0499f9b1ee2f9504d5d862d4aaa20_3.png)

Seata服务端本身也是一个Java项目，其启动入口是`main`方法。通过分析源码，我们可以找到处理全局事务请求的核心类。

```java
// 服务端启动类
public class Server {
    public static void main(String[] args) {
        // ... 初始化代码
    }
}
```

在处理客户端请求时，一个关键的协调者类是`DefaultCoordinator`。它包含了处理全局事务生命周期的主要方法。

```java
public class DefaultCoordinator {
    // 处理全局事务开始
    protected void doGlobalBegin(...) { ... }
    // 处理全局事务提交
    protected void doGlobalCommit(...) { ... }
    // 处理全局事务回滚
    protected void doGlobalRollback(...) { ... }
}
```

本节课我们将深入分析`doGlobalBegin`方法，了解全局事务是如何在服务端被记录和管理的。

![](img/0bd0499f9b1ee2f9504d5d862d4aaa20_5.png)

## 全局事务开启流程分析

![](img/0bd0499f9b1ee2f9504d5d862d4aaa20_7.png)

![](img/0bd0499f9b1ee2f9504d5d862d4aaa20_9.png)

当TC接收到开启全局事务的请求时，会调用`DefaultCoordinator.doGlobalBegin`方法。该方法的核心是调用`Core.begin()`方法。

以下是`Core.begin()`方法中执行的关键步骤：

1.  **构建全局会话（GlobalSession）**
2.  **为全局会话添加监听器**
3.  **调用全局会话的begin方法**

接下来，我们将逐一分析这三个步骤。

### 步骤一：构建全局会话

这一步的目的是创建一个`GlobalSession`对象，用于在服务端代表和管理这个全局事务。它会封装事务ID、应用ID、事务组、超时时间等信息。

```java
GlobalSession session = GlobalSession.createGlobalSession(...);
```

### 步骤二：添加会话监听器

这一步涉及观察者设计模式。它为刚创建的`GlobalSession`添加一个生命周期监听器。

```java
session.addSessionLifecycleListener(...);
```

监听器的具体实现是通过SPI机制动态加载的，取决于Seata的存储模式（如file、db、redis）。由于我们配置的是数据库（db）模式，因此这里获取到的是`DatabaseSessionManager`实例。

```java
// 通过SPI加载对应的SessionManager
SessionManager sessionManager = SessionHolder.getRootSessionManager();
// 在db模式下，sessionManager的实际类型是 DatabaseSessionManager
```

### 步骤三：开启全局会话

这是最核心的一步，它最终将事务信息写入数据库。

```java
session.begin();
```

调用`session.begin()`会触发监听器的`onBegin`方法。对于`DatabaseSessionManager`，其`onBegin`方法会调用数据写入逻辑。

写入逻辑的关键方法是`writeSession`，对于首次开启的事务，会执行插入（insert）操作。

```java
// 在 DatabaseSessionManager 中
public void onBegin(GlobalSession session) {
    writeSession(session);
}
// 在写入逻辑中
if (session.getStatus() == GlobalStatus.Begin) {
    insertGlobalTransactionDO(session); // 向数据库插入记录
}
```

这个`insertGlobalTransactionDO`方法，正是向`global_table`（全局事务表）中插入一条记录，记录当前全局事务的ID、状态、应用ID等信息。

```java
// 插入的DO对象结构
public class GlobalTransactionDO {
    private String xid; // 全局事务ID
    private Integer status; // 状态
    private String applicationId; // 应用ID
    private String transactionServiceGroup; // 事务分组
    // ... 其他字段
}
```

![](img/0bd0499f9b1ee2f9504d5d862d4aaa20_11.png)

![](img/0bd0499f9b1ee2f9504d5d862d4aaa20_13.png)

## 核心交互与数据存储总结

![](img/0bd0499f9b1ee2f9504d5d862d4aaa20_15.png)

通过以上分析，我们可以清晰地看到Seata服务端处理全局事务开启请求的完整链条：

![](img/0bd0499f9b1ee2f9504d5d862d4aaa20_17.png)

1.  请求由`DefaultCoordinator.doGlobalBegin`接收。
2.  创建`GlobalSession`对象。
3.  根据配置的存储模式（db），获取`DatabaseSessionManager`并添加为监听器。
4.  调用`session.begin()`，触发监听事件。
5.  `DatabaseSessionManager`执行写入操作，向`global_table`表插入一条全局事务记录。

![](img/0bd0499f9b1ee2f9504d5d862d4aaa20_19.png)

这个过程确保了每一个全局事务在服务端都有一个唯一的标识和状态记录。`branch_table`（分支事务表）和`lock_table`（全局锁表）的写入机制与此类似，分别在分支事务注册和获取全局锁时触发。

---

![](img/0bd0499f9b1ee2f9504d5d862d4aaa20_21.png)

本节课中我们一起学习了Seata服务端（TC）处理全局事务开启请求的源码流程。我们了解到，TC的核心工作是作为事务协调者，通过`DefaultCoordinator`接收请求，并利用`GlobalSession`和基于SPI的`SessionManager`（如`DatabaseSessionManager`）将事务元数据持久化到数据库中（例如`global_table`）。这为后续的事务提交、回滚以及分支事务的协调奠定了坚实的基础。