# 043：LockSupport

在本节课中，我们将要学习一个名为 `LockSupport` 的类。它提供了一种非常直接的方式来阻塞和唤醒线程，无需依赖传统的 `synchronized` 锁和 `wait/notify` 机制。我们将通过简单的代码示例来理解其核心用法和特性。

## 概述

`LockSupport` 是 Java 并发包中的一个工具类，主要功能是挂起（park）和唤醒（unpark）线程。它的设计初衷是为锁的实现提供支持，但其简洁的 API 也允许我们直接使用，以实现更灵活的线程控制。

## 基础用法：阻塞与唤醒线程

首先，我们来看一个简单的线程示例。这个线程会打印数字 0 到 9。

```java
Thread t = new Thread(() -> {
    for (int i = 0; i < 10; i++) {
        System.out.println(i);
    }
});
t.start();
```

运行这段代码，线程会顺序打印出 0 到 9。

现在，我们引入 `LockSupport`。假设我们想在打印到数字 5 时，让这个线程暂停。

```java
Thread t = new Thread(() -> {
    for (int i = 0; i < 10; i++) {
        System.out.println(i);
        if (i == 5) {
            LockSupport.park(); // 当前线程在此处“停车”
        }
    }
});
t.start();
```

运行修改后的代码，你会发现打印到 5 之后，程序就停住了，线程被阻塞。

那么，如何让这个线程继续运行呢？我们可以在主线程中，等待一段时间后，使用 `unpark` 方法来唤醒它。

```java
Thread t = new Thread(() -> {
    for (int i = 0; i < 10; i++) {
        System.out.println(i);
        if (i == 5) {
            LockSupport.park();
        }
    }
});
t.start();

TimeUnit.SECONDS.sleep(8); // 主线程睡眠 8 秒
System.out.println("After 8 seconds");
LockSupport.unpark(t); // 唤醒线程 t
```

运行这段代码，你会看到打印到 5 后暂停，8 秒后主线程打印提示信息，紧接着线程 t 被唤醒，继续打印 6 到 9。

## 与传统方式的对比

上一节我们介绍了 `LockSupport` 的基本阻塞和唤醒操作。本节中，我们来对比一下它与传统线程控制方式的区别。

在 `LockSupport` 出现之前，要让一个线程等待，通常需要配合 `synchronized` 锁和 `Object.wait()` 方法。同样，唤醒线程则需要 `Object.notify()` 或 `notifyAll()`。

以下是传统方式与 `LockSupport` 的关键区别：

*   **无需锁对象**：`LockSupport.park()` 可以在任何地方调用，不需要先获得某个对象的锁。
*   **精准唤醒**：`LockSupport.unpark(Thread t)` 可以指定唤醒哪一个线程，而 `notify()` 只能随机唤醒等待队列中的一个线程，不够精确。

![](img/cf964199fb05002f0065c75f811847fe_1.png)

## 核心特性：`unpark` 可先于 `park` 调用

![](img/cf964199fb05002f0065c75f811847fe_3.png)

`LockSupport` 有一个非常独特且强大的特性：`unpark` 方法可以先于 `park` 方法调用。这在传统的 `wait/notify` 机制中是无法实现的。

让我们通过一个实验来理解这个特性。我们在启动线程 `t` 之前，就先调用 `LockSupport.unpark(t)`。

```java
Thread t = new Thread(() -> {
    for (int i = 0; i < 10; i++) {
        System.out.println(i);
        if (i == 5) {
            LockSupport.park(); // 预期在此处停车
        }
    }
});

LockSupport.unpark(t); // 在启动前就先“发放通行证”
t.start();
```

运行这段代码，你会发现线程顺利地打印了 0 到 9，并没有在 5 那里停住。

这是因为 `unpark` 方法相当于给线程一个“许可”。如果在线程调用 `park` 之前已经有一个“许可”可用，那么 `park` 方法会立即返回，不会阻塞。我们可以将其理解为：

*   **许可状态 = 1**：表示线程可以继续运行（已调用 `unpark` 或初始状态）。
*   **许可状态 = 0**：表示线程需要等待（调用 `park` 后且无可用许可）。

`park` 方法会消耗这个许可（将状态从 1 变为 0）。如果调用 `park` 时许可已经是 0，线程就会阻塞。而先调用 `unpark` 则会将许可设置为 1，这样后续的 `park` 调用发现许可为 1，就会消耗它并立即继续执行，不会阻塞。

这与 `wait/notify` 有本质不同：你不能在调用 `wait()` 之前调用 `notify()` 并期望它起作用。

## 总结

本节课中我们一起学习了 `LockSupport` 工具类。我们了解到：

1.  `LockSupport.park()` 可以阻塞当前线程，`LockSupport.unpark(Thread t)` 可以唤醒指定的线程。
2.  与传统的 `synchronized` + `wait/notify` 机制相比，`LockSupport` 无需绑定锁对象，且能实现线程的精准控制。
3.  `LockSupport` 最独特的特性是 `unpark` 可以先于 `park` 调用，通过一个“许可”机制来避免不必要的线程阻塞，这为编写灵活的并发程序提供了便利。

![](img/cf964199fb05002f0065c75f811847fe_5.png)

`LockSupport` 是理解现代 Java 锁（如 `AQS`）实现的基础，掌握其核心思想对深入学习高并发编程至关重要。