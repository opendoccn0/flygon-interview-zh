# 120：Seata服务端（TC）源码解读 🧠

![](img/b01205a08c74ffa9ccdd9574ce621a1c_1.png)

在本节课中，我们将学习Seata服务端（TC）的核心源码，特别是当客户端发起全局事务提交请求时，服务端是如何处理的。我们将重点关注TC如何创建并记录全局事务信息。

---

## 概述

之前我们详细分析了Seata客户端的源码，包括自动装配、`@GlobalTransactional`注解的处理以及全局事务的发起、提交和回滚流程。在客户端执行全局提交（`commit`）时，会调用Seata服务端（TC）。本节课，我们将深入TC服务端，分析它如何处理客户端的全局事务开启请求，并理解其核心数据存储机制。

## 服务端入口与核心处理类

![](img/b01205a08c74ffa9ccdd9574ce621a1c_3.png)

![](img/b01205a08c74ffa9ccdd9574ce621a1c_5.png)

任何Java项目的启动入口都是`main`函数。Seata TC服务端也不例外，其主启动类位于`Server`类中。

```java
public class Server {
    public static void main(String[] args) {
        // ... 初始化代码
        Coordinator coordinator = DefaultCoordinator.getInstance();
        // ... 启动代码
    }
}
```

在`main`方法中，会初始化一个默认的协调者实例`DefaultCoordinator`。这是我们分析服务端逻辑的起点。

## 全局事务开启的核心方法

在`DefaultCoordinator`类中，处理全局事务开启的方法是`doGlobalBegin`。当客户端发起全局事务请求时，最终会调用到此方法。

```java
public class DefaultCoordinator implements Coordinator {
    protected void doGlobalBegin(GlobalBeginRequest request, GlobalBeginResponse response) {
        // 1. 响应客户端XID
        response.setXid(...);
        // 2. 核心处理：开启全局事务
        core.begin(...);
    }
}
```

![](img/b01205a08c74ffa9ccdd9574ce621a1c_7.png)

`doGlobalBegin`方法主要做两件事：一是向客户端响应全局事务ID（XID），二是调用`core.begin()`方法执行核心的开启逻辑。

![](img/b01205a08c74ffa9ccdd9574ce621a1c_9.png)

![](img/b01205a08c74ffa9ccdd9574ce621a1c_10.png)

## `begin`方法的三步曲

我们进入`core.begin()`方法（具体在`DefaultCore`类中），会发现它主要完成了三个关键步骤：

1.  **构建全局Session**：`GlobalSession session = GlobalSession.create(...)`
2.  **为全局Session添加生命周期监听器**：`session.addSessionLifecycleListener(...)`
3.  **调用Session的begin方法**：`session.begin()`

以下是这三个步骤的详细分析。

### 第一步：构建全局Session

这一步比较简单，目的是创建一个`GlobalSession`对象，用于在服务端内存中代表和管理这个全局事务。它会封装事务分组（`transactionServiceGroup`）、应用ID（`applicationId`）、事务名（`transactionName`）等信息，以便后续各模块间进行信息传递。

### 第二步：添加Session生命周期监听器

这一步的关键是理解`session.addSessionLifecycleListener(...)`。这里用到了**观察者模式**，目的是为`GlobalSession`的生命周期事件（如开始、提交、回滚）添加监听器。

```java
session.addSessionLifecycleListener(SessionHolder.getRootSessionManager());
```

这行代码获取了一个“根Session管理器”并添加为监听器。这个管理器是谁呢？它通过SPI机制根据配置的存储模式（`store.mode`）动态加载。

*   如果`store.mode=db`（数据库模式），则加载`DataBaseSessionManager`。
*   如果`store.mode=file`（文件模式），则加载`FileSessionManager`。
*   如果`store.mode=redis`，则加载`RedisSessionManager`。

由于我们通常使用数据库模式，所以这里获取到的是`DataBaseSessionManager`。它将在Session状态变化时被通知，并执行相应的数据持久化操作。

