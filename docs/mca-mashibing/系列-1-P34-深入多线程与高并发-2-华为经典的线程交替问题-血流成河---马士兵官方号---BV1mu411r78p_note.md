# 多线程与高并发：P34：华为经典的线程交替问题

在本节课中，我们将要学习一个经典的多线程面试题——线程交替输出问题。我们将探讨多种解决方案，从基础的 `LockSupport` 和 `wait/notify`，到更高级的 `ReentrantLock` 与 `Condition`，以及使用 `TransferQueue` 的巧妙方法。通过对比不同方案，你将深入理解线程同步的核心机制。

---

## 1：问题定义与核心要求

线程交替输出问题要求两个线程严格交替执行。一个线程负责输出数字（1, 2, 3...），另一个线程负责输出字母（a, b, c...）。最终输出必须为 `1a2b3c4d...26z` 的形式。

核心要求是：
*   线程必须交替执行，不能出现连续的数字或字母。
*   不能依赖线程优先级或时间等待（如 `Thread.sleep`、`join`）来解题，这类思路通常是错误的。

---

## 2：解法一：使用 LockSupport

上一节我们明确了问题，本节中我们来看看第一种经典解法——`LockSupport`。`LockSupport` 是 JDK 提供的一个非常底层的线程阻塞工具，其 `park()` 和 `unpark(thread)` 方法可以精确控制线程的暂停与恢复。

它的核心思想是：一个线程通过 `park()` 让自己等待（阻塞），必须由另一个线程通过 `unpark(指定线程)` 将其唤醒。

以下是实现交替输出的关键代码逻辑：

```java
// 线程 t1 负责打印数字
Runnable t1 = () -> {
    for (char c : numArray) {
        System.out.print(c); // 1. 打印数字
        LockSupport.unpark(t2); // 2. 唤醒线程 t2
        LockSupport.park(); // 3. 自己阻塞，等待被 t2 唤醒
    }
};

// 线程 t2 负责打印字母
Runnable t2 = () -> {
    for (char c : charArray) {
        LockSupport.park(); // 1. 先自我阻塞，等待被 t1 唤醒
        System.out.print(c); // 2. 被唤醒后打印字母
        LockSupport.unpark(t1); // 3. 唤醒线程 t1
    }
};
```

**执行流程动画示意：**
1.  `t2` 启动，立即调用 `park()` 自我阻塞。
2.  `t1` 启动，打印“1”，然后 `unpark(t2)` 唤醒 `t2`，接着自己 `park()` 阻塞。
3.  `t2` 被唤醒，打印“a”，然后 `unpark(t1)` 唤醒 `t1`，接着自己 `park()` 阻塞。
4.  如此循环，实现交替。

**需要注意的关键点：**
*   **顺序至关重要**：在 `t1` 中，必须先 `unpark(t2)` 再 `park()`。如果顺序颠倒，`t1` 会先阻塞自己，导致无法执行唤醒 `t2` 的代码，程序死锁。
*   **`unpark` 的“许可”机制**：`unpark` 可以先于 `park` 调用。`unpark` 会为指定线程提供一个“许可”。当该线程后续调用 `park` 时，如果已有“许可”，则会消费掉这个许可并立即继续执行，而不会阻塞。这保证了即使线程启动顺序有微小差异，程序也能正确运行。

---

## 3：解法二：使用 synchronized 与 wait/notify

上一节我们介绍了基于“许可”的 `LockSupport`，本节中我们来看看更传统的 `synchronized` 配合 `wait()` 和 `notify()` 的解法。这是早期面试中最常见的考察点。

其核心思想是：两个线程共享**同一把锁**和一个**等待队列**。线程在持有锁并完成自己的工作后，唤醒（`notify`）对方，然后自己放弃锁并进入等待（`wait`）状态。

