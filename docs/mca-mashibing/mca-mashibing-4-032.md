# 032：线程的状态 🧵

![](img/e331da05eb9409c22e6ad281d2c891e1_1.png)

在本节课中，我们将要学习Java线程的几种核心状态及其相互之间的转换关系。理解线程的状态是掌握多线程编程的基础，它帮助我们清晰地知道线程在生命周期中的不同阶段。

## 线程状态概述

线程从创建到销毁，会经历一系列定义好的状态。Java的`Thread`类中定义了这些状态，我们可以通过程序来观察和测试它们。

## 线程状态详解

上一节我们介绍了线程的基本概念，本节中我们来看看线程的具体状态。Java线程主要有六种状态，它们分别是：**NEW**、**RUNNABLE**、**BLOCKED**、**WAITING**、**TIMED_WAITING** 和 **TERMINATED**。

以下是线程状态迁移图的简要说明：

![](img/e331da05eb9409c22e6ad281d2c891e1_1.png)

### 1. NEW（新建）
当我们使用`new Thread()`创建一个线程对象，但尚未调用`start()`方法时，线程就处于**NEW**状态。

### 2. RUNNABLE（可运行）
调用`start()`方法后，线程进入**RUNNABLE**状态。这个状态在Java层面是一个统称，其内部包含了两个子状态：
*   **READY（就绪）**：线程已准备好，在CPU的等待队列中排队，等待被调度执行。
*   **RUNNING（运行）**：线程已被操作系统选中，正在CPU上执行。

线程可以通过`yield()`方法从**RUNNING**状态让出CPU，回到**READY**状态。

### 3. BLOCKED（阻塞）
当线程试图进入一个`synchronized`同步代码块或方法，但未能获取到对应的锁时，线程会进入**BLOCKED**状态。一旦成功获取到锁，线程就会回到**RUNNABLE**状态。

### 4. WAITING（等待）
线程在**RUNNABLE**状态下，如果调用了`Object.wait()`、`Thread.join()`或`LockSupport.park()`方法，则会进入**WAITING**状态。这是一个无限期等待的状态，需要其他线程通过`notify()`/`notifyAll()`或`unpark()`来唤醒。

### 5. TIMED_WAITING（超时等待）
此状态与**WAITING**类似，但等待是有时间限制的。当线程调用了`Thread.sleep(long millis)`、`Object.wait(long timeout)`、`Thread.join(long millis)`或`LockSupport.parkNanos()`等方法时，会进入此状态。时间到期后，线程会自动回到**RUNNABLE**状态。

### 6. TERMINATED（终止）
当线程的`run()`方法执行完毕或因为异常而退出时，线程进入**TERMINATED**状态。处于此状态的线程不能再通过调用`start()`方法重新启动。

## 状态获取与测试

了解了状态定义后，我们来看看如何在代码中获取线程的状态。在Java中，可以通过`Thread.getState()`方法来获取一个线程的当前状态。

以下是一个简单的示例代码，演示了部分状态的获取：

```java
Thread t = new Thread(() -> {
    // 线程任务
});
// 此时状态为 NEW
System.out.println(t.getState());

![](img/e331da05eb9409c22e6ad281d2c891e1_3.png)

t.start();
// 此时状态为 RUNNABLE
System.out.println(t.getState());

// 等待线程执行完毕
t.join();
// 此时状态为 TERMINATED
System.out.println(t.getState());
```

需要注意的是，像**BLOCKED**、**WAITING**这类状态，通常需要精心设计测试场景（例如，在另一个线程中观察目标线程的状态）才能准确捕获。

## 状态管理的层次

关于线程状态的管理，需要明确一点：这些状态是由JVM（Java虚拟机）定义和管理的。但JVM本身是运行在操作系统之上的一个应用程序，因此线程的调度（如在**RUNNABLE**的**READY**和**RUNNING**子状态间切换）最终是由操作系统的CPU调度器来执行的。例如，CPU通过时间片轮转机制，每隔一段时间就将正在运行的线程挂起（从**RUNNING**切回**READY**），并选择另一个线程执行。

## 总结

![](img/e331da05eb9409c22e6ad281d2c891e1_5.png)

本节课中我们一起学习了Java线程的六种核心状态：**NEW**、**RUNNABLE**、**BLOCKED**、**WAITING**、**TIMED_WAITING** 和 **TERMINATED**。我们了解了每种状态的含义、触发条件以及状态之间的转换路径。虽然线程状态本身在面试中直接提问的频率不高，但深入理解它是掌握多线程同步、通信和调试的坚实基础。在后续学习操作系统相关知识时，你会发现进程/线程的状态模型与此是相通的。