# 049：CAS与Condition详解 🧵

在本节课中，我们将学习如何不使用现成的阻塞队列，而是自己实现一个线程安全的阻塞队列。我们将探讨两种实现方式：一种是基于`synchronized`和`wait/notify`的传统方法，另一种是使用`ReentrantLock`和`Condition`的更精确控制方法。课程的核心在于理解如何通过CAS（Compare-And-Swap）思想来优化同步，以及`Condition`如何提供比`synchronized`更细粒度的线程等待与唤醒机制。

## 实现阻塞队列的两种思路

![](img/04d924452dc63bdfbfed60fd6482e941_1.png)

上一节我们讨论了阻塞队列的基本概念，本节中我们来看看如何具体实现`put`和`take`方法。一个常见的误区是直接使用另一个现成的阻塞队列来实现，这失去了自己实现的意义。我们的目标是手动实现线程安全的阻塞逻辑。

![](img/04d924452dc63bdfbfed60fd6482e941_3.png)

![](img/04d924452dc63bdfbfed60fd6482e941_5.png)

![](img/04d924452dc63bdfbfed60fd6482e941_7.png)

### 使用synchronized与wait/notify

![](img/04d924452dc63bdfbfed60fd6482e941_9.png)

首先，我们来看一种使用`synchronized`关键字结合`wait()`和`notifyAll()`的实现方式。在这种方法中，我们通过锁来保证同步。

![](img/04d924452dc63bdfbfed60fd6482e941_11.png)

![](img/04d924452dc63bdfbfed60fd6482e941_13.png)

以下是实现阻塞队列`put`和`take`方法的关键步骤：

![](img/04d924452dc63bdfbfed60fd6482e941_15.png)

1.  **`put`方法逻辑**：当队列已满（`count == maxSize`）时，当前生产者线程调用`this.wait()`进入等待状态。当队列不满时，添加元素并递增计数器`count`，然后调用`this.notifyAll()`唤醒所有等待的线程。
2.  **`take`方法逻辑**：当队列为空（`count == 0`）时，当前消费者线程调用`this.wait()`进入等待状态。当队列不空时，取出元素并递减计数器`count`，然后调用`this.notifyAll()`唤醒所有等待的线程。

![](img/04d924452dc63bdfbfed60fd6482e941_17.png)

![](img/04d924452dc63bdfbfed60fd6482e941_19.png)

**注意**：判断条件时必须使用`while`循环，而不是`if`语句。因为线程被唤醒后，需要重新检查条件是否依然满足，防止其他线程在唤醒后、本线程继续执行前改变了状态。

![](img/04d924452dc63bdfbfed60fd6482e941_21.png)

```java
// 伪代码示例
public synchronized void put(T item) throws InterruptedException {
    while (count == maxSize) {
        this.wait();
    }
    // 添加元素
    count++;
    this.notifyAll();
}

public synchronized T take() throws InterruptedException {
    while (count == 0) {
        this.wait();
    }
    // 取出元素
    count--;
    this.notifyAll();
    return item;
}
```

### 使用CAS思想的探讨

![](img/04d924452dc63bdfbfed60fd6482e941_23.png)

![](img/04d924452dc63bdfbfed60fd6482e941_25.png)

我们思考一下，是否可以用CAS（无锁编程）来实现`count`的递增和递减呢？理论上是可以的。

![](img/04d924452dc63bdfbfed60fd6482e941_26.png)

**核心思路**：在`put`操作前，先读取当前的`count`值（例如5）。添加元素后，尝试用CAS将`count`从5更新为6。如果成功，说明在操作过程中没有其他线程干扰。但这种方法实现起来非常复杂，需要处理ABA等问题，对于初学者而言难度较大。

**公式表示CAS操作**：
`CAS(currentValue, expectedValue, newValue)`：如果内存位置`currentValue`的值等于`expectedValue`，那么处理器会自动将该位置值更新为`newValue`，否则不做操作。