以下是实现思路：
1.  两个线程竞争同一把对象锁（例如 `Object lock = new Object()`）。
2.  线程进入 `synchronized(lock)` 代码块。
3.  打印自己的内容。
4.  调用 `lock.notify()` 唤醒在同一个锁上等待的另一个线程。
5.  调用 `lock.wait()` 释放锁，自己进入该锁的等待队列。
6.  被唤醒的线程从 `wait()` 处继续执行，重复步骤3-5。

关键代码结构如下：

```java
final Object lock = new Object();

// 线程 t1
Runnable t1 = () -> {
    synchronized (lock) {
        for (char c : numArray) {
            System.out.print(c);
            lock.notify(); // 唤醒 t2
            try {
                lock.wait(); // 自己等待
            } catch (InterruptedException e) {
                e.printStackTrace();
            }
        }
        lock.notify(); // 循环结束后必须再唤醒一次，确保程序能结束
    }
};

// 线程 t2 代码结构类似
```

**此方案的两个关键问题与解决：**
1.  **顺序问题**：和 `LockSupport` 一样，必须先 `notify()` 再 `wait()`，否则会双双进入等待队列，无人唤醒，导致死锁。
2.  **程序无法终止**：当最后一个元素打印完后，总有一个线程会执行 `wait()` 进入等待，而另一个线程已经结束，无法再唤醒它。因此，在循环结束后，必须再调用一次 `notify()` 来确保等待的线程能被唤醒，从而使程序正常退出。

**`wait/notify` 的局限性**：它们操作的是与锁绑定的**单一等待队列**。`notify()` 只能随机唤醒队列中的一个线程，`notifyAll()` 会唤醒所有线程。我们无法精确地指定唤醒“打印字母的线程”或“打印数字的线程”。这在更复杂的多条件同步场景（如生产者-消费者模型）中会显得力不从心。

---

## 4：解法三：使用 ReentrantLock 与 Condition

上一节我们看到了 `wait/notify` 在精确控制上的不足，本节中我们引入更强大的工具——`ReentrantLock` 和 `Condition`。`Condition` 的本质就是**多个等待队列**。

我们可以为不同的等待条件创建不同的 `Condition` 对象。例如，为本问题创建两个 `Condition`：一个给数字线程等待（`conditionForNum`），一个给字母线程等待（`conditionForChar`）。这样就能实现“唤醒指定队列中的线程”。

以下是核心实现逻辑：

```java
ReentrantLock lock = new ReentrantLock();
Condition conditionForNum = lock.newCondition(); // 数字线程的等待队列
Condition conditionForChar = lock.newCondition(); // 字母线程的等待队列

// 线程 t1 (打印数字)
Runnable t1 = () -> {
    lock.lock();
    try {
        for (char c : numArray) {
            System.out.print(c);
            conditionForChar.signal(); // 精确唤醒字母线程
            conditionForNum.await(); // 自己进入数字线程的队列等待
        }
        conditionForChar.signal(); // 最终唤醒，保证结束
    } catch (InterruptedException e) {
        e.printStackTrace();
    } finally {
        lock.unlock();
    }
};

// 线程 t2 (打印字母) 逻辑对称：先 await，打印后 signal t1
```

**流程比喻**：这就像有两个独立的休息室（等待队列）。`t1` 工作完后，去 `t2` 的休息室叫醒一个人（`conditionForChar.signal()`），然后自己回到 `t1` 的休息室睡觉（`conditionForNum.await()`）。`t2` 同理。实现了精确的、一对一的线程调度。

**`ReentrantLock` 相比 `synchronized` 的优势**：
1.  **可以创建多个 Condition（等待队列）**，实现精确通知。
2.  **可以尝试非阻塞获取锁**（`tryLock()`），获取失败可以去做别的事情。
3.  **可以设置公平锁**，按申请锁的顺序获取。
4.  **锁可以被中断**（`lockInterruptibly()`），等待锁的线程可以响应中断。
5.  **需要手动释放锁**（在 `finally` 中 `unlock()`），更灵活但也更需小心。

---

