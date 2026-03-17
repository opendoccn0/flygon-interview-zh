# 037：CyclicBarrier 🚧

在本节课中，我们将要学习一个名为 **CyclicBarrier** 的同步工具。它就像一个可重复使用的栅栏或发令枪，用于协调多个线程，让它们在某个点集合，然后一起继续执行。

## 概述

**CyclicBarrier** 的核心思想是“人满发车”。它允许一组线程互相等待，直到所有线程都到达一个公共的屏障点（barrier point）后，才能继续执行后续操作。这个屏障在释放等待线程后可以**循环**使用，因此得名 Cyclic（循环的）Barrier（栅栏）。

![](img/06f18cd68592e60285c6fce23180ae98_1.png)

![](img/06f18cd68592e60285c6fce23180ae98_3.png)

## 核心概念与创建方式

![](img/06f18cd68592e60285c6fce23180ae98_5.png)

CyclicBarrier 的创建主要涉及两个参数：
*   **parties**：需要等待的线程数量。
*   **barrierAction**（可选）：一个 `Runnable` 任务，当所有线程都到达屏障时，会由**最后一个到达的线程**执行此任务。

以下是几种常见的创建方式：

**1. 仅指定线程数量**
这种方式在屏障被打破后，不执行任何特定操作。
```java
CyclicBarrier barrier = new CyclicBarrier(20);
```

![](img/06f18cd68592e60285c6fce23180ae98_7.png)

**2. 指定线程数量及屏障动作**
这种方式允许我们定义一个任务（如打印日志），在所有线程就绪后执行。
```java
CyclicBarrier barrier = new CyclicBarrier(20, new Runnable() {
    @Override
    public void run() {
        System.out.println("满人，发车！");
    }
});
```

![](img/06f18cd68592e60285c6fce23180ae98_9.png)

**3. 使用Lambda表达式简化写法**
这是第二种方式的简洁写法，功能完全相同。
```java
CyclicBarrier barrier = new CyclicBarrier(20, () -> System.out.println("满人，发车！"));
```

![](img/06f18cd68592e60285c6fce23180ae98_11.png)

## 基本使用示例

上一节我们介绍了如何创建 CyclicBarrier，本节中我们来看看它的基本使用方法。线程通过调用 `await()` 方法在屏障处等待。

以下是一个简单的示例，创建了100个线程，但屏障设定为每20个线程“发车”一次。

```java
public class TestCyclicBarrier {
    public static void main(String[] args) {
        // 创建CyclicBarrier，设定20个线程为一组，并定义屏障动作
        CyclicBarrier barrier = new CyclicBarrier(20, () -> System.out.println("满人，发车！"));

        for (int i = 0; i < 100; i++) {
            new Thread(() -> {
                try {
                    // 线程在此处等待，直到凑满20个
                    barrier.await();
                } catch (Exception e) {
                    e.printStackTrace();
                }
            }).start();
        }
    }
}
```
运行上述代码，控制台会分批打印“满人，发车！”，直观地展示了线程分批通过屏障的过程。

## 与CountDownLatch的区别

![](img/06f18cd68592e60285c6fce23180ae98_13.png)

初学者有时会混淆 CyclicBarrier 和 CountDownLatch。虽然它们都用于线程协调，但核心机制不同。

*   **CountDownLatch**：像一个倒计数器。一个或多个线程等待其他线程完成一组操作。计数器**减到0**时，等待的线程被唤醒。计数器**不可重置**。
*   **CyclicBarrier**：像一个集合点。一组线程**互相等待**，直到所有线程都到达屏障点，然后一起继续执行。屏障**可以循环使用**。

关键区别在于，CountDownLatch 的 `countDown()` 可以在任何线程中调用任意次数，直到归零；而 CyclicBarrier 的 `await()` 必须在每个参与线程中调用，且调用次数必须达到预设的 `parties` 数量屏障才会放开。

## 典型应用场景

那么，CyclicBarrier 适用于哪些实际场景呢？一个经典的场景是**并行任务分阶段执行**。

想象一个复杂计算任务，需要分别从数据库、网络API和本地文件系统中获取数据。顺序执行效率低下。

我们可以这样做：
1.  创建三个线程分别执行这三项IO操作。
2.  使用一个 `parties=3` 的 CyclicBarrier 让这三个线程互相等待。
3.  当三个线程都完成数据获取（都调用了 `await()`）后，屏障打开。
4.  此时，可以启动另一个线程（或由屏障动作执行）来汇总和处理这三部分数据。

这种方式充分利用了并发能力，并确保了数据完整性——必须所有部分都准备好，才能进行下一步的整合计算。

## 总结

本节课中我们一起学习了 **CyclicBarrier** 这个重要的同步工具。
我们首先了解了它的“循环栅栏”核心概念，然后学习了其**创建方法**和基本的 `await()` **使用方式**。
接着，我们辨析了它和 **CountDownLatch** 的关键区别：前者是多个线程互相等待后共同继续，且可循环；后者是等待事件计数归零。
最后，我们探讨了它的一个典型**应用场景**——协调多个并行子任务，在它们全部完成后才进入下一个处理阶段。
掌握 CyclicBarrier 能帮助你在多线程编程中更优雅地解决复杂的线程协同问题。