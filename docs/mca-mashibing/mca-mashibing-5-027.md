# 027：CountDownLatch与线程交替输出问题 🧵

![](img/b3d3785518a6e2cbdfa842759793b8ae_1.png)

![](img/b3d3785518a6e2cbdfa842759793b8ae_3.png)

![](img/b3d3785518a6e2cbdfa842759793b8ae_5.png)

![](img/b3d3785518a6e2cbdfa842759793b8ae_7.png)

![](img/b3d3785518a6e2cbdfa842759793b8ae_9.png)

![](img/b3d3785518a6e2cbdfa842759793b8ae_11.png)

![](img/b3d3785518a6e2cbdfa842759793b8ae_13.png)

在本节课中，我们将要学习一个常用的同步工具——CountDownLatch（门栓），并通过一道经典的线程交替输出面试题，来实践多种线程同步的方法。我们将从最简单的`LockSupport`讲起，逐步深入到`synchronized`与`wait/notify`的用法。

![](img/b3d3785518a6e2cbdfa842759793b8ae_15.png)

![](img/b3d3785518a6e2cbdfa842759793b8ae_17.png)

![](img/b3d3785518a6e2cbdfa842759793b8ae_19.png)

![](img/b3d3785518a6e2cbdfa842759793b8ae_21.png)

## CountDownLatch简介 🚪

![](img/b3d3785518a6e2cbdfa842759793b8ae_23.png)

![](img/b3d3785518a6e2cbdfa842759793b8ae_25.png)

![](img/b3d3785518a6e2cbdfa842759793b8ae_27.png)

![](img/b3d3785518a6e2cbdfa842759793b8ae_29.png)

![](img/b3d3785518a6e2cbdfa842759793b8ae_31.png)

CountDownLatch，常被称为门栓。它的核心概念是一个**计数器**。你可以将其想象为一个初始值为N的门栓，每当一个线程完成任务，就调用`countDown()`方法，计数器减一。当计数器减到零时，所有在`await()`方法上等待的线程就会被释放，可以继续执行。

![](img/b3d3785518a6e2cbdfa842759793b8ae_33.png)

![](img/b3d3785518a6e2cbdfa842759793b8ae_35.png)

![](img/b3d3785518a6e2cbdfa842759793b8ae_37.png)

![](img/b3d3785518a6e2cbdfa842759793b8ae_39.png)

![](img/b3d3785518a6e2cbdfa842759793b8ae_41.png)

![](img/b3d3785518a6e2cbdfa842759793b8ae_43.png)

**核心概念公式**：
```
初始计数器 count = N
线程调用 countDown() -> count--
当 count == 0 时，所有等待线程被唤醒
```

![](img/b3d3785518a6e2cbdfa842759793b8ae_45.png)

![](img/b3d3785518a6e2cbdfa842759793b8ae_47.png)

![](img/b3d3785518a6e2cbdfa842759793b8ae_49.png)

![](img/b3d3785518a6e2cbdfa842759793b8ae_51.png)

![](img/b3d3785518a6e2cbdfa842759793b8ae_53.png)

![](img/b3d3785518a6e2cbdfa842759793b8ae_55.png)

## 线程交替输出问题 🎯

![](img/b3d3785518a6e2cbdfa842759793b8ae_57.png)

![](img/b3d3785518a6e2cbdfa842759793b8ae_59.png)

![](img/b3d3785518a6e2cbdfa842759793b8ae_61.png)

![](img/b3d3785518a6e2cbdfa842759793b8ae_63.png)

![](img/b3d3785518a6e2cbdfa842759793b8ae_65.png)

![](img/b3d3785518a6e2cbdfa842759793b8ae_67.png)

上一节我们介绍了CountDownLatch的基本概念，本节中我们来看看如何用它（以及其他工具）解决一个具体问题。

![](img/b3d3785518a6e2cbdfa842759793b8ae_69.png)

![](img/b3d3785518a6e2cbdfa842759793b8ae_71.png)

![](img/b3d3785518a6e2cbdfa842759793b8ae_73.png)

![](img/b3d3785518a6e2cbdfa842759793b8ae_75.png)

![](img/b3d3785518a6e2cbdfa842759793b8ae_77.png)

![](img/b3d3785518a6e2cbdfa842759793b8ae_79.png)

![](img/b3d3785518a6e2cbdfa842759793b8ae_81.png)

这是一道经典的面试题：两个线程，一个负责顺序输出数字（1-26），另一个负责顺序输出字母（A-Z）。要求两个线程**交替执行**，输出结果为：A1B2C3D4E5...Z26。

![](img/b3d3785518a6e2cbdfa842759793b8ae_83.png)

![](img/b3d3785518a6e2cbdfa842759793b8ae_85.png)

![](img/b3d3785518a6e2cbdfa842759793b8ae_87.png)

![](img/b3d3785518a6e2cbdfa842759793b8ae_89.png)

![](img/b3d3785518a6e2cbdfa842759793b8ae_91.png)

