# 021：CAS原子性问题 🔬

![](img/21078178dea6fabce877f979d6184688_1.png)

在本节课中，我们将深入探讨CAS（Compare-And-Swap）操作的一个核心挑战——原子性问题。我们将了解为什么CAS操作本身必须是原子的，并追踪其底层实现，最终揭示CPU如何通过特定指令来保证这一原子性。

![](img/21078178dea6fabce877f979d6184688_3.png)

## CAS操作的本质与原子性要求

上一节我们介绍了CAS的基本概念。本节中我们来看看CAS操作本身必须满足的一个关键条件：原子性。

CAS操作的本质是一个“比较并交换”的过程。其逻辑可以用以下伪代码描述：

```java
if (currentValue == expectedValue) {
    currentValue = newValue;
    return true;
} else {
    return false;
}
```

这个操作本身必须是一个不可分割的原子操作。这意味着，当一个线程执行到判断`currentValue == expectedValue`为真后，在它还没来得及将值设置为`newValue`之前，绝对不能有其他线程打断并修改了`currentValue`。如果中间过程可以被中断，那么数据的一致性就无法保证，基于CAS实现的锁机制也就失效了。

![](img/21078178dea6fabce877f979d6184688_5.png)

因此，**CAS操作本身必须保障原子性**，即中间不能被打断。

![](img/21078178dea6fabce877f979d6184688_7.png)

## 追踪Java中的CAS实现

为了理解CAS的原子性是如何实现的，我们从Java层面开始追踪。以`AtomicInteger`的递增操作为例，它无需加锁，正是通过CAS实现的。

![](img/21078178dea6fabce877f979d6184688_9.png)

以下是`AtomicInteger.incrementAndGet()`方法的调用链：
1.  `incrementAndGet()` 调用 `Unsafe.getAndAddInt()`。
2.  `getAndAddInt()` 内部调用了 `Unsafe.compareAndSwapInt()`。
3.  `compareAndSwapInt()` 是一个`native`方法，表明其实现是由C/C++代码完成的。

追踪到此，我们进入了本地代码层面。

![](img/21078178dea6fabce877f979d6184688_11.png)

## 深入底层：汇编指令与Lock前缀

在OpenJDK的C++源码（如`unsafe.cpp`）中，`compareAndSwapInt`最终会调用原子操作相关的函数。继续深入，我们会发现其核心实现是一条CPU的汇编指令：**`compare and exchange`**（或`cmpxchg`）。

然而，仅仅这条`compare and exchange`指令本身**并不能保证原子性**。在多核CPU环境下，两个核心可能同时执行这条指令去修改同一内存地址，从而发生干扰。

关键的保障在于，在最终的汇编实现中，这条指令前面会加上一个 **`lock`** 前缀。完整的指令是 **`lock compare and exchange`**。

这个`lock`前缀的作用是：在执行紧随其后的指令期间，锁定系统总线或（更现代的做法）锁定对应的缓存行，确保该核心对内存的访问是独占的，从而防止其他核心的干扰。当指令执行完毕后，锁定才会释放。

![](img/21078178dea6fabce877f979d6184688_13.png)

因此，**CAS操作的原子性是通过CPU提供的`lock`前缀指令来实现的**。

![](img/21078178dea6fabce877f979d6184688_15.png)

## 关键概念澄清

以下是关于CAS原子性实现的一些重要说明：

*   **单核与多核**：`lock`前缀通常只在多处理器（MP）系统中需要添加。在单核CPU上运行多线程时，一条指令的执行过程不会被自身打断，因此无需额外的`lock`前缀来保证原子性。
*   **Java语句的非原子性**：需要理解，Java中的一条简单语句（如`Object o = new Object()`）在编译后可能对应多条字节码指令，进而可能对应更多的本地机器指令。这些指令的执行过程是可以被中断的，这与CPU提供的原子指令是两回事。
*   **`lock`的实现机制**：现代CPU中，`lock`前缀的实现会优先采用更高效的**缓存锁定**，即锁定涉及的缓存行。如果情况不适用，才会降级到锁定总线。

## 总结

本节课中我们一起学习了CAS操作的原子性问题及其底层实现原理。我们了解到：
1.  CAS操作本身必须是原子的，否则无法保证数据一致性。
2.  在Java中，CAS通过`Unsafe`类调用`native`方法实现。
3.  深入底层，其核心是一条CPU的`compare and exchange`汇编指令。
4.  该指令通过前缀`lock`来保证在多核环境下的原子性，其机制是锁定总线或缓存行。

![](img/21078178dea6fabce877f979d6184688_17.png)

理解到`lock`指令这一层，已经能够应对大多数深入的面试提问。这揭示了软件层面的并发控制，最终依赖于硬件提供的原子操作指令支持。