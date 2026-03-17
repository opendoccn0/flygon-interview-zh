# 048：面试题二(1)_synchronized

![](img/e297c99cd87e401e01ce77c6cb9cf205_0.png)

![](img/e297c99cd87e401e01ce77c6cb9cf205_2.png)

在本节课中，我们将要学习如何实现一个**固定容量的同步容器**，并解决经典的生产者-消费者问题。我们将通过编写 `put`、`get` 和 `getCount` 方法，来支持两个生产者线程和十个消费者线程的阻塞调用。

---

## 🧱 问题描述与容器设计

上一节我们介绍了多线程的基本概念，本节中我们来看看如何实现一个线程安全的固定容量容器。

![](img/e297c99cd87e401e01ce77c6cb9cf205_4.png)

题目要求是：设计一个固定容量的同步容器，拥有 `put`（放入）、`get`（取出）和 `getCount`（获取数量）方法。该容器需要支持**2个生产者线程**和**10个消费者线程**的阻塞调用。这是一个典型的生产者-消费者模型，例如一个最多存放10个“馒头”的篮子，生产者放入，消费者取出，容器满时生产者需等待，容器空时消费者需等待。

![](img/e297c99cd87e401e01ce77c6cb9cf205_6.png)

我们使用一个 `LinkedList` 作为底层存储，并设置一个最大容量 `MAX`。

![](img/e297c99cd87e401e01ce77c6cb9cf205_8.png)

```java
private final LinkedList<T> list = new LinkedList<>();
private final int MAX = 10; // 最大容量
private int count = 0; // 当前元素数量
```

---

![](img/e297c99cd87e401e01ce77c6cb9cf205_10.png)

![](img/e297c99cd87e401e01ce77c6cb9cf205_12.png)

## ⚙️ 实现 put 方法

![](img/e297c99cd87e401e01ce77c6cb9cf205_14.png)

现在，我们来实现向容器中添加元素的 `put` 方法。其核心逻辑是：当容器已满时，生产者线程必须等待；当容器未满时，则添加元素并通知消费者线程。

以下是 `put` 方法的实现步骤：

1.  使用 `synchronized` 关键字保证方法执行的原子性。
2.  使用 `while` 循环判断容器是否已满（`count == MAX`）。如果已满，则调用 `wait()` 使当前线程等待。
3.  如果未满，则向链表添加元素，并增加 `count` 计数。
4.  添加完成后，调用 `notifyAll()` 通知所有等待的消费者线程可以来消费了。

```java
public synchronized void put(T t) {
    while (list.size() == MAX) { // 或用 count == MAX
        try {
            this.wait();
        } catch (InterruptedException e) {
            e.printStackTrace();
        }
    }
    list.add(t);
    ++count;
    this.notifyAll(); // 通知消费者线程
}
```

![](img/e297c99cd87e401e01ce77c6cb9cf205_16.png)

**为什么必须使用 `synchronized`？**
因为 `++count` 这个操作并非原子操作。它包含读取、计算、写入三个步骤。如果没有同步保护，两个生产者线程可能同时读到相同的 `count` 值（例如2），然后都将其加1后写回，导致最终 `count` 只变为3，而不是正确的4，造成数据不一致。

**为什么使用 `while` 而不是 `if` 进行条件判断？**
这是为了防止**虚假唤醒**。线程可能在不满足条件的情况下被唤醒，使用 `while` 可以确保被唤醒后再次检查条件，条件满足后才继续执行。

![](img/e297c99cd87e401e01ce77c6cb9cf205_18.png)

---

## ⚙️ 实现 get 方法

接下来，我们实现从容器中取出元素的 `get` 方法。其核心逻辑与 `put` 相反：当容器为空时，消费者线程必须等待；当容器不为空时，则取出元素并通知生产者线程。

以下是 `get` 方法的实现步骤：

1.  同样使用 `synchronized` 关键字保证原子性。
2.  使用 `while` 循环判断容器是否为空（`count == 0`）。如果为空，则调用 `wait()` 使当前线程等待。
3.  如果不为空，则从链表头部移除元素，并减少 `count` 计数。
4.  取出完成后，调用 `notifyAll()` 通知所有等待的生产者线程可以继续生产了。

```java
public synchronized T get() {
    while (list.size() == 0) { // 或用 count == 0
        try {
            this.wait();
        } catch (InterruptedException e) {
            e.printStackTrace();
        }
    }
    T t = list.removeFirst();
    --count;
    this.notifyAll(); // 通知生产者线程
    return t;
}
```

![](img/e297c99cd87e401e01ce77c6cb9cf205_20.png)

**为什么 `get` 方法也需要 `synchronized`？**
原因与 `put` 方法类似。假设一个消费者线程刚刚通过 `removeFirst()` 取走了一个元素，但还没来得及执行 `--count`。此时 `count` 的值仍然是最大值 `MAX`。如果此时一个生产者线程被唤醒，它检查 `count == MAX` 会发现条件为真，于是继续等待，但实际上容器中已经有一个空位了。这会导致线程无法正确协作。

---

## 📝 总结

本节课中我们一起学习了如何实现一个**固定容量的同步容器**来解决生产者-消费者问题。我们重点掌握了：

1.  **核心结构**：使用 `LinkedList` 作为存储，并用 `synchronized` 关键字修饰 `put` 和 `get` 方法，确保在多线程环境下的操作原子性。
2.  **等待/通知机制**：使用 `wait()` 方法在条件不满足时让线程等待，使用 `notifyAll()` 方法在条件改变后通知所有等待的线程。
3.  **循环检查**：使用 `while` 循环而非 `if` 语句来检查条件，以防御线程的虚假唤醒。
4.  **线程安全计数**：通过对 `count` 变量的同步访问，保证了容器当前元素数量的准确性。

![](img/e297c99cd87e401e01ce77c6cb9cf205_22.png)

这种基于 `synchronized` 和 `wait()/notifyAll()` 的实现方式是Java中解决线程间协作问题的经典范式，建议理解并掌握其写法。