如果不做任何同步控制，两个线程的输出将会是乱序的。我们的目标就是实现精确的交替控制。

![](img/b3d3785518a6e2cbdfa842759793b8ae_93.png)

![](img/b3d3785518a6e2cbdfa842759793b8ae_95.png)

![](img/b3d3785518a6e2cbdfa842759793b8ae_97.png)

![](img/b3d3785518a6e2cbdfa842759793b8ae_99.png)

![](img/b3d3785518a6e2cbdfa842759793b8ae_101.png)

![](img/b3d3785518a6e2cbdfa842759793b8ae_103.png)

## 解决方案一：LockSupport 🛑

![](img/b3d3785518a6e2cbdfa842759793b8ae_105.png)

![](img/b3d3785518a6e2cbdfa842759793b8ae_107.png)

![](img/b3d3785518a6e2cbdfa842759793b8ae_109.png)

![](img/b3d3785518a6e2cbdfa842759793b8ae_111.png)

![](img/b3d3785518a6e2cbdfa842759793b8ae_113.png)

`LockSupport`类提供了线程阻塞（`park`）和唤醒（`unpark`）的原语操作，它是解决此问题最简洁的方法之一。

![](img/b3d3785518a6e2cbdfa842759793b8ae_115.png)

![](img/b3d3785518a6e2cbdfa842759793b8ae_117.png)

![](img/b3d3785518a6e2cbdfa842759793b8ae_119.png)

![](img/b3d3785518a6e2cbdfa842759793b8ae_121.png)

![](img/b3d3785518a6e2cbdfa842759793b8ae_123.png)

以下是其核心思路的代码描述：

![](img/b3d3785518a6e2cbdfa842759793b8ae_125.png)

![](img/b3d3785518a6e2cbdfa842759793b8ae_127.png)

![](img/b3d3785518a6e2cbdfa842759793b8ae_129.png)

![](img/b3d3785518a6e2cbdfa842759793b8ae_131.png)

```java
// 线程T1（输出数字）
Thread t1 = new Thread(() -> {
    for (int i : 数字数组) {
        LockSupport.park(); // 先暂停自己
        System.out.print(i);
        LockSupport.unpark(t2); // 唤醒线程T2
    }
});

![](img/b3d3785518a6e2cbdfa842759793b8ae_133.png)

![](img/b3d3785518a6e2cbdfa842759793b8ae_135.png)

![](img/b3d3785518a6e2cbdfa842759793b8ae_137.png)

![](img/b3d3785518a6e2cbdfa842759793b8ae_139.png)

![](img/b3d3785518a6e2cbdfa842759793b8ae_141.png)

// 线程T2（输出字母）
Thread t2 = new Thread(() -> {
    for (char c : 字母数组) {
        System.out.print(c);
        LockSupport.unpark(t1); // 唤醒线程T1
        LockSupport.park(); // 然后暂停自己
    }
});

![](img/b3d3785518a6e2cbdfa842759793b8ae_143.png)

![](img/b3d3785518a6e2cbdfa842759793b8ae_145.png)

![](img/b3d3785518a6e2cbdfa842759793b8ae_147.png)

t1.start();
t2.start();
```

![](img/b3d3785518a6e2cbdfa842759793b8ae_149.png)

![](img/b3d3785518a6e2cbdfa842759793b8ae_151.png)

![](img/b3d3785518a6e2cbdfa842759793b8ae_153.png)

**关键点与潜在问题**：
*   一个线程（如T1）先`park`自己，确保执行顺序。
*   另一个线程（T2）执行后，唤醒T1，然后自己`park`。
*   这里存在一个隐蔽问题：如果`unpark`调用发生在目标线程调用`park`**之前**，那么后续的`park`调用将不会阻塞。`LockSupport`的设计允许这种“许可”机制，这在此场景下恰好能保证流程正确，但需要理解这一特性。

![](img/b3d3785518a6e2cbdfa842759793b8ae_155.png)

## 解决方案二：synchronized + wait/notify 🔐

![](img/b3d3785518a6e2cbdfa842759793b8ae_157.png)

![](img/b3d3785518a6e2cbdfa842759793b8ae_159.png)

![](img/b3d3785518a6e2cbdfa842759793b8ae_161.png)

![](img/b3d3785518a6e2cbdfa842759793b8ae_163.png)

`synchronized`配合`wait`和`notify`是更传统的线程同步方式。下面我们来看看如何用它们解决交替输出问题。

![](img/b3d3785518a6e2cbdfa842759793b8ae_165.png)

![](img/b3d3785518a6e2cbdfa842759793b8ae_167.png)

![](img/b3d3785518a6e2cbdfa842759793b8ae_169.png)

![](img/b3d3785518a6e2cbdfa842759793b8ae_171.png)

![](img/b3d3785518a6e2cbdfa842759793b8ae_173.png)

核心思路是：两个线程竞争同一把锁。持有锁的线程打印内容，然后通知（`notify`）等待队列中的另一个线程，接着自己释放锁并进入等待（`wait`）。

