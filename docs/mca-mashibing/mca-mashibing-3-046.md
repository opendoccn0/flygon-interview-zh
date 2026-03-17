# 046：面试题一(3)_CountDownLatch

在本节课中，我们将要学习如何使用 `CountDownLatch`（门栓）来解决一个特定的多线程同步问题。我们将分析一个简单的场景，并探讨不同实现方式的优缺点，最终理解如何正确使用同步工具来确保线程执行的顺序。

## 问题描述与分析

上一节我们介绍了基本的线程同步概念，本节中我们来看看一个具体的面试题。题目要求：有两个线程 T1 和 T2。T1 负责向一个集合中添加元素，当集合大小等于 5 时，需要通知 T2 线程执行并打印“T2 结束”，并且要求 T2 的打印必须紧跟在 T1 打印出“size = 5”之后。

一个直观的想法是使用 `CountDownLatch`。它的核心概念是：一个计数器初始值为 N，调用 `await()` 的线程会等待，直到计数器的值通过 `countDown()` 方法减到 0。

**核心代码公式**：
```
CountDownLatch latch = new CountDownLatch(1);
// 线程A
latch.await(); // 等待计数器变为0
// 线程B
latch.countDown(); // 计数器减1，变为0后唤醒等待的线程
```

## 初始方案与缺陷

以下是使用单个 `CountDownLatch` 的初始实现思路。

```java
// 伪代码示意
CountDownLatch latch = new CountDownLatch(1);
// 线程T2
if(size != 5) {
    latch.await();
}
print("T2结束");
// 线程T1
while(true) {
    list.add(i);
    if(list.size() == 5) {
        latch.countDown();
    }
    print("size = " + list.size());
}
```

这个写法可以运行，但存在一个潜在问题。当 T1 线程的 `size` 等于 5 并调用 `latch.countDown()` 打开门栓后，T1 会立即继续执行，可能很快打印出 `size = 6`、`size = 7`。而此时，T2 线程才被唤醒并开始打印“T2 结束”。这就导致了“T2 结束”的打印可能出现在 `size = 6` 甚至更后面，不符合题目“必须紧跟在 size = 5 之后”的要求。

## 解决方案：使用两只“门栓”

为了解决上述问题，我们需要确保 T1 在通知 T2 后，自己暂停执行，等待 T2 打印完成。这需要两个 `CountDownLatch` 来实现双向通知。

![](img/52d5ce1cfc8807f461c949f68f9a3b26_1.png)

![](img/52d5ce1cfc8807f461c949f68f9a3b26_3.png)

**核心思路**：
1.  `Latch1` 用于让 T2 等待 T1 发出 `size = 5` 的信号。
2.  `Latch2` 用于让 T1 等待 T2 打印完成的信号。

![](img/52d5ce1cfc8807f461c949f68f9a3b26_5.png)

以下是实现步骤的逻辑描述。

```java
// 伪代码示意
CountDownLatch latch1 = new CountDownLatch(1); // T2 等待此门栓
CountDownLatch latch2 = new CountDownLatch(1); // T1 等待此门栓

// 线程T2
latch1.await();        // 等待 T1 发出 size=5 的信号
print("T2结束");
latch2.countDown();    // 通知 T1 可以继续了

// 线程T1
while(true) {
    list.add(i);
    if(list.size() == 5) {
        latch1.countDown(); // 通知 T2 开始执行
        latch2.await();     // 等待 T2 执行完毕
    }
    print("size = " + list.size());
}
```

## 使用 LockSupport 的替代方案

除了 `CountDownLatch`，我们也可以使用 `LockSupport` 工具类。它的核心方法是 `park()`（阻塞当前线程）和 `unpark(Thread t)`（唤醒指定线程）。

**核心代码公式**：
```
LockSupport.park(); // 阻塞当前线程
LockSupport.unpark(targetThread); // 唤醒目标线程
```

以下是使用 `LockSupport` 的实现思路。

```java
// 伪代码示意
Thread t1, t2; // 需要先声明线程引用

// 线程T2
LockSupport.park(); // 上来先把自己阻塞
print("T2结束");
LockSupport.unpark(t1); // 唤醒 T1

// 线程T1
while(true) {
    list.add(i);
    if(list.size() == 5) {
        LockSupport.unpark(t2); // 唤醒 T2
        LockSupport.park();     // 阻塞自己，等待 T2 完成
    }
    print("size = " + list.size());
}
```

这个方案同样有效。请注意，线程对象 `t1` 和 `t2` 需要在外部定义，以便在 lambda 表达式内部可以访问（必须是 effectively final）。T2 线程无需判断 `size`，直接调用 `park()` 等待即可，因为 T1 会在恰当时机将其唤醒。

## 总结

![](img/52d5ce1cfc8807f461c949f68f9a3b26_7.png)

本节课中我们一起学习了如何解决一个线程顺序执行的同步问题。我们首先分析了使用单个 `CountDownLatch` 可能带来的执行顺序错乱问题，进而引入了使用两个 `CountDownLatch` 实现双向等待的解决方案。同时，我们也探讨了使用 `LockSupport` 作为另一种更灵活的同步工具。关键点在于，当需要精确控制多个线程的执行时序时，单向通知往往不够，需要考虑双向或更复杂的同步机制。