# 023：JUC五花八门的新锁 🔐

![](img/080d8048e1787df688be36e4edb03f82_1.png)

![](img/080d8048e1787df688be36e4edb03f82_3.png)

![](img/080d8048e1787df688be36e4edb03f82_5.png)

![](img/080d8048e1787df688be36e4edb03f82_7.png)

![](img/080d8048e1787df688be36e4edb03f82_9.png)

![](img/080d8048e1787df688be36e4edb03f82_11.png)

![](img/080d8048e1787df688be36e4edb03f82_13.png)

![](img/080d8048e1787df688be36e4edb03f82_15.png)

![](img/080d8048e1787df688be36e4edb03f82_17.png)

![](img/080d8048e1787df688be36e4edb03f82_19.png)

在本节课中，我们将要学习Java并发包（JUC）中提供的各种新型锁。这些锁在JDK 1.5之后被引入，用于弥补传统`synchronized`关键字的不足，提供了更灵活、更强大的线程同步机制。理解这些锁是掌握Java高并发编程的关键，也是面试中的重点考察内容。

![](img/080d8048e1787df688be36e4edb03f82_21.png)

![](img/080d8048e1787df688be36e4edb03f82_23.png)

![](img/080d8048e1787df688be36e4edb03f82_25.png)

![](img/080d8048e1787df688be36e4edb03f82_27.png)

![](img/080d8048e1787df688be36e4edb03f82_29.png)

## 什么是JUC与新锁

![](img/080d8048e1787df688be36e4edb03f82_31.png)

![](img/080d8048e1787df688be36e4edb03f82_33.png)

![](img/080d8048e1787df688be36e4edb03f82_35.png)

![](img/080d8048e1787df688be36e4edb03f82_37.png)

![](img/080d8048e1787df688be36e4edb03f82_39.png)

JUC是`java.util.concurrent`包的简称，它包含了大量用于并发编程的工具类。当我们进行线程同步时，传统的方法是使用`synchronized`关键字。然而，`synchronized`存在一些局限性和不够灵活的地方。为了应对更复杂的并发场景，JUC提供了多种新型的锁和同步器。

![](img/080d8048e1787df688be36e4edb03f82_41.png)

![](img/080d8048e1787df688be36e4edb03f82_43.png)

![](img/080d8048e1787df688be36e4edb03f82_45.png)

![](img/080d8048e1787df688be36e4edb03f82_46.png)

![](img/080d8048e1787df688be36e4edb03f82_48.png)

![](img/080d8048e1787df688be36e4edb03f82_50.png)

上一节我们介绍了JUC的基本概念，本节中我们来看看这些“五花八门”的新锁具体包括哪些。

![](img/080d8048e1787df688be36e4edb03f82_52.png)

![](img/080d8048e1787df688be36e4edb03f82_54.png)

![](img/080d8048e1787df688be36e4edb03f82_56.png)

![](img/080d8048e1787df688be36e4edb03f82_58.png)

## JUC中的主要新锁与同步器

![](img/080d8048e1787df688be36e4edb03f82_60.png)

![](img/080d8048e1787df688be36e4edb03f82_62.png)

![](img/080d8048e1787df688be36e4edb03f82_64.png)

![](img/080d8048e1787df688be36e4edb03f82_66.png)

![](img/080d8048e1787df688be36e4edb03f82_67.png)

![](img/080d8048e1787df688be36e4edb03f82_69.png)

以下是JUC包中提供的一些核心锁和同步工具：

![](img/080d8048e1787df688be36e4edb03f82_71.png)

![](img/080d8048e1787df688be36e4edb03f82_73.png)

![](img/080d8048e1787df688be36e4edb03f82_75.png)

![](img/080d8048e1787df688be36e4edb03f82_77.png)

![](img/080d8048e1787df688be36e4edb03f82_79.png)

![](img/080d8048e1787df688be36e4edb03f82_81.png)

*   **Atomic系列类**：提供原子操作，用于替代`synchronized`进行简单的变量更新。例如`AtomicInteger`、`AtomicLong`、`AtomicReference`等。
*   **ReentrantLock**：可重入锁，在功能上可以部分替代`synchronized`，但提供了更灵活的特性，如可中断、可设置超时、公平锁等。
*   **CountDownLatch**：门栓或倒计时锁。允许一个或多个线程等待其他线程完成操作。
*   **Semaphore**：信号量。用于控制同时访问特定资源的线程数量，实现限流。
*   **CyclicBarrier**：循环栅栏。让一组线程到达一个屏障时被阻塞，直到最后一个线程到达屏障才会全部继续执行。
*   **Phaser**：阶段同步器。功能更强大的、可重用的同步屏障。
*   **LockSupport**：用于替代传统的`wait()`和`notify()`方法，提供了更底层的线程阻塞和唤醒机制。
*   **Exchanger**：交换器。用于两个线程之间同步地交换数据。

