# 031：Java中的锁是如何实现的？ 🔒

在本节课中，我们将学习Java中锁的基本概念、实现原理以及如何保证多线程环境下的数据一致性。我们将从一个简单的并发问题案例入手，逐步解析`synchronized`关键字和原子类的底层工作机制，帮助你理解锁的本质。

---

## 概述

在多线程编程中，当多个线程同时访问和修改共享数据时，常常会导致数据不一致的问题。本节课将通过一个经典的“累加”案例，分析并发问题的根源，并介绍两种主要的解决方案：使用`synchronized`关键字实现锁机制，以及使用`Atomic`原子类。我们将深入探讨`synchronized`锁在Java对象内存布局（特别是Mark Word）中的实现方式，并对比原子类基于CAS（Compare-And-Swap）的无锁实现原理。

---

## 并发问题案例：为什么结果不是100万？

我们从一个简单的程序开始。假设有一个初始值为0的变量`n`，我们启动100个线程，每个线程对这个变量执行1万次加1操作。

理想情况下，最终结果应该是100万。但实际运行多次，结果往往远小于100万，例如只有3万多。

```java
// 示例代码：存在并发问题的累加
public class ProblemDemo {
    private static int n = 0;
    public static void main(String[] args) throws InterruptedException {
        Thread[] threads = new Thread[100];
        for (int i = 0; i < threads.length; i++) {
            threads[i] = new Thread(()->{
                for (int j = 0; j < 10000; j++) {
                    n++;
                }
            });
        }
        for (Thread t : threads) t.start();
        for (Thread t : threads) t.join();
        System.out.println(n); // 输出远小于 1,000,000
    }
}
```

### 问题根源：并发执行与数据不一致

`n++`这个操作并非原子操作。它包含三个步骤：
1.  从主内存读取变量`n`的当前值到线程工作内存。
2.  在工作内存中将值加1。
3.  将新值写回主内存。

当多个线程并发执行时，可能会发生以下情况：
-   线程A读取`n=0`，并完成加1操作，得到`n=1`，但尚未写回。
-   此时线程B也读取了`n=0`，并完成加1操作，得到`n=1`。
-   线程A和线程B先后将`n=1`写回主内存。
-   尽管两个线程各进行了一次加1操作，但最终`n`的值只增加了1。

这就是**并发执行导致的数据不一致**问题。

### 解决方案：使操作原子化

要得到正确结果，必须保证`n++`这个操作是**原子性**的。即一个线程在执行该操作时，不会被其他线程打断，必须等它完全执行完毕（读取、计算、写回），其他线程才能开始执行。

上一节我们看到了并发导致的问题，本节中我们来看看如何通过序列化执行来保证原子性。

---

## 使用 `synchronized` 实现锁机制 🛡️

保证原子性最直接的方法是使用`synchronized`关键字。它为代码块或方法提供互斥访问，确保同一时刻只有一个线程能执行被保护的代码。

```java
// 示例代码：使用synchronized解决问题
public class SyncSolutionDemo {
    private static int n = 0;
    private static final Object lock = new Object(); // 任何对象都可以作为锁
    public static void main(String[] args) throws InterruptedException {
        Thread[] threads = new Thread[100];
        for (int i = 0; i < threads.length; i++) {
            threads[i] = new Thread(()->{
                for (int j = 0; j < 10000; j++) {
                    synchronized (lock) { // 对临界区代码上锁
                        n++;
                    }
                }
            });
        }
        for (Thread t : threads) t.start();
        for (Thread t : threads) t.join();
        System.out.println(n); // 稳定输出 1,000,000
    }
}
```

### 锁的基本概念

在Java中，**任何对象**都可以被当作一把锁来使用。`synchronized (lock)`语句意味着：
-   线程进入`synchronized`代码块前，必须获得指定对象`lock`的锁。
-   如果锁已被其他线程持有，当前线程必须等待（阻塞），直到锁被释放。
-   线程执行完`synchronized`代码块后，会自动释放锁。

**锁的本质**：它保护了一段代码（临界区），使得这段代码的执行从“并发”变为“序列化”，从而保证了原子性。

![](img/d015b5e3b396973d59565b11ad16ce92_1.png)

### 锁存储在对象的什么地方？

![](img/d015b5e3b396973d59565b11ad16ce92_3.png)

既然任何对象都能当锁，那么锁的状态（如被哪个线程持有）信息存储在哪里呢？答案就在对象的**内存布局**中。

一个对象在HotSpot虚拟机中的内存布局由以下四部分组成：

以下是对象内存布局的四个部分：
1.  **Mark Word (标记字)**：占8字节（64位系统）。这是实现锁机制的关键区域，存储对象自身的运行时数据，如哈希码、GC分代年龄、**锁状态标志**、持有锁的线程ID等。
2.  **Class Pointer (类型指针)**：占4字节（开启压缩指针后）。指向对象所属的类（Class）的元数据。
3.  **Instance Data (实例数据)**：对象中各个成员变量占用的空间总和。
4.  **Padding (对齐填充)**：为了使整个对象的大小为8字节的整数倍而进行的填充。

