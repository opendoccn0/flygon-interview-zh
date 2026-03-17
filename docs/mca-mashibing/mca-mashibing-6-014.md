# 014：自旋锁 🔒

在本节课中，我们将要学习Java并发编程中的一个核心概念——自旋锁。我们将从`synchronized`锁的演变讲起，深入探讨其底层实现原理，并重点介绍一种轻量级的同步机制：CAS（比较并交换）。通过理解这些概念，你将明白Java如何在不依赖操作系统重量级锁的情况下，实现高效的多线程同步。

---

## 1. `synchronized`锁的演变 🔄

上一节我们介绍了多线程并发访问数据时，保证数据一致性的基本方法是加锁。本节中我们来看看Java中最基础的`synchronized`锁是如何演变的。

`synchronized`在JDK 1.2之前的版本中，效率非常低。这是因为其内部实现是**重量级锁**。

**重量级锁**意味着锁的申请和释放需要经过操作系统的内核来管理。Java线程需要向操作系统申请锁资源，操作系统会将线程放入等待队列中进行调度。这个过程涉及用户态到内核态的切换，开销很大。

![](img/284c2480e3f3c5f394567380b20899c0_1.png)

从JDK 1.3到1.6版本，`synchronized`的实现进行了一系列优化和升级。在1.6版本后，其实现趋于稳定。优化的核心是引入了**锁升级**机制。

锁升级过程是指，`synchronized`不再总是直接使用重量级锁，而是先尝试使用更轻量级的锁。如果轻量级锁竞争失败，再升级为重量级锁。

![](img/284c2480e3f3c5f394567380b20899c0_3.png)

**轻量级锁**的核心思想是：在大多数情况下，同步是在同一个JVM进程内的线程间进行的。因此，不需要每次都惊动操作系统这个“老大哥”，JVM可以在自己的用户空间（内存）内完成锁的管理，从而大幅提升效率。

---

## 2. 轻量级锁的实现：CAS ⚙️

理解了锁从重量级到轻量级的优化方向后，本节中我们来看看`synchronized`内部轻量级锁的一种关键实现技术，也是JUC（`java.util.concurrent`）包中众多并发工具类的基础——**CAS**。

![](img/284c2480e3f3c5f394567380b20899c0_5.png)

`synchronized`内部实现了两种主要的轻量级锁机制：
1.  **偏向锁**：严格来说，它更像一个标记，用于优化只有一个线程访问同步块的场景。
2.  **轻量级锁/自旋锁**：当有少量线程竞争时，通过“自旋”等待来避免线程挂起。

而这两种机制的底层，都离不开CAS操作。在JDK 1.5之后引入的JUC包中，如`ReentrantLock`、`CountDownLatch`等工具，其实现也广泛依赖于CAS。

---

### 2.1 什么是CAS？

CAS的全称是 **Compare And Swap**（比较并交换），有时也称为Compare And Set或Compare And Exchange。

它的核心思想是一种**乐观锁**策略：我认为在我修改值之前，没有其他线程修改过它。具体操作步骤如下：

1.  读取原始值，记为`A`。
2.  基于`A`进行计算，得到新值`B`。
3.  在将`B`写回内存前，**再次检查**内存中的当前值是否仍然等于`A`。
    *   如果相等，说明在此期间没有其他线程修改过这个值，那么就将`B`写入，操作成功。
    *   如果不相等，说明值已被其他线程修改，则操作失败。通常的做法是**自旋**（循环）重试，重新读取当前值，再次进行计算和CAS操作，直到成功为止。

这个过程可以用以下伪代码描述：
```java
while(true) {
    int oldValue = memoryValue; // 读取内存当前值
    int newValue = calculate(oldValue); // 基于旧值计算新值
    if (compareAndSwap(memoryValue, oldValue, newValue)) {
        // 如果内存值还是oldValue，就替换为newValue，成功则退出循环
        break;
    }
    // 否则循环重试
}
```

**自旋锁**的名称就来源于这个“循环重试”的过程。线程不会被操作系统挂起，而是通过消耗CPU周期进行“忙等待”。

![](img/284c2480e3f3c5f394567380b20899c0_7.png)

![](img/284c2480e3f3c5f394567380b20899c0_9.png)

---

### 2.2 CAS vs 重量级锁：一个例子

为了更直观地理解CAS如何替代重量级锁，我们来看一个并发计数的例子。

**问题场景**：100个线程，每个线程对同一个变量`m`进行10000次`m++`操作。理论上最终结果应为100万。