## 5：解法四：使用 TransferQueue

前面几种解法都围绕“锁”和“等待”展开，本节我们来看一个截然不同的、基于同步队列的巧妙解法——`TransferQueue`。这里以 `LinkedTransferQueue` 为例。

`TransferQueue` 的核心特点是：它是一个**容量为0**的阻塞队列。它不存储元素，只提供一对一的交换场所。主要方法 `transfer(E e)` 和 `take()` 都是阻塞的。
*   `transfer(v)`: 将元素 `v` 交给消费者线程。如果没有消费者在等待，生产者线程就会阻塞，直到有消费者来取走这个元素。
*   `take()`: 获取一个元素。如果没有元素可用，消费者线程就会阻塞，直到有生产者传递元素过来。

我们可以利用这个“交换”特性来解题：让一个线程负责“传递并打印”，另一个线程负责“接收并打印”，形成交叉。

以下是实现代码：

```java
TransferQueue<Character> queue = new LinkedTransferQueue<>();

![](img/eb62e7f1c11f10e1387fc6fdf5ab5b6d_1.png)

![](img/eb62e7f1c11f10e1387fc6fdf5ab5b6d_3.png)

// 线程 t1: 先传递数字，再取字母打印
Runnable t1 = () -> {
    for (char c : numArray) {
        try {
            queue.transfer(c); // 把数字交给 t2，如果 t2 没来取就阻塞
            System.out.print(queue.take()); // 从队列中取出 t2 传递的字母并打印
        } catch (InterruptedException e) {
            e.printStackTrace();
        }
    }
};

// 线程 t2: 先取数字打印，再传递字母
Runnable t2 = () -> {
    for (char c : charArray) {
        try {
            System.out.print(queue.take()); // 取出 t1 传递的数字并打印
            queue.transfer(c); // 把字母交给 t1
        } catch (InterruptedException e) {
            e.printStackTrace();
        }
    }
};
```

**执行流程**：
1.  `t1` 启动，执行 `transfer(‘1’)`，此时没有消费者，`t1` 阻塞。
2.  `t2` 启动，执行 `queue.take()`，它取走了 `t1` 传递的 ‘1’ 并打印。然后 `t2` 执行 `transfer(‘a’)`。
3.  `t1` 的 `transfer` 方法返回，接着执行 `queue.take()`，它取走了 `t2` 传递的 ‘a’ 并打印。然后循环继续 `transfer(‘2’)`...
4.  如此，两个线程通过队列互相传递数据并打印，完美实现了交替输出。

---

## 6：总结与扩展

本节课中我们一起学习了华为经典的线程交替输出问题的四种主流解法。

我们来回顾一下：
1.  **`LockSupport`**：最底层灵活，基于“许可”机制，代码简洁，但需要仔细处理 `park/unpark` 的顺序。
2.  **`synchronized + wait/notify`**：最经典的 JVM 内置锁机制，但只能操作一个等待队列，无法精确通知，且需注意程序终止条件。
3.  **`ReentrantLock + Condition`**：功能强大的显式锁，通过多个 `Condition` 实现精确的线程调度，是解决复杂同步问题的首选。
4.  **`TransferQueue`**：一种无锁（从使用者角度看）的同步队列方案，利用容量为0的队列实现线程间数据交换，思路新颖。

**扩展思考**：
如果问题变为**三个线程交替打印 A、B、C**，循环多次，该如何解决？
*   使用 `ReentrantLock` 搭配**三个** `Condition` 是最清晰的解决方案。每个线程有自己专属的等待队列，当前线程打印完后，精确唤醒下一个线程，自己则进入专属队列等待。
*   这充分体现了 `Condition` 在管理多条件、多线程同步时的强大优势。

![](img/eb62e7f1c11f10e1387fc6fdf5ab5b6d_5.png)

掌握这些不同的同步工具和思想，能够帮助你在面对各种并发编程场景时，选择并设计出最合适、最健壮的解决方案。