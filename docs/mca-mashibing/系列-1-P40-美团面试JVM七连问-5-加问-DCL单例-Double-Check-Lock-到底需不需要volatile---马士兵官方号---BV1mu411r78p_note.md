# JVM面试精讲：P40：DCL单例模式中volatile关键字必要性详解 🔍

在本节课中，我们将深入探讨一个经典的Java面试题：在双重检查锁定（Double-Checked Locking, DCL）实现单例模式时，为什么必须为单例实例变量添加`volatile`关键字。我们将通过一个多线程场景下的指令重排序问题，来揭示不加`volatile`可能导致的隐蔽Bug。

---

## 场景复现与问题引入

首先，我们来看一段典型的DCL单例模式代码：

```java
public class Singleton {
    private static Singleton instance; // 注意：这里没有 volatile

    private Singleton() {}

    public static Singleton getInstance() {
        if (instance == null) { // 第一次检查
            synchronized (Singleton.class) {
                if (instance == null) { // 第二次检查
                    instance = new Singleton(); // 问题所在
                }
            }
        }
        return instance;
    }
}
```

假设有两个线程（Thread-1和Thread-2）同时执行`getInstance()`方法。

*   Thread-1首先进入，发现`instance`为`null`，成功获取锁，再次检查`instance`仍为`null`，于是开始执行`new Singleton()`。
*   在Java中，创建一个对象（`instance = new Singleton()`）并非一个原子操作，它大致由三个步骤构成：
    1.  **`new`**：在堆内存中分配对象所需空间，并将成员变量设置为默认值（如`int m = 0`）。
    2.  **`invokespecial`**：调用构造方法，执行初始化逻辑（如`m = 8`）。
    3.  **`astore`**：将堆内存中对象的引用地址赋值给栈上的变量`instance`。

## 指令重排序引发的中间状态暴露

上一节我们介绍了对象创建的三个步骤。本节中我们来看看，当编译器和处理器为了优化性能，可能会对这三个步骤进行**指令重排序**。

*   在Thread-1执行`new Singleton()`时，可能发生指令重排序。原本的顺序是1->2->3，但重排序后可能变为1->3->2。
*   这意味着，Thread-1可能**先将一个未完全初始化（只执行了`new`，未执行`invokespecial`构造方法）的对象的引用赋值给了`instance`变量**，然后再去调用构造方法。
*   此时，`instance`变量已经**不再为`null`**，但它指向的是一个“半成品”对象（例如，其成员变量`m`的值仍是默认值0，而非构造方法中设定的8）。

## 外部线程读取到中间状态

现在，我们来看这个“半成品”状态如何被其他线程访问到。

*   就在Thread-1刚执行完`astore`（步骤3），但还未执行`invokespecial`（步骤2）的瞬间，Thread-2开始执行。
*   Thread-2执行第一次检查`if (instance == null)`。由于`instance`已经被Thread-1赋值（指向了半成品对象），所以判断结果为**`false`**。
*   于是，Thread-2直接跳过同步块，`return instance`。**Thread-2拿到并开始使用的是一个尚未完成初始化的对象**。这可能导致程序出现不可预知的行为（例如，读到`m=0`而不是预期的`m=8`）。

![](img/81498329cd1b72f75061f1a7134096b7_1.png)

## 对关键疑问的解答

有同学可能会质疑：`synchronized`不是保证了同步吗？为什么锁内的中间状态会被锁外的线程读到？

![](img/81498329cd1b72f75061f1a7134096b7_3.png)

以下是针对这个核心疑问的两点解答：

1.  **`synchronized`块内部能否指令重排序？**
    **可以。** 指令重排序的基本原则是“不影响单线程程序的最终一致性”。在`new Singleton()`这个操作中，只要最终对象被完整创建，中间步骤（分配内存、调用构造方法、赋值引用）的交换顺序，在单线程视角下结果是一样的。因此，JVM和处理器有权在`synchronized`块内部进行这些重排序优化。

![](img/81498329cd1b72f75061f1a7134096b7_5.png)

2.  **`synchronized`块内的中间状态能否被外部代码读到？**
    **可以。** `synchronized`关键字确保的是**多个线程竞争同一把锁时，对共享变量访问的互斥性**。它保证了一个线程释放锁后，其对共享内存的修改对**下一个获取同一把锁的线程**是可见的。
    *   然而，在DCL场景下，Thread-2执行的是**锁外**的第一次空值检查（`if (instance == null)`）。这段代码**并没有获取锁**。
    *   对于没有获取锁的线程（Thread-2），JMM（Java内存模型）并不保证它能立即看到持有锁的线程（Thread-1）在锁内**所有中间状态**的变化。因此，Thread-2完全有可能在Thread-1完成对象初始化之前，就看到了被重排序后提前写入的`instance`引用。

**核心矛盾在于：一个线程在锁内创建对象，另一个线程在锁外读取引用。锁的“可见性”保证在这“一内一外”的访问模式下失效了。**

![](img/81498329cd1b72f75061f1a7134096b7_7.png)

![](img/81498329cd1b72f75061f1a7134096b7_9.png)

## `volatile`关键字的作用

那么，如何解决这个问题呢？答案就是为`instance`变量添加`volatile`关键字。

```java
private static volatile Singleton instance; // 添加 volatile
```

![](img/81498329cd1b72f75061f1a7134096b7_11.png)

`volatile`关键字在此处提供了两大保障：

1.  **禁止指令重排序**：通过插入**内存屏障**（Memory Barrier），`volatile`会禁止JVM和处理器对`instance = new Singleton()`这一写操作与其前后的其他指令进行重排序。这就确保了对象的**初始化完成**一定发生在**引用赋值**之前，从根本上杜绝了“半成品”对象被发布出去的可能。
2.  **保证可见性**：对一个`volatile`变量的写操作，会立即刷新到主内存；对一个`volatile`变量的读操作，会从主内存中读取最新值。这确保了Thread-1一旦完成对`instance`的赋值，Thread-2能立刻看到最新的、完全初始化后的对象引用。

**结论：在DCL单例模式中，`instance`变量必须用`volatile`修饰，主要目的是利用其“禁止指令重排序”的特性，防止其他线程获取到未初始化完全的对象实例，确保线程安全。**

---

![](img/81498329cd1b72f75061f1a7134096b7_13.png)

## 总结

本节课中我们一起学习了DCL单例模式中一个隐蔽的线程安全问题。我们通过剖析对象实例化的多步过程，以及可能发生的指令重排序，演示了不加`volatile`关键字时，其他线程可能访问到“半成品”对象的风险。同时，我们澄清了`synchronized`在“锁内-锁外”访问模式下的可见性局限。最终，我们明确了`volatile`关键字通过**禁止指令重排序**和**保证可见性**两大机制，是修复DCL单例模式线程安全缺陷的必要条件。理解这一原理，对于深入掌握Java并发编程和JMM至关重要。