**不加锁的情况**：
```java
public class T {
    private static int m = 0;
    public static void main(String[] args) throws Exception {
        Thread[] threads = new Thread[100];
        for(int i=0; i<threads.length; i++) {
            threads[i] = new Thread(()->{
                for(int j=0; j<10000; j++) m++;
            });
        }
        for(Thread t : threads) t.start();
        for(Thread t : threads) t.join();
        System.out.println(m); // 结果远小于100万
    }
}
```
运行结果远小于100万。原因是`m++`操作（读取-修改-写入）不是原子的，多个线程可能读到相同的旧值，导致更新丢失。

**使用`synchronized`重量级锁**：
```java
synchronized(T.class) {
    m++;
}
```
这样可以保证结果绝对正确，但每次加锁/解锁都需要操作系统介入，性能有开销。

![](img/284c2480e3f3c5f394567380b20899c0_11.png)

**使用基于CAS的`AtomicInteger`**：
```java
public class T {
    private static AtomicInteger m = new AtomicInteger(0);
    public static void main(String[] args) throws Exception {
        Thread[] threads = new Thread[100];
        for(int i=0; i<threads.length; i++) {
            threads[i] = new Thread(()->{
                for(int j=0; j<10000; j++) m.incrementAndGet();
            });
        }
        for(Thread t : threads) t.start();
        for(Thread t : threads) t.join();
        System.out.println(m); // 结果为100万
    }
}
```
`AtomicInteger.incrementAndGet()`方法内部就是通过CAS实现的。它没有使用`synchronized`，但通过自旋保证了线程安全和高性能。

---

## 3. CAS的深入问题与解决方案 🎯

上一节我们了解了CAS的基本原理和优势，本节中我们来探讨使用CAS时需要关注的两个经典问题。

### 3.1 ABA问题

**问题描述**：
CAS在比较时，只检查“值是否等于初始值A”。假设一个值原来是`A`，线程1准备将其改为`C`。在它读取`A`之后，线程2将值从`A`改为`B`，随后线程3又将值从`B`改回了`A`。此时线程1执行CAS，发现当前值确实是`A`，于是成功地将`A`改为了`C`。对于线程1来说，它感知不到值中间经历了`A->B->A`的变化。

**生活比喻**：
你出门时女朋友状态是“单身”（A）。你出差期间，她经历了“恋爱-分手”（B），又恢复“单身”（A）。你回来时，看到她依然是“单身”，但本质上已经发生了变化。

**解决方案**：
为数据添加一个**版本号（Version）**或**时间戳（Stamp）**。每次修改，不仅更新值，同时让版本号递增。CAS操作在比较时，同时比较“值”和“版本号”，只有两者都未发生变化，才执行更新。

Java中提供了`AtomicStampedReference<V>`类来解决ABA问题。

---

### 3.2 CAS操作的原子性

这是一个更深层次的问题。CAS操作本身必须是**原子的**，即“比较”和“交换”这两个步骤必须作为一个不可分割的整体一次性执行。如果中间可以被其他线程打断，那么整个并发安全的基础就不复存在。

**如何保证**：
CAS的原子性不是由Java代码层面保证的，而是由底层**硬件**提供的支持。现代CPU通常都提供了一条名为`CMPXCHG`（Compare and Exchange）的原子指令。Java中的CAS操作（通过`sun.misc.Unsafe`类调用），最终会映射到这条CPU指令上，从而在硬件层面确保原子性。

---

## 总结 📚

本节课中我们一起学习了Java并发编程中的自旋锁与CAS机制。

1.  我们回顾了`synchronized`从**重量级锁**到引入**轻量级锁/自旋锁**的优化历程，理解了减少操作系统内核介入是提升性能的关键。
2.  我们深入探讨了**CAS（Compare And Swap）**的原理，它是一种乐观锁，通过“比较并交换”的原子操作，配合**自旋**重试，实现了高效的线程同步，这也是`AtomicInteger`等原子类以及众多JUC工具的基础。
3.  我们分析了CAS面临的**ABA问题**，并了解了通过添加**版本号**（如`AtomicStampedReference`）的解决方案。
4.  最后，我们指出CAS的原子性依赖于**CPU硬件指令**的支持。

![](img/284c2480e3f3c5f394567380b20899c0_13.png)

理解CAS是深入理解Java高并发编程的基石，它巧妙地平衡了性能与线程安全，是很多高级并发模式背后的核心思想。