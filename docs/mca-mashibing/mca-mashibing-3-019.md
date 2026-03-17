# 019：设计小程序验证锁的问题 🔐

![](img/5b868acf6b35e688914117ad7cf06aff_0.png)

![](img/5b868acf6b35e688914117ad7cf06aff_1.png)

在本节课中，我们将通过设计几个小程序，来验证和探讨多线程编程中关于`synchronized`锁的几个核心问题，包括可见性、脏读以及同步与非同步方法的调用关系。这些实验将帮助我们更直观地理解锁的行为。

---

## 小程序一：验证可见性与原子性问题

上一节我们介绍了多线程的基本概念，本节中我们来看看一个简单的计数程序可能存在的问题。

以下是小程序 `T005` 的核心逻辑分析：

```java
// 伪代码示意
public class T005 {
    private int count = 10;

    public void run() {
        count--;
        System.out.println(Thread.currentThread().getName() + " count = " + count);
    }
}
```

这个程序主要存在两个问题：

1.  **可见性问题**：一个线程修改了`count`的值后，另一个线程可能无法立即看到这个修改。
2.  **原子性问题**：`count--`这个操作并非原子操作，它包含读取、计算、写入三个步骤。多个线程同时执行时，可能导致最终结果与预期不符。例如，线程A将10减为9但还未输出，线程B又将9减为8，线程A最终输出的结果是8而不是9。

**解决方案**是使用`synchronized`关键字对方法或代码块加锁。

```java
public synchronized void run() {
    count--;
    System.out.println(Thread.currentThread().getName() + " count = " + count);
}
```

`synchronized`**既保证了原子性，也保证了可见性**。因此，如果已经使用了`synchronized`，就**不需要**再额外使用`volatile`关键字来保证可见性。

---

![](img/5b868acf6b35e688914117ad7cf06aff_3.png)

## 小程序二：验证同步与非同步方法可同时调用

理解了基本的锁机制后，我们来看一个更具体的问题：当一个线程正在执行一个同步方法时，其他线程能否同时调用该对象的非同步方法？

答案是**可以**。因为非同步方法不需要获取锁，所以不会受到同步方法持有的锁的影响。

我们可以设计一个小程序来验证这一点。以下是实验设计思路：

1.  方法`m1`是同步方法，其中会休眠较长时间。
2.  方法`m2`是非同步方法，其中会休眠较短时间。
3.  如果`m1`执行时不允许`m2`执行，那么`m2`的输出必须等到`m1`完全执行完毕才会出现。
4.  如果`m2`的输出在`m1`结束前就出现了，则证明两者可以同时运行。

```java
public class T007 {
    public synchronized void m1() {
        System.out.println(Thread.currentThread().getName() + " m1 start...");
        try {
            Thread.sleep(10000);
        } catch (InterruptedException e) {
            e.printStackTrace();
        }
        System.out.println(Thread.currentThread().getName() + " m1 end");
    }

    public void m2() {
        try {
            Thread.sleep(5000);
        } catch (InterruptedException e) {
            e.printStackTrace();
        }
        System.out.println(Thread.currentThread().getName() + " m2 ");
    }

    public static void main(String[] args) {
        T007 t = new T007();
        new Thread(t::m1, "t1").start();
        new Thread(t::m2, "t2").start();
    }
}
```

![](img/5b868acf6b35e688914117ad7cf06aff_5.png)

运行结果会先输出 `t2 m2`，然后才输出 `t1 m1 end`，这清晰地证明了**同步方法和非同步方法是可以同时被调用的**。

![](img/5b868acf6b35e688914117ad7cf06aff_7.png)

![](img/5b868acf6b35e688914117ad7cf06aff_8.png)

> **提示**：养成通过编写小程序来验证并发理论的习惯，是深入理解多线程编程的绝佳途径。

![](img/5b868acf6b35e688914117ad7cf06aff_9.png)

---

## 小程序三：模拟银行账户与脏读问题

现在，我们将锁的概念应用到业务场景中。考虑一个银行账户类，我们给“写”方法（设置余额）加锁，但“读”方法（获取余额）不加锁，这会产生什么问题？

以下是一个账户类的简化模型：

```java
class Account {
    String name;
    double balance;

    public synchronized void set(String name, double balance) {
        this.name = name;
        // 模拟一个耗时的操作，比如网络请求或数据库写入
        try {
            Thread.sleep(2000);
        } catch (InterruptedException e) {
            e.printStackTrace();
        }
        this.balance = balance;
    }

    public /* synchronized */ double getBalance(String name) {
        return this.balance;
    }
}
```

假设我们按以下步骤操作：
1.  线程A调用 `set(“张三”, 100)`，在设置完`name`后进入休眠。
2.  在线程A休眠期间，线程B调用 `getBalance(“张三”)`。
3.  由于`getBalance`方法不需要锁，线程B会立即执行，并读取到`balance`的初始值（例如0），而不是预期的100。

这种现象被称为**脏读**，即读到了中间状态的不一致数据。

这个问题的根源在于：**同步方法和非同步方法可以同时运行**。是否允许脏读取决于业务逻辑。如果业务不允许，解决方案很简单：**给读方法也加上`synchronized`锁**。

```java
public synchronized double getBalance(String name) {
    return this.balance;
}
```

> **原则**：加锁会影响性能。如果业务逻辑允许短暂的数据不一致（脏读），则可以考虑不对读方法加锁，以提升效率；反之，则必须加锁以保证数据一致性。

![](img/5b868acf6b35e688914117ad7cf06aff_11.png)

---

![](img/5b868acf6b35e688914117ad7cf06aff_13.png)

本节课中我们一起学习了如何通过设计小程序来验证多线程中的锁机制。我们探讨了：
1.  **`synchronized`** 如何解决原子性和可见性问题。
2.  同步方法与非同步方法可以**同时执行**的特性。
3.  在业务场景中，对写方法加锁而读方法不加锁可能导致的**脏读**问题及其解决方案。

理解这些基础概念和现象，是构建健壮并发程序的关键。