### synchronized实现的演示与瑕疵

使用上述`synchronized`方法，我们可以启动多个生产者和消费者线程进行测试。由于`put`和`take`方法本身是同步的，线程会秩序井然地工作。

![](img/04d924452dc63bdfbfed60fd6482e941_28.png)

![](img/04d924452dc63bdfbfed60fd6482e941_30.png)

然而，这种方法存在一个瑕疵：`notifyAll()`会唤醒**所有**正在等待的线程（包括生产者和消费者）。这可能导致不必要的竞争。例如，当队列满时，生产者线程`wait`，然后一个消费者消费后调用`notifyAll()`，这会同时唤醒等待的生产者和其他消费者。被唤醒的生产者线程抢到锁后，会发现队列依然是满的，只能再次`wait`，造成了无效的线程调度。

![](img/04d924452dc63bdfbfed60fd6482e941_32.png)

![](img/04d924452dc63bdfbfed60fd6482e941_34.png)

## 使用ReentrantLock与Condition进行精确控制

![](img/04d924452dc63bdfbfed60fd6482e941_36.png)

为了解决`synchronized`中`notifyAll()`唤醒不精确的问题，我们可以使用`ReentrantLock`和`Condition`。

`Condition`的本质是**多个等待队列**。在`synchronized`中，所有等待的线程都在同一个等待队列里。而`ReentrantLock`可以创建多个`Condition`对象，每个`Condition`管理一个独立的等待队列。

![](img/04d924452dc63bdfbfed60fd6482e941_38.png)

以下是使用`Condition`的实现步骤：

1.  创建两个`Condition`，分别代表生产者等待队列和消费者等待队列。
    ```java
    private Lock lock = new ReentrantLock();
    private Condition producerCondition = lock.newCondition();
    private Condition consumerCondition = lock.newCondition();
    ```
2.  修改`put`方法：当队列满时，调用`producerCondition.await()`，让当前生产者线程进入`producerCondition`的等待队列。添加元素后，调用`consumerCondition.signal()`，只唤醒一个在`consumerCondition`队列中等待的消费者线程。
3.  修改`take`方法：当队列空时，调用`consumerCondition.await()`。取出元素后，调用`producerCondition.signal()`，只唤醒一个在`producerCondition`队列中等待的生产者线程。

![](img/04d924452dc63bdfbfed60fd6482e941_40.png)

![](img/04d924452dc63bdfbfed60fd6482e941_42.png)

```java
// 伪代码示例
public void put(T item) throws InterruptedException {
    lock.lock();
    try {
        while (count == maxSize) {
            producerCondition.await(); // 生产者等待
        }
        // 添加元素
        count++;
        consumerCondition.signal(); // 只唤醒消费者
    } finally {
        lock.unlock();
    }
}

public T take() throws InterruptedException {
    lock.lock();
    try {
        while (count == 0) {
            consumerCondition.await(); // 消费者等待
        }
        // 取出元素
        count--;
        producerCondition.signal(); // 只唤醒生产者
        return item;
    } finally {
        lock.unlock();
    }
}
```

通过这种方式，我们实现了**生产者只唤醒消费者，消费者只唤醒生产者**的精确控制，减少了不必要的线程竞争，提升了效率。

## 总结

![](img/04d924452dc63bdfbfed60fd6482e941_44.png)

本节课中我们一起学习了手动实现线程安全阻塞队列的两种方法。
1.  第一种是基于`synchronized`和`wait/notifyAll`的经典模式，需要注意使用`while`进行条件判断，但其`notifyAll`会带来唤醒不精确的瑕疵。
2.  第二种是基于`ReentrantLock`和`Condition`的改进模式，它通过创建多个等待队列，实现了对线程唤醒的精确控制，是更高效、更专业的并发编程实践。我们还探讨了使用CAS实现的无锁思路，虽然复杂，但代表了高性能并发编程的一个重要方向。