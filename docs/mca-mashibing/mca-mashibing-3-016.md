# 016：线程的状态 🧵

![](img/4412bc4a4cb1d3ea44dee7960e882ddf_1.png)

在本节课中，我们将要学习Java线程的几种核心状态及其转换关系。理解线程状态是掌握多线程编程的基础，它帮助我们分析程序运行时线程的行为。

上一节我们介绍了线程的基本概念，本节中我们来看看线程在其生命周期中会经历哪些具体状态。

## 线程状态总览

线程状态指的是线程在其生命周期中所处的不同阶段。这些状态中，有些可以通过程序代码直接检测到，有些则不一定，但它们都是实际存在的。

下图清晰地展示了Java线程状态的迁移过程：

![](img/4412bc4a4cb1d3ea44dee7960e882ddf_1.png)

Java线程主要有六个常见状态，它们分别是：
1.  **NEW** (新建)
2.  **RUNNABLE** (可运行)
3.  **BLOCKED** (阻塞)
4.  **WAITING** (无限期等待)
5.  **TIMED_WAITING** (限期等待)
6.  **TERMINATED** (终止)

接下来，我们将逐一详细解释这些状态。

## 状态详解与转换

### NEW (新建状态)

当我们使用 `new Thread()` 创建一个线程对象，但尚未调用其 `start()` 方法时，线程就处于 **NEW** 状态。

### RUNNABLE (可运行状态)

一旦调用了线程的 `start()` 方法，线程就进入了 **RUNNABLE** 状态。这个状态在Java中是一个统称，其内部实际上包含了两个子状态：
*   **READY** (就绪)：线程已经准备好运行，正在等待CPU调度器分配时间片。它位于CPU的等待队列中。
*   **RUNNING** (运行中)：线程已经获得了CPU时间片，正在执行其 `run()` 方法中的代码。

线程调度器会负责在 **READY** 和 **RUNNING** 之间切换线程。当时间片用完，线程会从 **RUNNING** 回到 **READY** 队列；当被调度器选中，则从 **READY** 进入 **RUNNING**。

### TERMINATED (终止状态)

当线程的 `run()` 方法正常执行完毕，或因异常退出后，线程进入 **TERMINATED** 状态。**需要特别注意**：一个线程一旦终止，就不能再通过调用 `start()` 方法重新启动。

### BLOCKED, WAITING, TIMED_WAITING

在 **RUNNABLE** 状态下，线程还可能因为某些操作进入其他等待或阻塞状态。

*   **BLOCKED (阻塞)**：当线程试图进入一个由 `synchronized` 关键字保护的同步代码块或方法，但未能获得对应的锁时，就会进入此状态。一旦获得锁，它将回到 **RUNNABLE** 状态。
*   **WAITING (无限期等待)**：当线程主动调用 `Object.wait()`、`Thread.join()` 或 `LockSupport.park()` 方法时，会进入此状态。它需要等待其他线程发出通知（如 `Object.notify()`/`notifyAll()`）或执行特定操作（如 `LockSupport.unpark()`）才能回到 **RUNNABLE** 状态。
*   **TIMED_WAITING (限期等待)**：此状态与 **WAITING** 类似，但带有时间限制。线程通过调用 `Thread.sleep(long millis)`、`Object.wait(long timeout)`、`Thread.join(long millis)` 等方法进入此状态。在指定的时间结束后，线程会自动尝试回到 **RUNNABLE** 状态。

## 状态的管理与常见问题

这些线程状态是由JVM（Java虚拟机）管理的。由于JVM本身是运行在操作系统上的一个程序，它在管理线程状态时必然需要与操作系统协作，因此两者密不可分。

以下是关于线程状态的一些常见问题解答：

*   **线程挂起**：在操作系统中，CPU通过时间片轮转的方式执行多个线程。当一个线程的CPU时间片用完，被操作系统从运行中切换出去时，这个过程就称为“线程被挂起”。它随后会回到就绪队列等待下一次调度。
*   **杀死线程**：强制终止一个线程（例如已废弃的 `Thread.stop()` 方法）会导致线程进入 **TERMINATED** 状态。
*   **与操作系统线程的对应关系**：这取决于JVM的具体实现。在早期的实现和许多现代JVM（如HotSpot）中，Java线程通常与操作系统内核线程是一一对应的（即1:1模型）。但并非所有实现都是如此。

## 代码示例：获取线程状态

![](img/4412bc4a4cb1d3ea44dee7960e882ddf_3.png)

在Java中，我们可以通过 `Thread.getState()` 方法来获取一个线程的当前状态。

以下是一个简单的代码示例，演示了线程从创建到结束的状态变化：

```java
public class ThreadStateDemo {
    public static void main(String[] args) throws InterruptedException {
        Thread t = new Thread(() -> {
            for (int i = 0; i < 5; i++) {
                System.out.println("Running...");
            }
        });

        // NEW 状态
        System.out.println("Before start: " + t.getState());

        t.start();
        // RUNNABLE 状态
        System.out.println("After start: " + t.getState());

        // 等待线程t执行完毕
        t.join();
        // TERMINATED 状态
        System.out.println("After join: " + t.getState());
    }
}
```

**代码说明**：
1.  线程 `t` 在调用 `start()` 前处于 **NEW** 状态。
2.  调用 `start()` 后，线程进入 **RUNNABLE** 状态。
3.  主线程调用 `t.join()` 等待 `t` 执行完成，当 `t` 的 `run()` 方法执行完毕后，`t` 进入 **TERMINATED** 状态。

**注意**：要观测 **BLOCKED**、**WAITING** 等状态，通常需要设计更复杂的多线程交互场景，例如在一个线程等待锁时，由另一个线程去打印它的状态。

## 总结

本节课中我们一起学习了Java线程的六种核心状态：**NEW**, **RUNNABLE**, **BLOCKED**, **WAITING**, **TIMED_WAITING**, **TERMINATED**。我们了解了每种状态的含义、触发条件以及状态之间的转换关系。

虽然线程状态本身在面试中直接提问的频率不高，但深入理解它对于诊断多线程程序问题、理解后续将讲到的操作系统进程/线程调度原理至关重要。在Linux系统中，线程被视为“轻量级进程”，其状态概念与Java线程状态有很多相通之处。

![](img/4412bc4a4cb1d3ea44dee7960e882ddf_5.png)

![](img/4412bc4a4cb1d3ea44dee7960e882ddf_5.png)