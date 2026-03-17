# Java多线程与并发：P26：并发的本质与锁的本质 🧵

在本节课中，我们将深入探讨多线程并发的核心本质，以及锁在并发编程中扮演的角色。我们将从最基础的概念讲起，逐步分析锁的不同类型、工作原理及其适用场景，并最终引入`synchronized`关键字和CAS（比较并交换）机制。通过本课的学习，你将建立起对Java并发控制的基本认知框架。

## 锁的等待机制 🔄

上一节我们介绍了锁的基本概念，本节中我们来看看当锁被一个线程持有时，其他线程应如何处理。

不持有锁的线程通常有两种处理方式。

以下是两种主要的等待策略：

*   **自旋等待（盲等待）**：当一个线程（如“陈明”）发现锁被另一个线程（如“寒江雪”）持有时，它不会放弃CPU，而是通过一个循环（例如`while`循环）不断检查锁是否被释放。这就像在厕所门口“拎着裤子转圈”，直到里面的人出来。这种方式称为**自旋锁**或**轻量级锁**。
*   **等待队列**：当一个线程发现锁被持有时，它会主动放弃CPU，进入一个由操作系统管理的等待队列中休眠。直到锁被释放，再由操作系统唤醒队列中的某个线程来尝试获取锁。这种方式需要操作系统的介入调度，因此称为**重量级锁**。

## 轻量级锁 vs 重量级锁 ⚖️

![](img/8b213579d80a862c2a74858cf0959cf3_1.png)

![](img/8b213579d80a862c2a74858cf0959cf3_3.png)

![](img/8b213579d80a862c2a74858cf0959cf3_5.png)

我们比较了两种锁等待机制，现在我们来分析它们各自的优势和劣势。

![](img/8b213579d80a862c2a74858cf0959cf3_7.png)

![](img/8b213579d80a862c2a74858cf0959cf3_9.png)

轻量级锁（自旋锁）在用户空间（即应用程序层面）通过循环等待解决问题，无需操作系统内核介入。其优势在于，当线程持有锁的时间非常短、竞争不激烈时，等待线程只需自旋很少的几圈就能获得锁，避免了进入内核态和线程上下文切换的开销，效率很高。

![](img/8b213579d80a862c2a74858cf0959cf3_11.png)

然而，其劣势也很明显。如果锁竞争激烈（例如有上万个线程在自旋），每个线程的`while`循环都会持续消耗CPU时间片。CPU资源将大量浪费在线程切换和无效的循环检查上，导致系统效率急剧下降。

重量级锁将等待线程放入队列并挂起，线程在等待时不消耗CPU资源。因此，在锁竞争激烈或持有锁时间较长的场景下，重量级锁的效率反而可能更高。

**结论**：自旋锁（轻量级锁）的效率并不总是高于重量级锁。需要根据具体场景（竞争激烈程度、临界区代码执行时间）选择合适的锁实现。

## 走进 `synchronized` 关键字 🔐

理解了锁的基本类型后，我们正式来探讨Java中最基础的同步关键字——`synchronized`。

在JDK早期版本（如1.2）中，`synchronized`的实现直接对应操作系统的**重量级锁**。JVM线程与操作系统内核线程是1:1对应的，线程间的同步完全交由操作系统内核管理。这意味着每次加锁、解锁都需要从用户态切换到内核态，开销很大，导致早期`synchronized`效率低下。

后来，为了提升性能，JDK团队对`synchronized`进行了持续优化，引入了**锁升级**机制。现在的`synchronized`不再是单一的重量级锁，它会根据竞争情况，从偏向锁、轻量级锁（自旋）逐步升级到重量级锁。这个优化过程的核心目的，就是尽量避免直接进入开销大的内核态操作。

## 并发问题演示与 `synchronized` 解决方案 💻

为了理解锁的必要性，我们先看一个典型的并发问题。

以下是一个未同步的计数器程序：

