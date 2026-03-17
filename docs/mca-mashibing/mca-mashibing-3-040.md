# 040：Semaphore

在本节课中，我们将要学习Java多线程编程中的一个重要工具——Semaphore（信号量）。我们将了解它的基本概念、工作原理以及如何使用它来实现线程间的同步与限流控制。

## Semaphore的基本概念 🚦

上一节我们介绍了其他同步工具，本节中我们来看看Semaphore。Semaphore，中文常译为“信号量”或“信号灯”。你可以将其想象成一个灯塔或信号灯，它内部维护着一个“许可”数量。

创建一个Semaphore对象时，你需要传入一个整数 `permits`，它代表允许同时获取许可的线程数量。

```java
Semaphore s = new Semaphore(1);
```

![](img/6e1a169777f0d6b180a55e31d58f0abc_1.png)

## Semaphore的工作原理 ⚙️

![](img/6e1a169777f0d6b180a55e31d58f0abc_3.png)

Semaphore的核心思想是：线程在执行特定代码前，必须从Semaphore中获取一个“许可”。如果许可可用，线程可以继续执行；如果许可不可用，线程将被阻塞，直到有许可被释放。

![](img/6e1a169777f0d6b180a55e31d58f0abc_5.png)

以下是Semaphore的两个核心方法：

*   `acquire()`: 这是一个阻塞方法。它的作用是获取一个许可。如果当前许可数大于0，则获取成功，许可数减1；如果许可数为0，则线程会等待，直到其他线程释放许可。
*   `release()`: 它的作用是释放一个许可。调用后，Semaphore的许可数会增加1，从而可能唤醒正在等待许可的其他线程。

一个典型的使用模式如下：

```java
Semaphore s = new Semaphore(1); // 初始许可数为1

try {
    s.acquire(); // 获取许可，许可数变为0
    // ... 执行需要同步的代码块
} finally {
    s.release(); // 释放许可，许可数变回1
}
```

## Semaphore的限流作用 🚧

理解了基本操作后，我们来看看Semaphore的主要应用场景。当 `permits` 设置为1时，它相当于一个互斥锁，同一时刻只允许一个线程执行。但当 `permits` 设置为大于1的数时，它就实现了“限流”功能。

例如，`new Semaphore(5)` 表示最多允许5个线程同时获取许可并执行。这非常适用于控制对有限资源（如数据库连接池、售票窗口）的并发访问。

```java
// 模拟5个售票窗口
Semaphore windows = new Semaphore(5);

// 有100个顾客线程试图买票
for (int i = 0; i < 100; i++) {
    new Thread(() -> {
        try {
            windows.acquire(); // 获取一个窗口（许可）
            // 模拟买票流程
            System.out.println(Thread.currentThread().getName() + " 正在买票...");
            Thread.sleep(1000);
        } catch (InterruptedException e) {
            e.printStackTrace();
        } finally {
            windows.release(); // 释放窗口（许可）
        }
    }).start();
}
```

## 与线程池的区别 🤔

初学者有时会混淆Semaphore和固定大小的线程池（`newFixedThreadPool`）。这里需要明确它们的区别：

*   **线程池（ThreadPool）**：管理的是线程本身的创建、复用和销毁。`newFixedThreadPool(2)` 意味着池中最多只有2个活跃的工作线程来处理提交的任务。
*   **Semaphore**：管理的是对某个资源或代码段的“并发访问许可”数量。它可以有100个线程，但通过 `Semaphore(2)` 控制，同一时刻最多只允许2个线程在执行受保护的代码段，其他线程在等待许可。

一个形象的比喻是：线程池是“工人数量”，而Semaphore是“工作台的数量”。你可以有很多工人（线程），但只有有限的工作台（许可）可供他们同时使用。

## 公平与非公平模式 ⚖️

在创建Semaphore时，可以传入第二个参数来指定其公平性。

```java
// 非公平模式（默认）
Semaphore unfair = new Semaphore(1);
// 公平模式
Semaphore fair = new Semaphore(1, true);
```

*   **非公平模式**：当有许可被释放时，系统可能会允许任何一个正在等待的线程获取它，不严格遵循先来后到的顺序。这可能导致“插队”现象，但吞吐量通常更高。
*   **公平模式**：严格按照线程调用 `acquire()` 的先后顺序来分配许可，遵循先来先服务（FIFO）的原则。这避免了线程饥饿，但可能降低整体性能。

## 技术原理简述（AQS）🔧

最后，我们简单了解一下其背后的原理。Java中许多同步工具，如ReentrantLock、CountDownLatch以及本节讲的Semaphore，其内部实现都基于同一个强大的框架——**AbstractQueuedSynchronizer (AQS)**。

AQS内部维护了一个FIFO（先进先出）的线程等待队列。当线程调用 `acquire()` 无法立即获取许可时，它会被构造成一个节点并加入这个队列等待。当持有许可的线程调用 `release()` 时，AQS会按照一定策略（公平或非公平）从队列中唤醒等待的线程。正是通过AQS，Semaphore才实现了高效的线程阻塞与唤醒机制。

![](img/6e1a169777f0d6b180a55e31d58f0abc_7.png)

本节课中我们一起学习了Semaphore信号量。我们掌握了它的核心概念，即通过 `acquire()` 和 `release()` 方法来控制对共享资源的并发访问许可数量。我们明确了其主要用途是实现“限流”，并理解了它与线程池的根本区别。此外，我们还了解了公平与非公平两种模式的选择，以及其底层依赖于AQS框架实现队列管理。掌握Semaphore能帮助你在多线程编程中更精细地控制并发流程。