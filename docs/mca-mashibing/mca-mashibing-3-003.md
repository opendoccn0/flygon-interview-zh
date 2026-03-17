# 003：CAS在JUC包中的运用 🧵

![](img/6e87900926edb9b6ad505dd2ae4dc6bf_1.png)

在本节课中，我们将学习CAS（Compare And Swap）操作在Java并发工具包（JUC）中的具体运用。我们将通过分析`AtomicInteger`类的源码，深入理解CAS如何在不使用传统锁机制的情况下实现线程安全的原子操作，并最终探讨其在CPU指令级别的底层实现原理。

---

## CAS与AtomicInteger类

上一节我们介绍了CAS的基本概念，本节中我们来看看它在JUC包中的一个经典应用：`AtomicInteger`类。

`AtomicInteger`类用于对`int`类型的数字进行原子性访问。这意味着在多线程环境下，对其值进行增减等操作时，无需使用`synchronized`或`Lock`等锁机制。

以下是`AtomicInteger`的一个基本使用示例：

![](img/6e87900926edb9b6ad505dd2ae4dc6bf_3.png)

```java
AtomicInteger m = new AtomicInteger(0);
// 多个线程可以安全地调用此方法，无需加锁
m.incrementAndGet();
```

在上述代码中，`incrementAndGet()`方法保证了操作的原子性。其内部实现正是依赖于CAS操作。

---

## incrementAndGet()方法的实现追踪

为了理解`AtomicInteger`如何实现无锁原子操作，我们来追踪`incrementAndGet()`方法的调用链。

1.  **`incrementAndGet()`**：该方法调用`unsafe.getAndAddInt(...)`。
2.  **`getAndAddInt(...)`**：其内部使用一个`do-while`循环，持续尝试CAS操作，直到成功为止。核心方法是`compareAndSwapInt`。
3.  **`compareAndSwapInt`**：这是一个`native`方法，意味着其实现由C/C++代码完成，Java代码到此为止。

追踪过程可以简化为以下调用链：
`incrementAndGet()` -> `unsafe.getAndAddInt()` -> `unsafe.compareAndSwapInt()` (native方法)

![](img/6e87900926edb9b6ad505dd2ae4dc6bf_5.png)

---

![](img/6e87900926edb9b6ad505dd2ae4dc6bf_7.png)

## 深入CPU指令级别

当进入`native`层后，代码最终会调用到特定操作系统和CPU架构的底层实现。以Linux x86架构为例，最终会执行一条CPU指令。

以下是核心的底层实现步骤：

1.  最终，CAS操作在HotSpot虚拟机源码中（例如`atomic_linux_x86.hpp`文件）被实现。
2.  其核心是一条汇编指令：**`lock cmpxchg`**。
    *   `cmpxchg` 即 `compare and exchange`，是CPU提供的比较并交换指令。
    *   `lock` 是一个前缀指令，用于在多处理器（MP）系统中锁定总线或缓存行，确保紧随其后的`cmpxchg`指令执行过程是原子的，不会被其他CPU中断。

因此，**CAS的原子性保障，在最底层是通过CPU提供的`lock cmpxchg`原子指令实现的**。在单处理器系统中，由于指令本身是序列化执行的，则无需`lock`前缀。

---

## 课程总结

![](img/6e87900926edb9b6ad505dd2ae4dc6bf_9.png)

本节课中我们一起学习了CAS在JUC包中的关键运用。我们以`AtomicInteger`类为例，从Java API调用开始，逐步深入追踪到其底层通过`unsafe`类调用`native`方法，并最终揭示了其依赖于CPU级别的`lock cmpxchg`原子指令来实现无锁线程安全。理解这一原理，有助于我们更好地运用JUC包中的原子类，并深入理解高性能并发编程的基础。