### 第三步：调用`session.begin()`

这是开启事务的核心。我们进入`GlobalSession.begin()`方法。

![](img/b01205a08c74ffa9ccdd9574ce621a1c_12.png)

![](img/b01205a08c74ffa9ccdd9574ce621a1c_14.png)

```java
public void begin() {
    this.status = GlobalStatus.Begin; // 状态设为“开始”
    this.active = true; // 激活Session
    for (SessionLifecycleListener listener : lifecycleListeners) {
        listener.onBegin(this); // 通知所有监听器
    }
}
```

方法将Session状态设为`Begin`，并标记为活跃状态。然后，它遍历所有生命周期监听器（上一步添加的`DataBaseSessionManager`就在其中），调用它们的`onBegin`方法。

## 数据持久化：写入全局事务表

上一节我们介绍了`session.begin()`会通知监听器。现在，我们来看看作为监听器的`DataBaseSessionManager`在`onBegin`时做了什么。

`DataBaseSessionManager.onBegin()`最终会调用其父类`AbstractSessionManager`的`addGlobalSession`方法。由于是多态，实际执行的是`DataBaseSessionManager`重写后的方法。

在`DataBaseSessionManager.addGlobalSession()`中，核心操作是**写入Session**：

```java
private void addGlobalSession(GlobalSession session) {
    writeSession(session);
}
```

我们进入`writeSession`方法。对于第一次开启的全局事务，它会执行插入操作：

```java
private void writeSession(GlobalSession session) {
    if (session.getTransactionId() == null) {
        // 首次写入，执行INSERT
        insertGlobalTransactionDO(session);
    } else {
        // 非首次，执行UPDATE
        updateGlobalTransactionDO(session);
    }
}
```

![](img/b01205a08c74ffa9ccdd9574ce621a1c_16.png)

![](img/b01205a08c74ffa9ccdd9574ce621a1c_18.png)

`insertGlobalTransactionDO`方法就是向数据库的**全局事务表**（`global_table`）中插入一条记录。插入的数据对象`GlobalTransactionDO`包含了以下关键字段，与`global_table`表结构对应：

![](img/b01205a08c74ffa9ccdd9574ce621a1c_20.png)

| 字段名 | 说明 |
| :--- | :--- |
| `xid` | 全局事务ID |
| `transaction_id` | 事务ID（长整型） |
| `application_id` | 应用ID |
| `transaction_name` | 事务名称 |
| `transaction_service_group` | 事务服务分组 |

这条记录标志着在TC服务端正式注册了一个全局事务。这就是TC在收到客户端“开启全局事务”请求后，最核心的落地操作。

![](img/b01205a08c74ffa9ccdd9574ce621a1c_22.png)

![](img/b01205a08c74ffa9ccdd9574ce621a1c_24.png)

## 总结

本节课我们一起学习了Seata服务端（TC）处理全局事务开启请求的源码流程。

1.  我们从TC服务端的`main`函数入口出发，找到了核心协调者类`DefaultCoordinator`。
2.  分析了其处理全局事务开启请求的`doGlobalBegin`方法。
3.  深入`begin`方法，明确了其**构建Session、添加监听器、触发begin**的三步曲。
4.  重点剖析了**添加监听器**这一步，它通过SPI机制根据配置（`store.mode`）加载对应的`SessionManager`（如`DataBaseSessionManager`），实现了存储模式的解耦。
5.  最后，跟踪了`session.begin()`如何通过观察者模式通知`DataBaseSessionManager`，从而将全局事务信息**持久化插入到数据库的`global_table`表中**。

![](img/b01205a08c74ffa9ccdd9574ce621a1c_26.png)

整个过程清晰地展示了TC如何接收请求、在内存中管理事务状态，并最终将元数据落库，为后续的分支事务注册、全局提交/回滚奠定了基石。其他两张核心表（`branch_table`分支事务表、`lock_table`全局锁表）的写入机制与此类似，都是在相应的事件触发后，由对应的管理器执行数据库操作。