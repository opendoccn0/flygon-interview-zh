# 035：ReentrantLock 🧵

在本节课中，我们将要学习一种新型的锁——`ReentrantLock`。我们将从它的基本用法开始，逐步探讨其相较于传统`synchronized`锁的优势，包括尝试加锁、可中断锁以及公平锁等特性。课程内容力求简单直白，让初学者能够轻松理解。

---

## 可重入锁的概念 🔄

上一节我们介绍了`synchronized`，本节中我们来看看什么是“可重入锁”。

可重入锁是指，当一个线程已经持有一把锁时，它可以再次请求并成功获得同一把锁。这个概念非常重要，因为`synchronized`本身就是一种可重入锁。例如，在一个`synchronized`方法内部调用另一个`synchronized`方法时，线程不会因为自己已经持有锁而被阻塞。

**代码示例：**
```java
synchronized void m1() {
    // ... 执行一些操作
    m2(); // 调用另一个synchronized方法
}

synchronized void m2() {
    // ... 执行一些操作
}
```
在上述代码中，线程在`m1`中已经持有`this`对象的锁，当它进入`m2`时，可以再次获得同一把锁，这就是可重入性。如果锁不可重入，`m2`将永远无法执行，导致程序死锁。

---

## ReentrantLock 基础用法 🔧

了解了可重入的概念后，我们来看`ReentrantLock`的基本用法。它可以完全替代`synchronized`。

使用`ReentrantLock`时，需要手动进行加锁(`lock`)和解锁(`unlock`)。与`synchronized`自动释放锁不同，`ReentrantLock`的解锁必须写在`finally`块中，以确保锁最终被释放，避免死锁。

**代码示例：**
```java
ReentrantLock lock = new ReentrantLock();

![](img/0836068c97241e099128662a80e265af_1.png)

![](img/0836068c97241e099128662a80e265af_3.png)

void m1() {
    lock.lock();
    try {
        // ... 需要同步的代码
    } finally {
        lock.unlock(); // 确保解锁
    }
}
```

![](img/0836068c97241e099128662a80e265af_5.png)

---

## 优势一：尝试加锁（tryLock）⏱️

`synchronized`在获取不到锁时会一直等待。而`ReentrantLock`提供了`tryLock()`方法，允许我们尝试获取锁，并可以指定等待时间。

以下是`tryLock`的使用方法：
*   `tryLock()`: 尝试获取锁，获取不到立即返回`false`。
*   `tryLock(long time, TimeUnit unit)`: 在指定时间内尝试获取锁。

![](img/0836068c97241e099128662a80e265af_7.png)

![](img/0836068c97241e099128662a80e265af_9.png)

**代码示例：**
```java
ReentrantLock lock = new ReentrantLock();

void m2() {
    boolean locked = false;
    try {
        // 尝试在5秒内获取锁
        locked = lock.tryLock(5, TimeUnit.SECONDS);
        if (locked) {
            System.out.println("成功获取到锁");
            // ... 执行同步代码
        } else {
            System.out.println("在指定时间内未获取到锁，执行其他逻辑");
        }
    } catch (InterruptedException e) {
        e.printStackTrace();
    } finally {
        if (locked) {
            lock.unlock();
        }
    }
}
```

---

## 优势二：可中断锁（lockInterruptibly）🚫

`synchronized`在等待锁时，线程会一直阻塞，无法被中断。`ReentrantLock`的`lockInterruptibly()`方法允许在等待锁的过程中响应中断。

![](img/0836068c97241e099128662a80e265af_11.png)

当一个线程调用`lockInterruptibly()`等待锁时，如果被其他线程中断（调用`interrupt()`），它会抛出`InterruptedException`并停止等待。

![](img/0836068c97241e099128662a80e265af_13.png)

**代码示例：**
```java
ReentrantLock lock = new ReentrantLock();

Thread t1 = new Thread(() -> {
    lock.lock();
    try {
        Thread.sleep(Integer.MAX_VALUE); // 长时间持有锁
    } catch (InterruptedException e) {
        e.printStackTrace();
    } finally {
        lock.unlock();
    }
});

![](img/0836068c97241e099128662a80e265af_15.png)

Thread t2 = new Thread(() -> {
    try {
        // 可中断地等待锁
        lock.lockInterruptibly();
        try {
            System.out.println("t2 获得了锁");
        } finally {
            lock.unlock();
        }
    } catch (InterruptedException e) {
        System.out.println("t2 在等待锁时被中断");
    }
});

![](img/0836068c97241e099128662a80e265af_17.png)

![](img/0836068c97241e099128662a80e265af_19.png)

t1.start();
Thread.sleep(100); // 确保t1先拿到锁
t2.start();
Thread.sleep(1000);
t2.interrupt(); // 中断t2的等待
```

---

![](img/0836068c97241e099128662a80e265af_21.png)

## 优势三：公平锁与非公平锁 ⚖️

![](img/0836068c97241e099128662a80e265af_23.png)

`synchronized`只支持非公平锁。`ReentrantLock`的构造函数可以指定是否创建公平锁。

*   **非公平锁（默认）**：当锁被释放时，所有正在等待的线程和新来的线程一起竞争锁。新来的线程有可能“插队”成功。这能提高吞吐量，但可能导致某些线程长时间等待。
*   **公平锁**：当锁被释放时，锁会优先分配给等待时间最长的线程（即等待队列的头节点）。新来的线程会先检查队列，如果队列不为空，则进入队列尾部排队。

**代码示例：**
```java
// 创建公平锁
ReentrantLock fairLock = new ReentrantLock(true);
// 创建非公平锁（默认）
ReentrantLock unfairLock = new ReentrantLock(false);
```

公平锁保证了线程获取锁的顺序性，但通常会降低程序的整体吞吐量。非公平锁虽然可能导致“饥饿”，但性能更高。

---

## 与 synchronized 的对比 📊

通过前面的学习，我们可以总结`ReentrantLock`与`synchronized`的主要区别：

![](img/0836068c97241e099128662a80e265af_25.png)

![](img/0836068c97241e099128662a80e265af_27.png)

| 特性 | `ReentrantLock` | `synchronized` |
| :--- | :--- | :--- |
| **实现机制** | 基于AQS（AbstractQueuedSynchronizer），使用CAS操作 | JVM内置的监视器锁（Monitor） |
| **锁的获取** | 可尝试获取(`tryLock`)、可中断获取(`lockInterruptibly`) | 只能阻塞等待 |
| **公平性** | 可指定为公平锁或非公平锁 | 仅支持非公平锁 |
| **锁的释放** | 必须手动在`finally`中调用`unlock()` | 自动释放（代码块或方法执行完毕） |
| **条件变量** | 可绑定多个`Condition`对象，实现精细的线程通信 | 只有一个等待队列（`wait/notify`） |

---

![](img/0836068c97241e099128662a80e265af_29.png)

## 总结 🎯

本节课中我们一起学习了`ReentrantLock`。我们从可重入锁的基本概念出发，学习了`ReentrantLock`的基础用法，并重点探讨了它比`synchronized`更强大的三个特性：尝试加锁(`tryLock`)、可中断锁(`lockInterruptibly`)以及公平锁/非公平锁的指定。最后，我们对比了`ReentrantLock`与`synchronized`的异同。`ReentrantLock`提供了更灵活的锁控制机制，是处理复杂并发场景的有力工具。