# 035：设计小程序验证锁的问题 🔒

![](img/be507a99d82742de66b6c93be0dc4dc9_0.png)

![](img/be507a99d82742de66b6c93be0dc4dc9_1.png)

在本节课中，我们将通过设计几个小程序来验证多线程编程中关于锁的几个关键概念。我们将分析程序输出中的问题，并探讨如何通过加锁来解决这些问题，同时理解同步与非同步方法的关系。

---

## 分析小程序输出问题

上一节我们介绍了多线程的基本概念，本节中我们来看看一个具体的小程序，分析其输出是否存在问题。

```java
// 示例代码：一个简单的计数器
public class Counter {
    private int count = 10;

    public void decrement() {
        count--;
        System.out.println(count);
    }
}
```

这个小程序的主要问题有两个：
1.  变量 `count` 没有使用 `volatile` 关键字修饰，可能导致一个线程修改后，另一个线程无法立即看到最新值。
2.  更关键的问题是，`count--` 和 `System.out.println(count)` 这两个操作不是原子的。如果一个线程将 `count` 从 10 减到 9，但在它输出之前，另一个线程又将 `count` 从 9 减到了 8，那么第一个线程最终会输出 8 而不是 9。

为了解决这些问题，我们需要进行同步。以下是修正方法：
*   为 `count` 变量添加 `volatile` 关键字，保证可见性。
*   更关键的是，在 `decrement` 方法上添加 `synchronized` 关键字，保证减法和输出操作的原子性。

**一个重要的知识点**：添加了 `synchronized` 后，就不需要再添加 `volatile` 了，因为 `synchronized` 关键字既保证了原子性，也保证了可见性。

---

## 验证同步与非同步方法的调用

理解了基本的同步问题后，我们来看一个更深入的问题：一个对象的同步方法和非同步方法是否可以同时被调用？

![](img/be507a99d82742de66b6c93be0dc4dc9_3.png)

答案是：**可以**。因为线程在调用同步方法（如 `m1`）时需要获取对象锁，而调用非同步方法（如 `m2`）时不需要这把锁。因此，当一个线程持有锁执行 `m1` 时，其他线程完全可以同时执行不需要锁的 `m2` 方法。

为了验证这个理论，我们可以设计一个小程序进行模拟。这种通过编程验证理论的能力非常重要，它能帮助你更深刻地理解知识，而不仅仅是记住结论。

以下是验证程序的思路：
*   `m1` 是一个同步方法，内部会打印开始标记，睡眠一段时间，再打印结束标记。
*   `m2` 是一个非同步方法，内部会打印自己的标记。
*   启动两个线程，`t1` 调用 `m1`，`t2` 调用 `m2`。
*   如果 `m2` 的输出出现在 `m1` 开始和结束之间，就证明两者可以同时执行。

```java
public class SyncAndNonSync {
    public synchronized void m1() {
        System.out.println("m1 start");
        try {
            Thread.sleep(10000);
        } catch (InterruptedException e) {
            e.printStackTrace();
        }
        System.out.println("m1 end");
    }

    public void m2() {
        try {
            Thread.sleep(5000);
        } catch (InterruptedException e) {
            e.printStackTrace();
        }
        System.out.println("m2");
    }
}
```

![](img/be507a99d82742de66b6c93be0dc4dc9_5.png)

运行这个程序，你会看到 `m2` 在 `m1 start` 之后、`m1 end` 之前输出，从而验证了我们的结论。

![](img/be507a99d82742de66b6c93be0dc4dc9_7.png)

![](img/be507a99d82742de66b6c93be0dc4dc9_8.png)

---

![](img/be507a99d82742de66b6c93be0dc4dc9_10.png)

## 脏读问题与业务加锁策略

现在，我们来看一个更贴近实际业务的例子：银行账户。我们给账户的写方法（`set`）加锁，但读方法（`get`）不加锁，这样会有什么问题吗？

这取决于具体的业务逻辑是否允许。如果不允许客户读到中间的不一致数据，那么就有问题，这个问题被称为 **脏读**。

我们可以通过以下实验模拟脏读：
1.  写方法 `set` 中，先设置账户名，然后睡眠一段时间，再设置余额。
2.  在线程 A 执行 `set` 方法的睡眠期间，线程 B 调用不加锁的 `get` 方法读取余额。
3.  此时线程 B 可能读到余额的初始默认值（例如 0），而不是最终设置的值（例如 100）。

```java
public class Account {
    String name;
    double balance;

    public synchronized void set(String name, double balance) {
        this.name = name;
        try {
            Thread.sleep(2000); // 模拟耗时操作
        } catch (InterruptedException e) {
            e.printStackTrace();
        }
        this.balance = balance;
    }

    public double getBalance(String name) {
        return this.balance; // 此方法未同步
    }
}
```

如果想解决脏读问题，方法很简单：给读方法 `getBalance` 也加上 `synchronized` 关键字。

**核心原则**：加锁会显著降低程序性能（可能相差百倍）。因此，在业务逻辑允许的情况下，应尽量避免不必要的加锁。如果业务允许短暂的脏读，那么读方法就不必加锁；如果不允许，则必须加锁以保证数据一致性。

---

## 总结

![](img/be507a99d82742de66b6c93be0dc4dc9_12.png)

本节课中我们一起学习了如何通过设计小程序来验证多线程中的锁机制：
1.  我们分析了非原子操作导致的输出错乱问题，并通过 `synchronized` 解决了它。
2.  我们验证了同步方法和非同步方法可以同时被调用，因为后者不需要获取锁。
3.  我们探讨了“脏读”现象，理解了是否对读方法加锁取决于具体的业务需求，并应遵循“能不加锁就不加锁”的性能优化原则。

![](img/be507a99d82742de66b6c93be0dc4dc9_14.png)

通过动手编写验证程序，你可以更牢固地掌握这些理论知识，并培养出解决实际问题的能力。