# 多线程与高并发：P35：异步线程事务回滚问题

在本节课中，我们将学习如何处理一个复杂的多线程场景：当一个由多个并行子任务组成的大任务中，任何一个子任务失败或取消时，如何高效、优雅地终止所有其他正在运行的子任务，并确保事务的一致性。这是一个典型的分布式事务问题在多线程环境下的体现。

## 问题定义与场景类比

上一节我们介绍了多线程的基本概念，本节中我们来看看一个具体的并发难题。

假设有一个大任务，可以分解为A、B、C三个步骤**同时并行执行**。要求是：在并行执行过程中，如果**任何一个**子任务被取消或遇到错误，**所有**其他子任务都必须立即结束。整个过程要求**高效**完成，不能等待所有任务自然结束后再处理失败情况。

这本质上是一个**分布式事务**问题：一个事务被拆分到多个执行单元（线程）上，任何一个子事务失败，整个事务都需要回滚。

一个通俗的例子是准备火锅聚餐：
1.  一个人负责烧开水。
2.  一个人负责买菜洗菜。
3.  一个人负责邀请嘉宾王力宏。
4.  一个人负责邀请嘉宾徐若瑄。

如果负责邀请徐若瑄的人很快反馈“徐若瑄已被约走，无法前来”，那么整个聚餐计划就应该取消。此时，即便邀请王力宏的人还在飞机上，烧水的人水已烧到一半，这些操作都需要被中止。

## 基础实现与问题分析

理解了问题后，我们首先尝试一个最基础的实现，并分析其缺陷。

我们模拟三个任务：`t1`执行3秒（成功），`t2`执行4秒（成功），`t3`执行1秒（失败）。

```java
// 示例代码结构
Thread t1 = new Thread(() -> {
    sleepHelper.sleep(3000); // 模拟3秒工作
    System.out.println("t1 finished");
});
Thread t2 = new Thread(() -> {
    sleepHelper.sleep(4000); // 模拟4秒工作
    System.out.println("t2 finished");
});
Thread t3 = new Thread(() -> {
    sleepHelper.sleep(1000); // 模拟1秒工作后失败
    System.out.println("t3 failed");
});
t1.start(); t2.start(); t3.start();
```

运行上述代码，`t3`在1秒后失败，但程序需要等待最长的`t2`（4秒）结束后才会退出。这不符合“高效”的要求，理想情况是1秒（`t3`失败时）就应触发整体终止。

## 改进一：引入状态监控与暴力终止

为了解决等待问题，一个直观的想法是引入一个监控机制。我们为每个线程定义状态，并让一个监控线程持续检查。

以下是状态枚举和监控思路：

```java
enum Result {
    NOT_END, SUCCESS, FAILED
}

// 每个线程执行完毕后更新自己的Result
// 主线程循环检查所有线程的Result
while (true) {
    for (Task t : taskList) {
        if (t.getResult() == Result.FAILED) {
            System.exit(0); // 发现失败，强制退出程序
        }
    }
}
```

这种方法存在两个严重问题：
1.  **盲等待 (Busy Waiting)**：监控循环会持续消耗CPU资源，效率低下。
2.  **暴力终止**：`System.exit(0)`会强行终止整个JVM进程。这可能导致资源不一致，例如：文件未关闭、网络连接未释放、数据库事务未回滚等，是绝对不可取的。

因此，我们需要一种更优雅的解决方案。

## 改进二：观察者模式与优雅取消

我们需要解决两个核心问题：**避免盲等待**和实现**优雅终止**。

### 1. 避免盲等待：从轮询到通知
我们不采用监控线程轮询的方式，而是让**任务线程在结束时主动通知**。这里可以运用**观察者模式 (Observer Pattern)**。我们引入一个管理者（Boss），每个工作者（Worker）持有Boss的引用。当任何一个Worker结束时，都调用`Boss.end(Worker w)`方法进行报告。

```java
class Boss {
    public void end(Worker w) {
        if (w.getResult() == Result.FAILED) {
            // 通知所有其他Worker取消
            cancelAllWorkers();
        }
    }
}
class Worker implements Runnable {
    private Boss boss;
    @Override
    public void run() {
        try {
            // ... 执行任务
        } finally {
            boss.end(this); // 无论成功失败，最终都报告
        }
    }
}
```
这种设计具有良好的扩展性（Scalability）。新增Worker时，只需将其注册到Boss，无需修改其他Worker的代码。

