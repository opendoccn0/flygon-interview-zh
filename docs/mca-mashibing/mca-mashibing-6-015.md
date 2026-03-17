# 015：CAS（Compare And Set）的原子性实现 🔍

在本节课中，我们将深入探讨Java中的CAS（Compare And Set）操作，并分析其底层如何实现原子性。我们将从CAS的基本概念出发，逐步深入到CPU指令级别，理解其工作原理。

---

![](img/bab583785ea123a1b5d4c438fe33d4d5_1.png)

## 概述：什么是CAS操作？

![](img/bab583785ea123a1b5d4c438fe33d4d5_3.png)

CAS操作是一个“比较并交换”的过程。它包含两个步骤：首先判断某个内存位置的值是否与预期值相等，如果相等，则将该位置的值更新为新值。这个过程需要保证原子性，即中间不能被其他线程打断。

![](img/bab583785ea123a1b5d4c438fe33d4d5_5.png)

例如，一个线程试图将变量从0改为1。它首先判断当前值是否为0，如果是，则将其改为1。如果在这两步之间，另一个线程已经将该值改为了8，那么第一个线程的修改就会错误地将8改为1，这不是期望的结果。

因此，一个正确的CAS操作必须具有原子性支持，即“比较”和“交换”这两个步骤必须作为一个不可分割的整体执行。

![](img/bab583785ea123a1b5d4c438fe33d4d5_7.png)

![](img/bab583785ea123a1b5d4c438fe33d4d5_9.png)

---

## CAS的原子性是如何实现的？

上一节我们介绍了CAS操作需要原子性。本节中我们来看看Java是如何在底层保证这一点的。

在Java中，`Unsafe`类提供了`compareAndSwapInt`等CAS方法。如果我们跟踪其源码，会发现最终调用的是本地（Native）方法。

![](img/bab583785ea123a1b5d4c438fe33d4d5_11.png)

![](img/bab583785ea123a1b5d4c438fe33d4d5_13.png)

以下是跟踪路径的简要说明：

![](img/bab583785ea123a1b5d4c438fe33d4d5_15.png)

1.  Java代码调用`Unsafe.compareAndSwapInt`。
2.  该方法是一个本地方法，其具体实现在HotSpot虚拟机的C++代码中（如`unsafe.cpp`）。
3.  在C++实现中，最终会调用`Atomic`类的`compareAnd_exchange`方法。
4.  继续深入，在Linux x86架构下，其具体实现位于类似`atomic_linux_x86.hpp`的文件中。
5.  最终，其核心是一条CPU汇编指令：`lock cmpxchg`（Compare and Exchange）。

![](img/bab583785ea123a1b5d4c438fe33d4d5_17.png)

![](img/bab583785ea123a1b5d4c438fe33d4d5_19.png)

这条`lock cmpxchg`指令就是CAS操作在硬件层面获得原子性的关键。

---

![](img/bab583785ea123a1b5d4c438fe33d4d5_21.png)

## 核心指令：`lock cmpxchg`

那么，`lock cmpxchg`这条指令是如何工作的呢？

`cmpxchg`指令本身是“比较并交换”。但是，在多核（MP, Multi-Processor）CPU环境下，仅靠`cmpxchg`指令无法保证原子性，因为其他CPU核心可能同时访问同一块内存。

![](img/bab583785ea123a1b5d4c438fe33d4d5_23.png)

![](img/bab583785ea123a1b5d4c438fe33d4d5_25.png)

为了保证原子性，需要在`cmpxchg`指令前加上`lock`前缀。

![](img/bab583785ea123a1b5d4c438fe33d4d5_27.png)

*   **单核CPU**：不需要`lock`前缀，因为一个核心无法自己打断自己。
*   **多核CPU**：必须使用`lock`前缀。

`lock`前缀的作用是，在执行紧随其后的指令期间，**锁定系统总线**（或更现代的实现中，锁定对应的缓存行）。这意味着在此期间，其他CPU核心无法通过总线访问内存，从而确保了当前CPU核心操作的独占性和原子性。

**简单来说，CAS的原子性是通过CPU硬件级别的`lock`指令来保证的。**

---

## CAS与锁的层级关系

![](img/bab583785ea123a1b5d4c438fe33d4d5_29.png)

![](img/bab583785ea123a1b5d4c438fe33d4d5_31.png)

有同学可能会问：CAS底层也用了`lock`，这和`synchronized`重量级锁有什么区别？

![](img/bab583785ea123a1b5d4c438fe33d4d5_33.png)

关键在于**是否有操作系统的参与**。

*   **CAS（自旋锁/轻量级锁）**：线程通过CPU指令（`lock cmpxchg`）直接在硬件层面尝试获取锁。如果失败，它会循环重试（自旋），而**不涉及操作系统的线程调度、挂起和唤醒**。这个过程是“用户态”完成的。
*   **`synchronized`重量级锁**：当竞争激烈时，未获取到锁的线程会被操作系统挂起，放入等待队列，并需要操作系统后续进行调度唤醒。这个过程涉及从用户态到内核态的切换，开销较大。

因此，现代JVM中的`synchronized`实现了**锁升级**机制：先尝试使用基于CAS的轻量级锁，如果竞争激烈，再升级为重量级锁。这优化了在低竞争场景下的性能。

![](img/bab583785ea123a1b5d4c438fe33d4d5_35.png)

![](img/bab583785ea123a1b5d4c438fe33d4d5_37.png)

---

![](img/bab583785ea123a1b5d4c438fe33d4d5_39.png)

## 总结

本节课中我们一起学习了：

![](img/bab583785ea123a1b5d4c438fe33d4d5_41.png)

1.  **CAS操作的本质**：它是一个“比较并交换”的两步操作，必须保证原子性。
2.  **原子性的实现**：Java通过`Unsafe`类调用本地方法，最终在Linux x86平台下映射到CPU的`lock cmpxchg`指令。`lock`前缀通过锁定总线，在硬件层面保证了操作的原子性。
3.  **CAS与锁的关系**：基于CAS实现的锁称为“自旋锁”或“轻量级锁”，其特点是不经过操作系统调度，仅在用户态通过CPU指令循环尝试。这与需要操作系统介入的`synchronized`重量级锁有本质区别，也是JVM锁升级策略的基础。

理解CAS的硬件级实现，有助于我们深入理解Java并发编程中各种无锁工具类（如`AtomicInteger`）的工作原理，以及`synchronized`锁优化的底层逻辑。