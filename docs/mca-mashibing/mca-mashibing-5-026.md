# 026：ReentrantLock详解 🔒

在本节课中，我们将要学习Java并发编程中的一个重要工具——`ReentrantLock`。我们将了解它是什么、它与`synchronized`的区别、它的核心特性以及如何使用它。通过对比和代码示例，我们将掌握`ReentrantLock`的基本用法和原理。

---

## 概述

`ReentrantLock`是Java并发包`java.util.concurrent.locks`中的一个类，它可以作为`synchronized`关键字的替代方案。它提供了更灵活的锁机制，例如公平锁、可中断的锁获取以及多个条件队列。

---

## ReentrantLock的核心特点

上一节我们介绍了`ReentrantLock`的基本概念，本节中我们来看看它的几个核心特点。

以下是`ReentrantLock`的主要特性：

1.  **可以是公平锁**：`ReentrantLock`的构造函数可以接受一个`boolean`参数，当设置为`true`时，表示创建一个公平锁。公平锁意味着锁的获取顺序遵循线程的等待顺序（FIFO），但这受底层调度算法影响。
    ```java
    ReentrantLock fairLock = new ReentrantLock(true); // 公平锁
    ```

2.  **锁获取过程可被中断**：使用`lockInterruptibly()`方法获取锁时，当前线程可以被其他线程中断（`interrupt`）。这是`synchronized`关键字不具备的特性。
    ```java
    try {
        lock.lockInterruptibly();
        // 临界区代码
    } catch (InterruptedException e) {
        // 处理中断
    }
    ```

3.  **支持多个条件队列（Condition）**：这是`ReentrantLock`一个非常强大的特性。一个锁可以关联多个`Condition`对象，每个`Condition`可以看作一个独立的等待队列。

---

## 理解Condition队列

上一节我们提到了`Condition`，本节中我们来深入理解它。

不要把`Condition`简单地理解为“条件”，而应将其理解为一个**等待队列**。当你创建一个`Condition`对象时，就相当于为这把锁创建了一个新的等待队列。

以下是关于`Condition`的关键点：

*   你可以通过`ReentrantLock`的`newCondition()`方法创建多个`Condition`。
*   每个`Condition`可以管理一组特定条件下的线程。例如，可以创建一个“生产者队列”和一个“消费者队列”。
*   当需要唤醒线程时，可以精确地指定唤醒哪个队列中的线程（使用`signal()`或`signalAll()`），而不是像`synchronized`的`notify()`那样随机唤醒。

---

## ReentrantLock代码示例

理解了原理后，我们来看看代码如何编写。代码写起来比较简单。

以下是一个使用`ReentrantLock`和两个`Condition`实现生产者-消费者模型的示例片段：

```java
import java.util.concurrent.locks.Condition;
import java.util.concurrent.locks.ReentrantLock;
import java.util.LinkedList;

public class ProducerConsumerDemo {
    private final ReentrantLock lock = new ReentrantLock();
    // 创建两个条件队列
    private final Condition producerCondition = lock.newCondition();
    private final Condition consumerCondition = lock.newCondition();
    private LinkedList<Object> list = new LinkedList<>();
    private final int MAX = 10;

    public void put(Object obj) {
        lock.lock();
        try {
            while (list.size() == MAX) { // 如果满了
                producerCondition.await(); // 生产者进入等待队列
            }
            list.add(obj);
            consumerCondition.signalAll(); // 唤醒所有消费者
        } catch (InterruptedException e) {
            e.printStackTrace();
        } finally {
            lock.unlock();
        }
    }

    public Object get() {
        lock.lock();
        try {
            while (list.size() == 0) { // 如果空了
                consumerCondition.await(); // 消费者进入等待队列
            }
            Object obj = list.removeFirst();
            producerCondition.signalAll(); // 唤醒所有生产者
            return obj;
        } catch (InterruptedException e) {
            e.printStackTrace();
            return null;
        } finally {
            lock.unlock();
        }
    }
}
```

**代码解释：**
*   `producerCondition.await()`：等同于`synchronized`中的`wait()`，但这里是让当前线程进入**生产者等待队列**。
*   `consumerCondition.signalAll()`：唤醒**消费者等待队列**中的所有线程。
*   如果用`synchronized`实现，所有线程都在同一个等待队列（`this.wait()`），无法进行精细化管理。

![](img/389aaab0c7ec5385dfb5231bca4bf3fe_1.png)

---

![](img/389aaab0c7ec5385dfb5231bca4bf3fe_3.png)

## 与其他概念的辨析

在并发编程中，各种锁的概念层出不穷，名称也可能不统一，理解核心思想即可。

*   **公平锁**：其核心是“进入队列”等待。至于队列是否严格FIFO，则由具体的调度算法（如AQS）决定。
*   **信号量（Semaphore）**：`ReentrantLock`不是信号量。信号量（`Semaphore`）是控制同时访问特定资源线程数量的工具。
*   **无锁（Lock-Free）**：这是另一种并发编程范式（如CAS操作），与`ReentrantLock`这种互斥锁是不同的概念。

学习时，应关注概念的本质，而非纠结于名称。就像有人叫它“便便”，有人叫它“翔”，理解其含义更重要。

---

## 从单机锁到分布式锁

有同学问到分布式锁，这里简单延伸一下。理解了单机锁的本质，有助于理解分布式锁。

分布式锁的本质也是在某个地方（如数据库、Redis、ZooKeeper）进行“上锁”操作，将并发请求序列化。其核心思想与单机锁是一致的。

以下是几种常见的分布式锁实现思路：
*   **数据库锁**：利用数据库的唯一约束或悲观锁、乐观锁来实现。
*   **Redis锁**：使用`SETNX`命令或RedLock算法。
*   **ZooKeeper锁**：利用临时顺序节点实现强一致性的锁。

分布式锁的实现会更复杂，需要综合考虑可用性、安全性和性能。建议先透彻理解单机环境下的锁机制，再逐步学习分布式场景。

---

## 总结

![](img/389aaab0c7ec5385dfb5231bca4bf3fe_5.png)

本节课中我们一起学习了`ReentrantLock`。我们了解了它是`synchronized`的一个功能更丰富的替代品，支持公平锁、可中断锁以及多个`Condition`队列。通过生产者-消费者的代码示例，我们看到了如何利用多个`Condition`对线程进行精细化的等待与唤醒管理。最后，我们讨论了锁的本质，并简单延伸至分布式锁的概念，强调了理解基础原理的重要性。Java并发工具虽然繁多，但学多了就能融会贯通，更容易理解和记忆。