### 2. 实现优雅终止：定义取消逻辑
优雅终止意味着不能粗暴地打断线程（如`Thread.stop()`），而应让线程**有机会执行清理逻辑后正常退出**。每个任务的取消（Cancel）逻辑可能完全不同。

*   **烧水**：需要关火、把水倒掉。
*   **邀请嘉宾**：需要通知对方“活动取消”。
*   **拷贝文件**：需要删除已拷贝的部分数据。
*   **数据库操作**：需要回滚已插入的记录。

因此，每个`Worker`除了`run()`方法，还应实现自己的`cancel()`方法。

```java
abstract class Worker implements Runnable {
    protected volatile boolean cancelling = false;
    public abstract void cancel(); // 由子类实现具体取消逻辑
}
```

在任务执行过程中，需要**间歇性地检查取消标志**，以便及时响应取消请求。

```java
public void run() {
    while (!isTaskDone() && !cancelling) { // 检查取消标志
        // ... 执行一部分工作
        sleepHelper.sleep(100); // 模拟工作间隙
        if (cancelling) {
            rollback(); // 执行回滚操作
            break;
        }
    }
}
private void rollback() {
    // 执行具体的回滚逻辑，例如删除文件、回滚数据库等
    System.out.println("Rollback completed.");
}
```

## 核心难点：回滚操作本身

回滚（Rollback）操作本身也可能失败，这引入了新的复杂性。例如，数据库事务需要删除5条记录，但在删除第3条时出现异常。

处理原则如下：
1.  **设置总体超时时间**：主任务应设置最大等待时间（`maxWaitTime`）。如果回滚超时，则判定为最终失败。
2.  **记录与告警**：回滚失败意味着系统可能处于不一致状态（脏数据）。此时必须**记录详细日志、触发告警**。
3.  **人工干预**：此类问题通常需要人工介入处理。运维人员需要根据日志定位问题并手动修复。

## 高级实现：使用CompletableFuture

![](img/7f325eab6e44e30e2cf33304db9e0c51_1.png)

对于现代Java开发，可以使用`CompletableFuture`来更简洁地处理此类异步任务链和组合。

![](img/7f325eab6e44e30e2cf33304db9e0c51_3.png)

```java
// 使用线程池执行异步任务
ExecutorService executor = Executors.newCachedThreadPool();

CompletableFuture<Void> futureA = CompletableFuture.runAsync(this::taskA, executor);
CompletableFuture<Void> futureB = CompletableFuture.runAsync(this::taskB, executor);
CompletableFuture<Void> futureC = CompletableFuture.runAsync(this::taskC, executor);

CompletableFuture<Void> allTasks = CompletableFuture.allOf(futureA, futureB, futureC);

// 当任意一个任务完成时（无论成功异常），检查结果
allTasks.whenComplete((result, throwable) -> {
    // 检查futureA, futureB, futureC中是否有异常完成
    if (futureA.isCompletedExceptionally() || futureB.isCompletedExceptionally() || futureC.isCompletedExceptionally()) {
        cancelAllTasks(); // 取消所有任务
    }
});
```

在`cancelAllTasks()`方法中，需要**同步控制**，防止多个失败任务同时触发多次回滚。

```java
private synchronized void cancelAllTasks() {
    if (!cancelled) { // 幂等性控制
        cancelled = true;
        // 调用每个任务的cancel逻辑
        futureA.cancel(true);
        futureB.cancel(true);
        futureC.cancel(true);
    }
}
```

**关键点**：
*   `synchronized`：防止多个线程同时检测到失败，导致重复执行回滚。
*   **幂等性 (Idempotence)**：确保取消操作执行一次和多次的效果相同。

## 总结

![](img/7f325eab6e44e30e2cf33304db9e0c51_5.png)

本节课中我们一起学习了如何解决“异步线程事务回滚”这一复杂问题。我们从最基础的实现开始，逐步剖析了**盲等待**和**暴力终止**的弊端。进而，通过引入**观察者模式**将轮询改为事件通知，并强调了为每个任务设计**独立取消和回滚逻辑**的重要性。我们还探讨了回滚操作失败时的处理原则：**超时控制、日志告警与人工干预**。最后，我们介绍了使用`CompletableFuture`进行高级异步编排的简化方案。解决此类问题的核心在于**设计清晰的协作机制**和**保证资源操作的安全性及一致性**。