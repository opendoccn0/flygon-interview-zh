**多线程与高并发：P42：第四天课前复习和课程规划** 📚

![](img/3f5520f999c12d18f7f7b9ef43a09c9f_1.png)

在本节课中，我们将回顾前三节课程的核心内容，并规划第四天的学习重点。我们将复习线程基础、`synchronized`、`volatile`、`Atomic`类以及JUC同步锁等关键概念，并介绍今天将要学习的新内容。

![](img/3f5520f999c12d18f7f7b9ef43a09c9f_3.png)

---

![](img/3f5520f999c12d18f7f7b9ef43a09c9f_5.png)

![](img/3f5520f999c12d18f7f7b9ef43a09c9f_7.png)

### **前三节课程内容回顾**

![](img/3f5520f999c12d18f7f7b9ef43a09c9f_9.png)

上一节我们介绍了线程的基本概念和`synchronized`关键字。本节中，我们来系统回顾已学知识。

![](img/3f5520f999c12d18f7f7b9ef43a09c9f_11.png)

![](img/3f5520f999c12d18f7f7b9ef43a09c9f_12.png)

**线程基本概念**
这部分内容较为简单，不再赘述。

**synchronized 关键字**
`synchronized`是面试中的高频考点。以下是相关面试题中频繁出现的主题：
*   `synchronized`的底层实现
*   `ReentrantLock`的底层实现和重入原理
*   `synchronized`的锁升级过程
*   `synchronized`与`ReentrantLock`的异同
*   锁的四种状态及升级过程

关于锁升级，在`synchronized`尝试锁定对象时，会经历一个状态变化过程。通常描述为四种状态：
1.  **无锁状态**：初始状态，没有线程持有锁。
2.  **偏向锁**：当只有一个线程访问同步块时，锁会偏向该线程。
3.  **轻量级锁**：当有少量线程竞争时，锁会升级为轻量级锁，通过CAS操作进行竞争。
4.  **重量级锁**：当竞争激烈时，锁会最终升级为重量级锁，涉及操作系统层面的互斥。

目前，一线互联网公司的面试已开始深入考查这些底层机制。

![](img/3f5520f999c12d18f7f7b9ef43a09c9f_14.png)

**volatile 关键字**
`volatile`同样是面试重点。最深层次的问题是关于其具体实现原理。
*   **作用**：保证变量的**可见性**和禁止**指令重排序**。
*   **实现原理**：
    *   **可见性**：通过**缓存一致性协议**（如MESI协议）实现。
    *   **禁止指令重排序**：通过编译器在指令序列中插入**内存屏障**来实现。内存屏障有多种类型，用于在写操作和读操作前后阻止重排序。

![](img/3f5520f999c12d18f7f7b9ef43a09c9f_16.png)

这部分内容将在讲解Java内存模型时详细展开。目前答不出也属正常，但需了解其方向是越来越底层。

![](img/3f5520f999c12d18f7f7b9ef43a09c9f_18.png)

![](img/3f5520f999c12d18f7f7b9ef43a09c9f_20.png)

**Atomic 原子类**
我们讲解了`AtomicInteger`、`AtomicLong`、`LongAdder`等原子类，并对比了它们的性能与适用场景。

**JUC 同步工具**
我们学习了`Lock`、`CountDownLatch`、`CyclicBarrier`、`Phaser`、`ReadWriteLock`等同步工具。`StampedLock`作为`ReadWriteLock`的升级版，提供了更好的控制，已留作作业请大家自行查阅。

此外，在整理资料时遗漏了`LockSupport`工具类，今天我们将首先补讲这部分内容。

---

![](img/3f5520f999c12d18f7f7b9ef43a09c9f_22.png)

### **synchronized 与 ReentrantLock 的对比**

回到一道经典面试题：`synchronized`和`ReentrantLock`有什么不同？

以下是核心区别：
*   **锁的释放**：`synchronized`在代码块执行完毕或发生异常时**自动释放锁**；`ReentrantLock`需要**手动调用`lock()`和`unlock()`方法**来加锁和解锁。
*   **等待队列**：`ReentrantLock`可以创建多个`Condition`对象，实现**多个等待队列**，对线程进行更精细的调度；`synchronized`只有一个等待队列。
*   **底层实现**：`ReentrantLock`基于**AQS**框架实现，底层使用**CAS**操作；`synchronized`则依赖于JVM内置的锁机制，会进行上述的**锁状态升级**。

---

### **今日课程规划**

上一节我们回顾了核心概念，本节中我们来看看今天的学习计划。

**1. 讲解 LockSupport**
首先，我们将补讲之前遗漏的`LockSupport`工具类。它提供了更基础的线程阻塞与唤醒机制。

**2. 分析两道面试题**
在学习了基本的锁技巧后，我们将通过分析两道典型的面试题来巩固理解。

**3. 深入 AQS 与源码阅读技巧**
JUC包中几乎所有的锁（如`ReentrantLock`、`CountDownLatch`、`CyclicBarrier`等），除了最底层的`LockSupport`，其实现都基于同一个核心——**AQS**。

今天课程的重点是教大家如何阅读这些锁的源码。关键在于掌握**源码的阅读技巧**。源码层出不穷，只有培养起阅读源码的兴趣和能力，将来遇到新的框架或工具时，你才能自己深入探究，将其真正转化为自己的知识。

---

**总结**
本节课中，我们一起回顾了多线程与高并发的核心知识点，包括`synchronized`、`volatile`、原子类及JUC同步工具。同时，我们明确了今天的学习目标：学习`LockSupport`、分析面试题，并重点掌握基于AQS的源码阅读方法，为深入理解Java并发编程打下坚实基础。