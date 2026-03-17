# 020：ABA问题 🔄

![](img/827ac5a9a25b848380e0933950de0645_0.png)

![](img/827ac5a9a25b848380e0933950de0645_2.png)

在本节课中，我们将要学习CAS（Compare-And-Swap）操作中一个著名的问题——ABA问题。我们将了解它的概念、产生原因以及JDK提供的解决方案。

## ABA问题的概念

上一节我们介绍了CAS自旋锁和乐观锁的基本原理。本节中我们来看看CAS操作可能遇到的一个经典问题。

ABA问题指的是：一个线程在读取某个共享变量的值（假设为A）后，在准备将其修改为新值之前，该变量的值可能被其他线程先修改为另一个值（B），随后又被改回原来的值（A）。当原线程执行CAS操作时，会发现当前值“依然”是A，从而认为该变量没有被修改过，CAS操作会成功。但实际上，该变量在中间已经历了A->B->A的变化过程。

**核心概念公式**：
```
初始值: V = A
线程1读取: V == A
线程2修改: V = B
线程3修改: V = A
线程1执行CAS: 比较 V == A? 是，则更新。
```
虽然CAS成功，但中间状态`B`可能带来了潜在影响。

## ABA问题的影响

![](img/827ac5a9a25b848380e0933950de0645_4.png)

对于基础数据类型（如`int`），从数值上看，A经过变化后还是A，可能不会产生问题。但如果操作的是引用类型，问题就严重了。

假设`V`是一个对象引用。初始时指向对象`Object_A`。线程2将其修改为指向`Object_B`，线程3又将其改回指向`Object_A`。从引用地址看，CAS操作时值没变。但关键在于，**此`Object_A`可能已非彼`Object_A`**。在指向`Object_B`又改回的过程中，`Object_A`的内部属性可能已被其他线程修改。这就会导致数据不一致的逻辑错误。

## ABA问题的解决方案

JDK的`java.util.concurrent.atomic`包中提供了专门的类来解决引用类型的ABA问题。主要有两种思路：

以下是两种核心的解决方案：

1.  **AtomicStampedReference**
    *   **原理**：为引用值搭配一个整型的“版本号”或“邮戳”（stamp）。每次修改引用时，版本号都会递增。
    *   **类比**：你出差前记录男朋友的版本号为1.0。回来后发现他依然是你的男朋友，但版本号变成了99.0。这说明中间被修改过多次。
    *   **作用**：CAS操作时同时比较**引用值**和**版本号**，只有两者都未发生变化，操作才会成功。这解决了“不在乎修改次数，只在乎是否被修改过”的场景。

2.  **AtomicMarkableReference**
    *   **原理**：为引用值搭配一个布尔型的“标记”（mark）。
    *   **类比**：你只关心男朋友是否“被改动过”，而不关心改动了多少次。出差前标记为`true`，回来后发现标记变为`false`，则说明被动过。
    *   **作用**：适用于那些只关心引用是否被更改过（而不关心更改历史）的场景。

![](img/827ac5a9a25b848380e0933950de0645_6.png)

**代码示例概念**：
```java
// 使用版本号解决ABA问题
AtomicStampedReference<Object> ref = new AtomicStampedReference<>(initialRef, 0);
// CAS操作需要同时提供期望的引用、期望的版本号、新的引用和新的版本号
ref.compareAndSet(expectRef, newRef, expectStamp, expectStamp + 1);

![](img/827ac5a9a25b848380e0933950de0645_8.png)

// 使用布尔标记解决ABA问题
AtomicMarkableReference<Object> ref = new AtomicMarkableReference<>(initialRef, false);
// CAS操作需要同时提供期望的引用、期望的标记、新的引用和新的标记
ref.compareAndSet(expectRef, newRef, expectMark, !expectMark);
```

![](img/827ac5a9a25b848380e0933950de0645_10.png)

![](img/827ac5a9a25b848380e0933950de0645_12.png)

## 总结

![](img/827ac5a9a25b848380e0933950de0645_14.png)

本节课中我们一起学习了CAS操作中的ABA问题。我们首先理解了ABA问题的含义：即一个值从A变为B又变回A，导致CAS操作无法感知中间状态变化。接着，我们分析了其对引用类型操作带来的风险。最后，我们掌握了JDK提供的两种主要解决方案：**使用`AtomicStampedReference`增加版本号控制**，或**使用`AtomicMarkableReference`增加布尔标记**。开发者可以根据业务场景的敏感度（是否关心修改历史）来选择合适的工具。