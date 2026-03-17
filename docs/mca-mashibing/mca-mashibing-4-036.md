# 036：锁的可重入属性 🔄

在本节课中，我们将要学习 `synchronized` 关键字的一个重要属性——**可重入性**。理解这个概念对于正确使用 `synchronized` 进行线程同步至关重要。

![](img/31e5a357e8140acbd9823b8818652bc5_1.png)

---

上一节我们介绍了 `synchronized` 的基本用法，本节中我们来看看它的另一个核心属性：**可重入**。

可重入是指，当一个线程已经持有了某个对象的锁时，它可以再次请求并获得**同一个对象**的锁。这意味着，在同一个线程内，一个同步方法可以调用另一个需要相同锁的同步方法，而不会发生死锁。

以下是可重入锁的核心概念：
*   **锁对象**：`synchronized` 锁定的是指定的对象（例如 `this`）。
*   **重入计数**：JVM 会为每个锁对象维护一个计数器。线程第一次获得锁时，计数器为1。每当该线程再次进入一个需要同一把锁的同步块时，计数器就加1。退出同步块时，计数器减1。当计数器减为0时，锁被释放。

---

为了更清晰地理解，我们来看一个具体的例子。假设我们有两个同步方法 `m1` 和 `m2`，它们都锁定同一个对象（例如 `this`）。

![](img/31e5a357e8140acbd9823b8818652bc5_3.png)

```java
public class ReentrantDemo {
    public synchronized void m1() {
        System.out.println("m1 start");
        // 在 m1 内部调用另一个同步方法 m2
        m2();
        System.out.println("m1 end");
    }

    public synchronized void m2() {
        System.out.println("m2");
    }
}
```

![](img/31e5a357e8140acbd9823b8818652bc5_5.png)

![](img/31e5a357e8140acbd9823b8818652bc5_7.png)

以下是执行流程分析：
1.  线程 `T` 调用 `m1()`，成功获取 `this` 对象的锁，锁计数器变为1。
2.  在 `m1()` 内部调用 `m2()`。
3.  `m2()` 也需要获取 `this` 对象的锁。由于是同一个线程 `T` 在请求，JVM 发现锁的持有者就是当前线程，于是允许其进入，并将锁计数器加1（变为2）。
4.  `m2()` 执行完毕退出，锁计数器减1（变回1）。
5.  `m1()` 执行完毕退出，锁计数器减1（变为0），锁被完全释放。

![](img/31e5a357e8140acbd9823b8818652bc5_9.png)

如果 `synchronized` 不是可重入的，那么在第3步，线程 `T` 在 `m1()` 内部调用 `m2()` 时，会因为无法再次获得自己已持有的锁而永久等待，从而导致**死锁**。

---

![](img/31e5a357e8140acbd9823b8818652bc5_11.png)

![](img/31e5a357e8140acbd9823b8818652bc5_13.png)

另一个常见的场景是**父子类继承**中的同步方法重写。这进一步说明了可重入的必要性。

```java
class Parent {
    public synchronized void method() {
        System.out.println("Parent method");
    }
}

class Child extends Parent {
    @Override
    public synchronized void method() {
        System.out.println("Child method");
        // 调用父类的同步方法
        super.method();
    }
}
```

以下是关键点分析：
*   当通过子类对象调用 `child.method()` 时，锁定的对象是 `child`（即 `this`）。
*   在子类方法内部调用 `super.method()` 时，父类方法上的 `synchronized` 锁定的同样是 `this` 对象，也就是子类实例 `child`。
*   由于是同一个线程请求同一把锁（`child` 对象），可重入机制允许这次调用。如果不可重入，这里也会发生死锁。

![](img/31e5a357e8140acbd9823b8818652bc5_15.png)

---

![](img/31e5a357e8140acbd9823b8818652bc5_17.png)

本节课中我们一起学习了 `synchronized` 锁的**可重入**属性。我们了解到，可重入锁允许同一个线程多次获取自己已经持有的锁，其内部通过一个计数器来管理锁的状态。这个特性是 `synchronized` 能够正常工作的基础，它避免了在同一个线程内调用链中因锁竞争而产生的死锁问题，尤其是在方法递归调用或父子类方法调用场景下显得尤为重要。