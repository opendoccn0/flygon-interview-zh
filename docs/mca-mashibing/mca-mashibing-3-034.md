# 034：LongAdder 🔢

![](img/c10a0ef9c5bb66130b1f7a78c18ef634_1.png)

在本节课中，我们将要学习 `AtomicLong`、`synchronized` 锁以及 `LongAdder` 这三种在多线程环境下进行计数递增操作的方法。我们将通过一个简单的性能对比测试，来理解它们各自的原理和适用场景，并重点探讨为什么 `LongAdder` 在高并发场景下性能更优。

![](img/c10a0ef9c5bb66130b1f7a78c18ef634_3.png)

---

![](img/c10a0ef9c5bb66130b1f7a78c18ef634_5.png)

![](img/c10a0ef9c5bb66130b1f7a78c18ef634_7.png)

## 原子操作与锁的回顾

![](img/c10a0ef9c5bb66130b1f7a78c18ef634_9.png)

![](img/c10a0ef9c5bb66130b1f7a78c18ef634_11.png)

![](img/c10a0ef9c5bb66130b1f7a78c18ef634_13.png)

上一节我们介绍了 `synchronized`、`volatile` 和 `Atomic` 类的基本概念。本节中我们来看看 `AtomicLong` 的具体应用。

![](img/c10a0ef9c5bb66130b1f7a78c18ef634_15.png)

![](img/c10a0ef9c5bb66130b1f7a78c18ef634_17.png)

在多线程环境下，对一个变量进行递增操作（如 `count++`）不是原子操作，如果不加锁，会导致数据不一致的问题。传统的做法是使用 `synchronized` 关键字进行加锁。

```java
synchronized(lock) {
    count++;
}
```

![](img/c10a0ef9c5bb66130b1f7a78c18ef634_19.png)

然而，`AtomicLong` 类提供了无锁的原子递增操作。其内部通过 **CAS（Compare And Swap）** 操作实现，无需显式加锁。

![](img/c10a0ef9c5bb66130b1f7a78c18ef634_21.png)

![](img/c10a0ef9c5bb66130b1f7a78c18ef634_23.png)

```java
AtomicLong count = new AtomicLong(0);
count.incrementAndGet(); // 原子性的 count++
```

![](img/c10a0ef9c5bb66130b1f7a78c18ef634_25.png)

![](img/c10a0ef9c5bb66130b1f7a78c18ef634_27.png)

![](img/c10a0ef9c5bb66130b1f7a78c18ef634_29.png)

CAS 操作的原理是：在更新值时，先比较当前值是否与预期值相同，如果相同则更新为新值。这个操作由 CPU 指令保证其原子性，因此效率比传统的加锁操作更高。

![](img/c10a0ef9c5bb66130b1f7a78c18ef634_31.png)

---

## 性能对比测试

![](img/c10a0ef9c5bb66130b1f7a78c18ef634_33.png)

![](img/c10a0ef9c5bb66130b1f7a78c18ef634_35.png)

为了直观比较不同方式的效率，我们设计一个测试程序。以下是测试的核心思路：

我们创建 1000 个线程，每个线程对一个计数器进行 100,000 次递增操作。分别使用以下三种方式实现：
1.  **`AtomicLong`**
2.  **`synchronized` 锁**
3.  **`LongAdder`**

![](img/c10a0ef9c5bb66130b1f7a78c18ef634_37.png)

以下是测试代码的结构概要：

![](img/c10a0ef9c5bb66130b1f7a78c18ef634_39.png)

![](img/c10a0ef9c5bb66130b1f7a78c18ef634_41.png)

```java
// 1. 使用 AtomicLong
AtomicLong count1 = new AtomicLong(0);
// 启动1000个线程，每个线程执行 count1.incrementAndGet() 10万次

![](img/c10a0ef9c5bb66130b1f7a78c18ef634_43.png)

![](img/c10a0ef9c5bb66130b1f7a78c18ef634_45.png)

// 2. 使用 synchronized
long count2 = 0;
Object lock = new Object();
// 启动1000个线程，每个线程在 synchronized(lock) 块内执行 count2++ 10万次

![](img/c10a0ef9c5bb66130b1f7a78c18ef634_47.png)

// 3. 使用 LongAdder
LongAdder count3 = new LongAdder();
// 启动1000个线程，每个线程执行 count3.increment() 10万次

![](img/c10a0ef9c5bb66130b1f7a78c18ef634_49.png)

// 分别记录并打印三种方式的执行时间
```

