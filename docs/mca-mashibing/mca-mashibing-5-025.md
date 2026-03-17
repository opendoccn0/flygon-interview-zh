# 025：经典同步机制与JUC锁的演进

在本节课中，我们将要学习Java中经典的同步机制`synchronized`、`wait`、`notify`的工作原理及其局限性，并初步了解JUC（`java.util.concurrent`）包中更高级的锁机制（如`LockSupport`、`ReentrantLock`）是如何解决这些问题的。我们将通过简单的比喻和代码示例，帮助你理解这些核心概念。

## 经典同步机制：synchronized

`synchronized`是Java中最基本的互斥锁。它的本质是将并发执行的问题，通过加锁的方式转变为序列化执行，从而保证线程安全。

上一节我们介绍了课程概述，本节中我们来看看`synchronized`的基本原理。

`synchronized`后面跟一个对象，这个对象被当作“锁”来使用。你可以想象成进入一个厕所，需要先锁上门。门上的那把锁就是这个对象。

```java
synchronized (lockObject) {
    // 需要同步执行的代码块
}
```

这段代码意味着：当多个线程都试图执行这段代码时，同一时刻**只能有一个线程**持有`lockObject`这把锁，并执行大括号内的操作。其他线程必须等待，直到锁被释放。这就是**互斥锁**。

互斥锁的本质是：**将并发问题改为序列化执行**。

## wait与notify：线程的等待与唤醒

仅仅有互斥锁有时是不够的。线程在执行过程中，可能需要等待某个条件满足（比如等待数据到达、或队列已满/空），这时就需要`wait()`和`notify()`机制。

上一节我们了解了互斥锁，本节中我们来看看线程间如何协作。

`wait()`和`notify()`必须**在`synchronized`同步块内部调用**，因为它们操作的是锁对象上的等待队列。

*   **`object.wait()`**：**不是让对象等待，而是让当前线程释放锁，并进入该锁对象的等待队列中**，线程状态变为`WAITING`，不再占用CPU。这通常用于条件不满足时，主动让出执行权。
*   **`object.notify()`**：随机唤醒在此锁对象等待队列中的**一个**线程。被唤醒的线程会尝试重新获取锁，获取成功后从`wait()`处继续执行。
*   **`object.notifyAll()`**：唤醒在此锁对象等待队列中的**所有**线程。这些线程会共同竞争锁，谁抢到谁执行。

以下是`wait/notify`的一个简单示例流程：

```java
Object lock = new Object();

// 线程A
new Thread(() -> {
    synchronized (lock) {
        System.out.println("线程A持有锁，开始等待...");
        try {
            lock.wait(); // 释放锁，进入等待队列
        } catch (InterruptedException e) {
            e.printStackTrace();
        }
        System.out.println("线程A被唤醒，继续执行。");
    }
}).start();

// 主线程
Thread.sleep(1000); // 确保线程A先执行并wait
synchronized (lock) {
    System.out.println("主线程持有锁，唤醒一个线程。");
    lock.notify(); // 唤醒线程A
}
// 主线程退出同步块，释放锁。线程A竞争到锁后继续执行。
```

**核心区别：`wait()`会释放锁，而自旋（如CAS）或简单的循环会持续占用CPU。**

## 经典同步机制的局限性

虽然`synchronized`和`wait/notify`是基础，但它们存在一些明显的缺点，使得在复杂场景下编程比较麻烦。

上一节我们学习了`wait/notify`的用法，本节中我们来看看它们有哪些不足。

以下是经典同步机制的几个主要问题：

1.  **调用不够灵活**：`notify()`无法指定唤醒某个或某类特定的线程，只能随机唤醒一个或全部唤醒。这在“生产者-消费者”等多条件场景中，可能导致“惊群效应”或无效唤醒，编程时通常需要配合`while`循环反复检查条件。
2.  **只支持非公平锁**：`synchronized`的锁默认是**非公平**的。新来的线程会直接尝试“插队”抢锁，而不是老老实实去队列末尾排队。虽然通常效率更高，但无法满足需要严格顺序执行的场景。
3.  **必须持有锁才能操作**：调用`wait()`和`notify()`的前提是当前线程必须已经持有了对应的锁，这增加了编程的复杂度。
4.  **功能单一**：不支持尝试获取锁（`tryLock`）、超时获取锁、可中断的获取过程等高级功能。