我们可以使用OpenJDK提供的工具**JOL (Java Object Layout)** 来查看对象的内存布局。

```java
// 示例代码：使用JOL查看对象布局
import org.openjdk.jol.info.ClassLayout;

public class JOLDemo {
    public static void main(String[] args) {
        Object o = new Object();
        System.out.println(ClassLayout.parseInstance(o).toPrintable());
    }
}
```

输出结果会显示Object对象详细的字节布局，开头8个字节就是Mark Word。

### 锁信息在Mark Word中的体现

我们可以通过实验观察对象作为锁时，其Mark Word的变化。

```java
// 示例代码：观察加锁前后对象Mark Word的变化
import org.openjdk.jol.info.ClassLayout;

public class LockMarkWordDemo {
    static final Object obj = new Object();
    public static void main(String[] args) throws InterruptedException {
        System.out.println("===== 初始状态 =====");
        System.out.println(ClassLayout.parseInstance(obj).toPrintable());

        System.out.println("===== 加锁状态 =====");
        synchronized (obj) {
            System.out.println(ClassLayout.parseInstance(obj).toPrintable());
        }

        System.out.println("===== 释放后状态 =====");
        System.out.println(ClassLayout.parseInstance(obj).toPrintable());
    }
}
```

运行上述代码，对比三种状态下的输出，你会发现**加锁时，对象的Mark Word内容发生了明显变化**。JVM正是通过修改对象Mark Word中的特定比特位，来记录锁的状态（无锁、偏向锁、轻量级锁、重量级锁）以及持有锁的线程信息。

**Mark Word的主要作用**：
1.  存储对象的**锁信息**（核心）。
2.  存储对象的**哈希码（hashCode）**。
3.  存储**垃圾回收**相关的信息（如分代年龄）。

![](img/d015b5e3b396973d59565b11ad16ce92_5.png)

![](img/d015b5e3b396973d59565b11ad16ce92_7.png)

---

## 另一种解决方案：原子类 (Atomic Classes) ⚛️

除了使用`synchronized`这种“锁”方案，Java还提供了`java.util.concurrent.atomic`包下的原子类，它们也能保证特定操作的原子性，但实现原理不同。

以下是使用`AtomicInteger`解决累加问题的示例：
```java
import java.util.concurrent.atomic.AtomicInteger;

public class AtomicSolutionDemo {
    private static AtomicInteger count = new AtomicInteger(0); // 原子整数
    public static void main(String[] args) throws InterruptedException {
        Thread[] threads = new Thread[100];
        for (int i = 0; i < threads.length; i++) {
            threads[i] = new Thread(()->{
                for (int j = 0; j < 10000; j++) {
                    count.incrementAndGet(); // 原子自增
                }
            });
        }
        for (Thread t : threads) t.start();
        for (Thread t : threads) t.join();
        System.out.println(count.get()); // 稳定输出 1,000,000
    }
}
```

### 原子类的原理：CAS (Compare-And-Swap)

原子类（如`AtomicInteger`）的原子性并非通过`synchronized`锁实现。其核心是调用了`Unsafe`类提供的**CAS操作**。

`incrementAndGet()`的内部实现类似于以下伪代码：
```java
public final int incrementAndGet() {
    int current, next;
    do {
        current = get(); // 获取当前值
        next = current + 1; // 计算新值
    } while (!compareAndSet(current, next)); // 如果当前值仍是current，则更新为next；否则重试
    return next;
}
```

**CAS (Compare-And-Swap)** 是一个CPU原子指令。它的行为是：**“我认为当前的值应该是A，如果是，那么把它更新为B；如果不是A，说明值已经被其他线程修改过，那么我不修改，重新读取并尝试。”**

这个过程是**无锁（Lock-Free）** 的。线程不会被挂起，而是在发现竞争时立即重试。这在高并发低冲突的场景下，性能通常优于`synchronized`锁。

我们可以查看`AtomicInteger.incrementAndGet()`的源码，最终会调用到`Unsafe.compareAndSwapInt()`这个本地方法，这正是CAS的体现。

---

## 总结

本节课中我们一起学习了Java中锁的实现原理与并发安全解决方案。

1.  **并发问题根源**：非原子操作在多线程环境下会导致数据不一致。
2.  **`synchronized`锁机制**：
    -   通过将并发操作序列化来保证原子性。
    -   任何Java对象都可作为锁，锁信息存储在对象的**Mark Word**中。
    -   了解对象内存布局（Mark Word, Class Pointer, 实例数据，对齐填充）有助于理解锁的实现。
3.  **原子类 (Atomic Classes)**：
    -   提供了另一种保证原子性的方式。
    -   其核心原理是**CAS (Compare-And-Swap)** 操作，属于一种乐观的无锁并发策略。
    -   在多数情况下，性能优于传统的`synchronized`锁。

![](img/d015b5e3b396973d59565b11ad16ce92_9.png)

`synchronized`和CAS是Java并发编程中两种最基础的同步原语，理解它们为学习更高级的并发容器和框架（如`ConcurrentHashMap`, `AQS`等）打下了坚实的基础。