```java
public class ProblemDemo {
    private static int m = 0;
    public static void main(String[] args) throws Exception {
        Thread[] threads = new Thread[100];
        CountDownLatch latch = new CountDownLatch(threads.length);
        
        for (int i = 0; i < threads.length; i++) {
            threads[i] = new Thread(() -> {
                for (int j = 0; j < 10000; j++) {
                    m++; // 非原子操作，存在并发问题
                }
                latch.countDown();
            });
        }
        
        for (Thread t : threads) t.start();
        latch.await();
        System.out.println(m); // 结果远小于 1000000
    }
}
```
`m++`操作并非原子操作（包含读、改、写三步），在多线程环境下会导致结果不正确。

使用`synchronized`可以解决此问题，确保同一时刻只有一个线程执行临界区代码：

```java
//... 省略相同部分
Object lock = new Object();
for (int i = 0; i < threads.length; i++) {
    threads[i] = new Thread(() -> {
        for (int j = 0; j < 10000; j++) {
            synchronized (lock) { // 对同一把锁进行同步
                m++;
            }
        }
        latch.countDown();
    });
}
//... 输出结果为 1000000
```

## CAS 与原子类 ⚛️

除了`synchronized`这种互斥锁，Java还提供了基于乐观锁的并发工具。本节我们来看看无锁编程的一个重要概念——CAS。

在`java.util.concurrent.atomic`包中，提供了一系列原子类，例如`AtomicInteger`。它们利用CAS操作来实现线程安全的更新，无需显式加锁。

使用`AtomicInteger`重写上面的计数器：

```java
public class SolutionDemo {
    private static AtomicInteger m = new AtomicInteger(0);
    public static void main(String[] args) throws Exception {
        Thread[] threads = new Thread[100];
        CountDownLatch latch = new CountDownLatch(threads.length);
        
        for (int i = 0; i < threads.length; i++) {
            threads[i] = new Thread(() -> {
                for (int j = 0; j < 10000; j++) {
                    m.incrementAndGet(); // 原子自增
                }
                latch.countDown();
            });
        }
        
        for (Thread t : threads) t.start();
        latch.await();
        System.out.println(m.get()); // 结果为 1000000
    }
}
```
`incrementAndGet()`方法内部使用了CAS操作。

**CAS（Compare And Swap）** 是自旋锁（乐观锁）的一种实现方式。其核心思想是：在修改某个值之前，先检查当前值是否等于预期的旧值。如果相等，说明在此期间没有其他线程修改过此值，则更新为新值；如果不相等，则更新失败，通常需要重试（自旋）。

![](img/8b213579d80a862c2a74858cf0959cf3_13.png)

![](img/8b213579d80a862c2a74858cf0959cf3_15.png)

CAS操作可以用以下伪代码描述：
```
CAS(V, E, N):
    if V == E
        V = N
        return true
    else
        return false
```
其中：
*   `V`：要更新的内存值
*   `E`：预期的旧值（Expected）
*   `N`：要设置的新值（New）

## CAS 的典型问题 🚨

CAS机制虽然高效，但也存在一些经典问题。

以下是两个需要关注的CAS问题：

1.  **ABA问题**：线程1读取变量值为A，准备将其改为C。在此期间，线程2将值从A改为B，然后又改回A。线程1执行CAS时，发现当前值仍是A，于是成功更新为C。尽管操作成功了，但此A非彼A，中间状态的变化可能在某些业务场景下带来问题。
    *   **解决方案**：添加版本号（或时间戳）。每次变量更新时，版本号都递增。比较时同时比较值和版本号。Java中`AtomicStampedReference`类就是通过添加版本戳来解决ABA问题的。

![](img/8b213579d80a862c2a74858cf0959cf3_17.png)

2.  **循环时间长开销大**：在高并发场景下，如果CAS一直失败，线程会长时间自旋，给CPU带来较大开销。

## 总结 📚

![](img/8b213579d80a862c2a74858cf0959cf3_19.png)

本节课中我们一起学习了并发的核心矛盾——对共享资源的竞争访问，以及锁作为协调竞争的基本手段。我们详细对比了**轻量级锁（自旋）**和**重量级锁（队列等待）**的适用场景，了解了`synchronized`关键字的演进史。通过实例，我们看到了如何使用`synchronized`和基于CAS的`AtomicInteger`来解决并发计数问题，并探讨了CAS的原理及其固有的ABA问题。理解这些基础概念，是深入学习Java并发编程高阶特性的关键一步。