# 030：CAS(1) - 原理与AtomicInteger

在本节课中，我们将要学习CAS（Compare And Swap）的基本概念，并了解Java中如何使用`AtomicInteger`类来实现线程安全的原子操作。我们将从概念入手，逐步分析其原理和实现方式。

## 概述

CAS是面试中的重点考察内容。它被称为“无锁优化”或“自旋锁”，其核心思想是通过一种乐观的并发控制策略来避免使用重量级锁，从而提高性能。Java在`java.util.concurrent.atomic`包中提供了一系列原子类，它们内部就是使用CAS操作来保证线程安全的。

## AtomicInteger的使用

上一节我们介绍了使用`synchronized`关键字来保证`count++`的线程安全。本节中我们来看看如何使用`AtomicInteger`来实现相同的功能，而无需显式加锁。

`AtomicInteger`是一个包装了`int`值的类，它提供了线程安全的原子操作方法。以下是一个简单的使用示例：

```java
import java.util.concurrent.atomic.AtomicInteger;

![](img/a7be257b88ec19648f68341e70693c68_1.png)

![](img/a7be257b88ec19648f68341e70693c68_3.png)

public class CASDemo {
    // 创建一个初始值为0的AtomicInteger
    AtomicInteger count = new AtomicInteger(0);

    void m() {
        for (int i = 0; i < 10000; i++) {
            // 相当于线程安全的 count++
            count.incrementAndGet();
        }
    }

    public static void main(String[] args) throws InterruptedException {
        CASDemo demo = new CASDemo();
        // 启动多个线程执行m方法
        // ...
        // 最终count的值将是线程数 * 10000
    }
}
```

`incrementAndGet()`方法会原子性地将当前值加1并返回新值，其效果等同于线程安全的`count++`。无论启动多少个线程，最终结果都是准确的。

## CAS操作原理分析

了解了`AtomicInteger`的基本用法后，我们来深入探讨其背后的原理。`AtomicInteger`的线程安全并非通过`synchronized`实现，而是依赖于一个名为`Unsafe`的底层类和CAS操作。

`incrementAndGet()`方法内部最终会调用到`Unsafe`类中的`compareAndSwapInt`方法，这就是CAS操作。

**CAS操作的核心是一个方法调用，它包含三个参数：**
*   **要修改的变量引用**
*   **期望的当前值（Expected Value）**
*   **要设定的新值（New Value）**

其逻辑可以用以下伪代码描述：
```java
public boolean compareAndSwap(Object var, int expected, int newVal) {
    if (var当前的值 == expected) { // 比较
        var当前的值 = newVal;       // 交换（设定）
        return true; // 操作成功
    } else {
        return false; // 操作失败
    }
}
```

**CAS的工作流程如下：**
1.  线程A准备将变量`V`的值从`0`改为`1`。
2.  线程A调用CAS方法，传入期望值`0`和新值`1`。
3.  CAS方法会检查变量`V`的当前值是否仍然是`0`。
    *   如果是，说明没有其他线程修改过`V`，那么就将`V`的值设置为`1`，操作成功。
    *   如果不是（例如变成了`2`），说明在线程A读取值`0`之后、执行CAS操作之前，已经有其他线程（如线程B）修改了`V`的值。那么本次CAS操作失败，线程A可以选择放弃或重试（自旋）。

**关于“期望值”的来源：**
期望值通常是线程在执行CAS操作前，通过一次读取（`get`）操作获取的当前值。例如，在`incrementAndGet()`中，线程会先`get()`到当前值（比如`1`），然后期望在将其改为`2`的过程中，这个值没有被其他线程改变。因此，在调用CAS时，期望值就传入刚才读到的`1`。

**关于操作的原子性：**
一个常见的疑问是：在“比较”和“交换”两个步骤之间，如果被其他线程打断怎么办？CAS操作之所以能保证线程安全，是因为它在**CPU指令级别**是原子的，通常对应一条`cmpxchg`指令，其“比较”和“交换”动作作为一个不可分割的整体执行，中间不会被打断。

## 总结

本节课中我们一起学习了CAS的基本概念和`AtomicInteger`的用法。
*   **CAS（Compare And Swap）** 是一种乐观锁机制，通过“比较并交换”来实现无锁化的线程安全操作。
*   **`AtomicInteger`** 是Java提供的原子整数类，其`incrementAndGet()`等方法是线程安全的，内部实现依赖于CAS。
*   CAS操作包含三个核心参数：变量引用、期望值和新值。只有当变量当前值等于期望值时，才会将其更新为新值。
*   CAS操作在CPU指令级别保证原子性，因此无需担心比较和交换之间的线程干扰问题。

![](img/a7be257b88ec19648f68341e70693c68_5.png)

理解CAS是深入理解Java并发包中许多高效工具类（如`ConcurrentHashMap`）的基础。在下一节中，我们将继续探讨CAS可能带来的问题及其解决方案。