## JUC锁的演进：LockSupport

为了解决上述问题，Java在JUC包中提供了更强大的并发工具。我们先看一个非常基础的类：`LockSupport`。

上一节我们讨论了经典机制的局限，本节中我们来看看JUC提供的一个更灵活的线程阻塞工具。

`LockSupport`提供了线程阻塞和唤醒的**基本能力**，且**不需要在同步块中**进行。它的核心是两个方法：

*   `LockSupport.park()`：阻塞**当前线程**。
*   `LockSupport.unpark(Thread thread)`：唤醒**指定的线程**。

```java
Thread t = new Thread(() -> {
    System.out.println("子线程即将被阻塞");
    LockSupport.park(); // 当前线程阻塞在此
    System.out.println("子线程被唤醒");
});
t.start();

Thread.sleep(1000);
System.out.println("主线程唤醒子线程");
LockSupport.unpark(t); // 精准唤醒线程t
```

![](img/870a16fc3bd85b17ba176bcb51c3b74e_1.png)

**`LockSupport`的优势**：
*   **精准唤醒**：可以唤醒指定的线程。
*   **无需锁**：调用`park/unpark`前不需要先获得某个锁，更简单。
*   **许可证机制**：`unpark`可以在`park`之前调用，使得后续的`park`操作立即返回，不会死锁。

![](img/870a16fc3bd85b17ba176bcb51c3b74e_3.png)

## JUC锁的演进：ReentrantLock

`LockSupport`是基础工具，而`ReentrantLock`则是一个功能完整的、可替代`synchronized`的互斥锁实现。

上一节我们介绍了灵活的`LockSupport`，本节中我们来看看功能更全面的`ReentrantLock`。

`ReentrantLock`解决了`synchronized`的大部分痛点：

*   **可指定公平/非公平**：构造函数传入`true`即可创建公平锁。
*   **可尝试获取锁**：`tryLock()`方法尝试获取锁，立即返回成功或失败，不会阻塞。
*   **可超时获取锁**：`tryLock(long time, TimeUnit unit)`支持超时等待。
*   **可中断的锁获取**：`lockInterruptibly()`方法在等待锁的过程中可以响应中断。
*   **多个条件队列**：可以通过`newCondition()`创建多个`Condition`对象，实现更精细的线程等待/唤醒（例如，让生产者只唤醒消费者）。

以下是`ReentrantLock`配合`Condition`实现生产者-消费者的简单示意：

```java
ReentrantLock lock = new ReentrantLock();
Condition notFull = lock.newCondition(); // 队列“未满”条件
Condition notEmpty = lock.newCondition(); // 队列“非空”条件

// 生产者
lock.lock();
try {
    while (queue.isFull()) {
        notFull.await(); // 在“未满”条件上等待，释放锁
    }
    // 生产数据...
    notEmpty.signal(); // 生产后，只唤醒等待“非空”条件的消费者
} finally {
    lock.unlock();
}

// 消费者
lock.lock();
try {
    while (queue.isEmpty()) {
        notEmpty.await(); // 在“非空”条件上等待
    }
    // 消费数据...
    notFull.signal(); // 消费后，只唤醒等待“未满”条件的生产者
} finally {
    lock.unlock();
}
```

## 总结

本节课中我们一起学习了Java并发编程中锁的演进过程。

我们从最经典的**`synchronized`互斥锁**和**`wait/notify`等待通知机制**出发，理解了它们通过锁对象和内置队列实现线程同步与协作的基本原理。同时，我们也认识到它们在**灵活性**（无法指定唤醒）、**功能性**（仅非公平、无超时尝试）和**易用性**（必须持有锁）上的局限。

接着，我们初步探讨了JUC包提供的更优解决方案：
1.  **`LockSupport`**：提供了更基础的、无需锁的线程阻塞与精准唤醒能力。
2.  **`ReentrantLock`**：作为一个功能完整的锁实现，提供了公平/非公平选择、尝试锁、超时锁、可中断锁以及**多个条件变量**等高级特性，极大地提升了复杂并发场景下的编程控制力。

![](img/870a16fc3bd85b17ba176bcb51c3b74e_5.png)

正是这些改进，使得JUC锁在应对复杂多变的并发需求时，比经典的`synchronized`“牛一点儿”。理解这些差异和演进思路，是掌握Java高并发编程的关键一步。