![](img/b3d3785518a6e2cbdfa842759793b8ae_175.png)

![](img/b3d3785518a6e2cbdfa842759793b8ae_176.png)

![](img/b3d3785518a6e2cbdfa842759793b8ae_178.png)

![](img/b3d3785518a6e2cbdfa842759793b8ae_180.png)

![](img/b3d3785518a6e2cbdfa842759793b8ae_182.png)

![](img/b3d3785518a6e2cbdfa842759793b8ae_184.png)

以下是算法步骤：

![](img/b3d3785518a6e2cbdfa842759793b8ae_186.png)

![](img/b3d3785518a6e2cbdfa842759793b8ae_188.png)

![](img/b3d3785518a6e2cbdfa842759793b8ae_189.png)

![](img/b3d3785518a6e2cbdfa842759793b8ae_191.png)

![](img/b3d3785518a6e2cbdfa842759793b8ae_193.png)

![](img/b3d3785518a6e2cbdfa842759793b8ae_195.png)

1.  线程T1获得锁，打印数字1。
2.  T1调用`notify()`尝试唤醒可能正在等待的T2。
3.  T1调用`wait()`释放锁并进入等待状态。
4.  线程T2获得锁，打印字母A。
5.  T2调用`notify()`尝试唤醒T1。
6.  T2调用`wait()`释放锁并进入等待状态。
7.  循环上述步骤，直到所有内容打印完毕。

![](img/b3d3785518a6e2cbdfa842759793b8ae_197.png)

![](img/b3d3785518a6e2cbdfa842759793b8ae_199.png)

![](img/b3d3785518a6e2cbdfa842759793b8ae_201.png)

![](img/b3d3785518a6e2cbdfa842759793b8ae_203.png)

![](img/b3d3785518a6e2cbdfa842759793b8ae_205.png)

**代码实现注意事项**：
*   `wait()`和`notify()`必须在`synchronized`同步块内部调用。
*   **调用顺序至关重要**：必须先`notify()`其他线程，再自己`wait()`。如果顺序颠倒，自己先进入等待，则无法再去唤醒别人，会导致程序死锁。
*   **循环结束后的处理**：当某个线程打印完所有内容退出循环后，必须再调用一次`notify()`。这是因为最后一个执行`wait()`的线程将永远无人唤醒，导致程序无法正常结束。

![](img/b3d3785518a6e2cbdfa842759793b8ae_207.png)

![](img/b3d3785518a6e2cbdfa842759793b8ae_209.png)

![](img/b3d3785518a6e2cbdfa842759793b8ae_210.png)

![](img/b3d3785518a6e2cbdfa842759793b8ae_212.png)

![](img/b3d3785518a6e2cbdfa842759793b8ae_214.png)

```java
// 伪代码结构示例
synchronized(lockObject) {
    while(有内容要打印) {
        // 打印内容
        System.out.print(content);
        // 唤醒另一个线程
        lockObject.notify();
        // 自己等待（释放锁）
        lockObject.wait();
    }
    // 循环结束后，确保唤醒最后一个等待的线程，让程序结束
    lockObject.notify();
}
```

![](img/b3d3785518a6e2cbdfa842759793b8ae_216.png)

## 总结 📝

![](img/b3d3785518a6e2cbdfa842759793b8ae_218.png)

![](img/b3d3785518a6e2cbdfa842759793b8ae_220.png)

![](img/b3d3785518a6e2cbdfa842759793b8ae_221.png)

![](img/b3d3785518a6e2cbdfa842759793b8ae_223.png)

![](img/b3d3785518a6e2cbdfa842759793b8ae_225.png)

本节课中我们一起学习了CountDownLatch的基本概念，并深入探讨了“线程交替输出”这一经典问题的多种解法。

![](img/b3d3785518a6e2cbdfa842759793b8ae_227.png)

![](img/b3d3785518a6e2cbdfa842759793b8ae_229.png)

![](img/b3d3785518a6e2cbdfa842759793b8ae_231.png)

![](img/b3d3785518a6e2cbdfa842759793b8ae_233.png)

![](img/b3d3785518a6e2cbdfa842759793b8ae_235.png)

![](img/b3d3785518a6e2cbdfa842759793b8ae_237.png)

我们重点分析了两种方案：
1.  **使用`LockSupport`**：方法简洁，利用了`park`/`unpark`的“许可”机制，但需要理解其先`unpark`后`park`不阻塞的特性。
2.  **使用`synchronized` + `wait`/`notify`**：这是经典的线程协作模型。关键在于掌握`wait`与`notify`的调用顺序，以及循环结束后对遗留等待线程的唤醒处理，否则会导致程序无法终止。

![](img/b3d3785518a6e2cbdfa842759793b8ae_239.png)

![](img/b3d3785518a6e2cbdfa842759793b8ae_241.png)

![](img/b3d3785518a6e2cbdfa842759793b8ae_243.png)

理解这些不同的同步机制及其细微差别，对于编写正确、高效的并发程序至关重要。