![](img/080d8048e1787df688be36e4edb03f82_83.png)

![](img/080d8048e1787df688be36e4edb03f82_85.png)

![](img/080d8048e1787df688be36e4edb03f82_87.png)

![](img/080d8048e1787df688be36e4edb03f82_89.png)

![](img/080d8048e1787df688be36e4edb03f82_91.png)

除了JDK自带的这些工具，理解它们背后的实现原理同样重要。

![](img/080d8048e1787df688be36e4edb03f82_93.png)

![](img/080d8048e1787df688be36e4edb03f82_95.png)

![](img/080d8048e1787df688be36e4edb03f82_97.png)

![](img/080d8048e1787df688be36e4edb03f82_99.png)

![](img/080d8048e1787df688be36e4edb03f82_101.png)

## 新锁的核心实现原理

![](img/080d8048e1787df688be36e4edb03f82_103.png)

![](img/080d8048e1787df688be36e4edb03f82_105.png)

![](img/080d8048e1787df688be36e4edb03f82_107.png)

![](img/080d8048e1787df688be36e4edb03f82_109.png)

![](img/080d8048e1787df688be36e4edb03f82_111.png)

![](img/080d8048e1787df688be36e4edb03f82_113.png)

这些新型同步锁的实现主要基于两个核心概念：**CAS**和**AQS**。

![](img/080d8048e1787df688be36e4edb03f82_115.png)

![](img/080d8048e1787df688be36e4edb03f82_117.png)

![](img/080d8048e1787df688be36e4edb03f82_119.png)

![](img/080d8048e1787df688be36e4edb03f82_120.png)

*   **CAS**：全称是`Compare And Swap`（比较并交换）。它是一种乐观锁的实现方式，其核心思想是**在用户态（JVM层面）通过自旋尝试更新值，避免了操作系统内核态的频繁切换**。其操作可以用以下伪代码描述：
    ```java
    if (当前值 == 预期值) {
        将当前值更新为新值;
        return true;
    } else {
        return false;
    }
    ```
    Atomic系列类就是基于CAS操作实现的。

![](img/080d8048e1787df688be36e4edb03f82_122.png)

![](img/080d8048e1787df688be36e4edb03f82_124.png)

![](img/080d8048e1787df688be36e4edb03f82_126.png)

![](img/080d8048e1787df688be36e4edb03f82_128.png)

![](img/080d8048e1787df688be36e4edb03f82_130.png)

*   **AQS**：全称是`AbstractQueuedSynchronizer`（抽象队列同步器）。它是构建锁和其他同步组件的基础框架，采用了**模板方法（Template Method）设计模式**。你可以将AQS理解为一个**构建各种锁的“脚手架”或基础工具类**。`ReentrantLock`、`CountDownLatch`、`Semaphore`等锁的内部实现都重度依赖于AQS。通过继承AQS并实现其保护方法，开发者甚至可以自定义符合特定需求的锁。

![](img/080d8048e1787df688be36e4edb03f82_132.png)

![](img/080d8048e1787df688be36e4edb03f82_134.png)

![](img/080d8048e1787df688be36e4edb03f82_136.png)

![](img/080d8048e1787df688be36e4edb03f82_138.png)

![](img/080d8048e1787df688be36e4edb03f82_140.png)

掌握了CAS和AQS，你就能透彻理解大部分JUC锁的内部工作原理。

![](img/080d8048e1787df688be36e4edb03f82_142.png)

![](img/080d8048e1787df688be36e4edb03f82_144.png)

![](img/080d8048e1787df688be36e4edb03f82_146.png)

![](img/080d8048e1787df688be36e4edb03f82_148.png)

![](img/080d8048e1787df688be36e4edb03f82_150.png)

![](img/080d8048e1787df688be36e4edb03f82_152.png)

## 总结

![](img/080d8048e1787df688be36e4edb03f82_154.png)

![](img/080d8048e1787df688be36e4edb03f82_156.png)

![](img/080d8048e1787df688be36e4edb03f82_158.png)

![](img/080d8048e1787df688be36e4edb03f82_160.png)

本节课中我们一起学习了JUC并发包中提供的各种新型锁。我们从传统的`synchronized`的局限性出发，认识了包括Atomic系列、`ReentrantLock`、`CountDownLatch`、`Semaphore`等在内的多种同步工具。最后，我们探讨了这些强大工具背后的两大基石：**CAS乐观锁机制**和**AQS同步器框架**。理解这些内容，对于编写高效、健壮的高并发程序以及应对技术面试都至关重要。