![](img/c10a0ef9c5bb66130b1f7a78c18ef634_51.png)

![](img/c10a0ef9c5bb66130b1f7a78c18ef634_53.png)

运行该测试程序，我们可能会得到一组类似下面的结果（具体时间因机器性能而异）：
*   `AtomicLong`: 约 2.3 秒
*   `synchronized`: 约 3.5 秒
*   `LongAdder`: 约 1.2 秒

![](img/c10a0ef9c5bb66130b1f7a78c18ef634_55.png)

从这组数据可以看出，在此高并发测试场景下，`LongAdder` 的效率最高，`AtomicLong` 次之，`synchronized` 最低。

![](img/c10a0ef9c5bb66130b1f7a78c18ef634_57.png)

![](img/c10a0ef9c5bb66130b1f7a78c18ef634_59.png)

> **注意**：这个测试比较粗糙，线程数、循环次数都会影响结果。在实际低并发场景下，`LongAdder` 的优势可能不明显，甚至没有优势。专业性能测试应使用 JMH 等工具。

![](img/c10a0ef9c5bb66130b1f7a78c18ef634_61.png)

![](img/c10a0ef9c5bb66130b1f7a78c18ef634_62.png)

---

![](img/c10a0ef9c5bb66130b1f7a78c18ef634_64.png)

## LongAdder 高性能原理分析

![](img/c10a0ef9c5bb66130b1f7a78c18ef634_66.png)

上一节我们通过测试看到了性能差异，本节中我们来分析 `LongAdder` 性能更高的原因。

![](img/c10a0ef9c5bb66130b1f7a78c18ef634_68.png)

![](img/c10a0ef9c5bb66130b1f7a78c18ef634_70.png)

**为什么 `AtomicLong` 比 `synchronized` 快？**
因为 `AtomicLong` 使用了无锁的 CAS 操作，避免了 `synchronized` 可能引发的操作系统级重量级锁的申请和上下文切换，因此在竞争不极端激烈时，效率更高。

![](img/c10a0ef9c5bb66130b1f7a78c18ef634_72.png)

**为什么 `LongAdder` 比 `AtomicLong` 还快？**
关键在于 `LongAdder` 采用了 **分段累加** 的思想，这类似于一种“分段锁”的优化。

其核心原理如下：
1.  `LongAdder` 内部维护了一个 **基准值（base）** 和一个 **单元格数组（cells）**。
2.  当并发线程不多、没有竞争时，它直接通过 CAS 操作更新 `base` 值，类似于 `AtomicLong`。
3.  当竞争激烈时（即多个线程同时尝试 CAS 更新 `base` 失败），它会初始化或使用 `cells` 数组。系统会将不同线程的增量操作，**分散到数组的不同元素（cell）** 上。
4.  例如，有 1000 个线程，`cells` 数组长度为 4，那么系统可能会将线程大致分配到 4 个 cell 上（每个约 250 个线程）。每个线程只对自己被分配到的 cell 进行 CAS 递增。
5.  最后，当需要获取当前总值时，`LongAdder` 将 `base` 值与所有 `cell` 中的值求和即可。

**公式表示最终结果：**
`最终结果 = base + ∑cells[i]`

![](img/c10a0ef9c5bb66130b1f7a78c18ef634_74.png)

通过这种分散热点的设计，将单一变量的竞争压力分散到多个变量上，从而在高并发写多读少的场景下，显著减少了 CAS 操作失败的重试次数，提高了吞吐量。`LongAccumulator` 是 `LongAdder` 的更通用形式，提供了自定义累加函数的能力，但使用相对较少。

---

## 总结

本节课中我们一起学习了三种实现高并发计数的方法：
1.  **`synchronized`**：通过加锁保证安全，但在高并发下性能开销较大。
2.  **`AtomicLong`**：基于 CAS 实现无锁原子操作，在多数并发场景下优于 `synchronized`。
3.  **`LongAdder`**：采用分段累加思想，将竞争分散，在超高并发（特别是写多读少）的场景下，性能显著优于 `AtomicLong`。

在实际开发中，需要根据具体的并发强度（线程数、操作频率）和读写比例来选择合适的工具。对于简单的低并发计数，`AtomicLong` 可能就够了；对于像秒杀系统计数器这类超高并发场景，`LongAdder` 通常是更好的选择。