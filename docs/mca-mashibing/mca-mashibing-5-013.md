# 013：乱序真的会扰乱“并发”吗？

![](img/7910be287023a01afd11ad96cfc00c94_1.png)

在本节课中，我们将要学习指令重排序在多线程环境下可能引发的严重问题，特别是“this溢出”和“双重检查锁失效”这两个经典案例。我们将通过具体的代码示例，理解为什么需要禁止重排序，并探讨如何解决这些问题。

## 1：this溢出问题详解

上一节我们介绍了指令重排序的基本概念，本节中我们来看看一个由重排序引发的具体问题——“this溢出”。

考虑以下场景：在对象的构造方法中启动一个新线程。如果构造方法中的指令发生重排序，可能导致新线程访问到一个“半初始化”的对象。

![](img/7910be287023a01afd11ad96cfc00c94_3.png)

```java
public class ThisEscapeExample {
    private int num = 8;

    public ThisEscapeExample() {
        new Thread(() -> System.out.println(this.num)).start();
    }
}
```

![](img/7910be287023a01afd11ad96cfc00c94_5.png)

![](img/7910be287023a01afd11ad96cfc00c94_7.png)

在这个例子中，对象创建过程 `new ThisEscapeExample()` 包含三个步骤：
1.  为对象分配内存空间，并设置默认值（`num=0`）。
2.  调用构造方法进行初始化（`num=8`）。
3.  将对象引用 `this` 与分配的内存建立关联。

![](img/7910be287023a01afd11ad96cfc00c94_9.png)

如果步骤2和步骤3发生了重排序，即先建立关联，再调用构造方法。那么新启动的线程可能看到 `this` 指向的对象，但其 `num` 字段的值仍是默认值 `0`，而不是初始化后的 `8`。这就是“this溢出”。

为了防止这个问题，不要在构造方法内部启动线程。正确的做法是：

以下是修改建议：
*   在构造方法中初始化线程对象，但不要启动它。
*   提供一个单独的启动方法（如 `startT()`）来启动线程。

![](img/7910be287023a01afd11ad96cfc00c94_11.png)

```java
public class SafeExample {
    private Thread t;

    public SafeExample() {
        t = new Thread(() -> System.out.println("Thread running"));
    }

    public void startT() {
        t.start();
    }
}
```

## 2：单例模式与双重检查锁

![](img/7910be287023a01afd11ad96cfc00c94_13.png)

理解了this溢出问题后，我们来看一个更复杂、更著名的案例——单例模式的双重检查锁实现。

![](img/7910be287023a01afd11ad96cfc00c94_15.png)

![](img/7910be287023a01afd11ad96cfc00c94_17.png)

![](img/7910be287023a01afd11ad96cfc00c94_19.png)

![](img/7910be287023a01afd11ad96cfc00c94_21.png)

单例模式要求一个类只能创建一个实例。一种常见的“懒加载”实现如下，但它存在并发问题：

![](img/7910be287023a01afd11ad96cfc00c94_23.png)

![](img/7910be287023a01afd11ad96cfc00c94_25.png)

```java
public class Singleton {
    private static Singleton instance;

    public static Singleton getInstance() {
        if (instance == null) { // 第一次检查
            synchronized (Singleton.class) {
                if (instance == null) { // 第二次检查
                    instance = new Singleton(); // 问题所在！
                }
            }
        }
        return instance;
    }
}
```

![](img/7910be287023a01afd11ad96cfc00c94_27.png)

这段代码被称为“双重检查锁”（Double-Checked Locking, DCL）。外层检查是为了提高效率，避免每次调用都进行加锁。内层检查是为了防止在首次创建时，多个线程同时通过外层检查后创建多个实例。

![](img/7910be287023a01afd11ad96cfc00c94_29.png)

然而，问题出在 `instance = new Singleton();` 这一行。这并非一个原子操作，它同样包含三个步骤：
1.  分配内存空间（`memory = allocate()`）。
2.  初始化对象（`ctorInstance(memory)`）。
3.  将引用指向内存地址（`instance = memory`）。

![](img/7910be287023a01afd11ad96cfc00c94_31.png)

![](img/7910be287023a01afd11ad96cfc00c94_33.png)

![](img/7910be287023a01afd11ad96cfc00c94_35.png)

如果步骤2和步骤3被重排序，其他线程可能在 `instance` 不为 `null` 时，拿到一个尚未完成初始化的“半成品”对象，从而导致程序错误。

![](img/7910be287023a01afd11ad96cfc00c94_37.png)

## 3：使用volatile禁止重排序

![](img/7910be287023a01afd11ad96cfc00c94_39.png)

上一节我们看到了双重检查锁因重排序而失效，本节中我们来看看如何解决它。

![](img/7910be287023a01afd11ad96cfc00c94_41.png)

![](img/7910be287023a01afd11ad96cfc00c94_43.png)

解决方案是使用 `volatile` 关键字修饰单例变量。`volatile` 有两个关键作用：
1.  **保证可见性**：一个线程对 `volatile` 变量的修改，能立刻被其他线程看到。
2.  **禁止指令重排序**：在 `volatile` 变量写操作之前的任何读写操作，都不会被重排序到写操作之后；在 `volatile` 变量读操作之后的任何读写操作，都不会被重排序到读操作之前。

![](img/7910be287023a01afd11ad96cfc00c94_45.png)

![](img/7910be287023a01afd11ad96cfc00c94_47.png)

对于 `instance = new Singleton();` 这个操作，`volatile` 的“禁止重排序”规则确保了步骤3（赋值引用）一定发生在步骤2（初始化对象）完成之后。这样，其他线程看到的 `instance` 引用时，对象一定是完全初始化好的。

![](img/7910be287023a01afd11ad96cfc00c94_49.png)

以下是修正后的双重检查锁实现：

![](img/7910be287023a01afd11ad96cfc00c94_51.png)

![](img/7910be287023a01afd11ad96cfc00c94_53.png)

![](img/7910be287023a01afd11ad96cfc00c94_55.png)

```java
public class SafeSingleton {
    private static volatile SafeSingleton instance; // 添加 volatile 关键字

    public static SafeSingleton getInstance() {
        if (instance == null) {
            synchronized (SafeSingleton.class) {
                if (instance == null) {
                    instance = new SafeSingleton(); // 现在安全了
                }
            }
        }
        return instance;
    }
}
```

## 4：Happens-Before原则

我们知道了 `volatile` 可以禁止重排序，那么JVM层面是如何定义这些规则的？这涉及到 **Happens-Before** 原则。

Happens-Before 是Java内存模型（JMM）中定义的一个偏序关系，它用于描述两个操作之间的可见性顺序。如果操作A Happens-Before 操作B，那么A所做的任何修改对B都是可见的。

![](img/7910be287023a01afd11ad96cfc00c94_57.png)

Happens-Before 规则本身是一组自然或约定的顺序，例如：
*   **程序次序规则**：同一个线程中，前面的操作 Happens-Before 于后面的操作。
*   **监视器锁规则**：对一个锁的解锁 Happens-Before 于随后对这个锁的加锁。
*   **volatile变量规则**：对一个 `volatile` 域的写 Happens-Before 于任意后续对这个 `volatile` 域的读。
*   **线程启动规则**：`Thread.start()` 调用 Happens-Before 于被启动线程中的任何操作。
*   **线程终止规则**：线程中的所有操作都 Happens-Before 于其他线程检测到该线程已经终止。

![](img/7910be287023a01afd11ad96cfc00c94_59.png)

![](img/7910be287023a01afd11ad96cfc00c94_61.png)

![](img/7910be287023a01afd11ad96cfc00c94_63.png)

`volatile` 关键字实现禁止重排序，正是遵循了其中的 **volatile变量规则**。开发者通常无需记忆所有规则，但理解其思想对于编写正确的并发程序至关重要。

![](img/7910be287023a01afd11ad96cfc00c94_65.png)

![](img/7910be287023a01afd11ad96cfc00c94_67.png)

![](img/7910be287023a01afd11ad96cfc00c94_69.png)

## 总结

![](img/7910be287023a01afd11ad96cfc00c94_71.png)

![](img/7910be287023a01afd11ad96cfc00c94_73.png)

![](img/7910be287023a01afd11ad96cfc00c94_75.png)

本节课中我们一起学习了指令重排序在多线程编程中带来的挑战。
*   我们首先分析了 **“this溢出”** 问题，它源于在构造方法中启动线程时，`this` 引用可能被提前暴露。
*   接着，我们探讨了 **单例模式的双重检查锁** 实现，发现 `new` 操作的非原子性结合指令重排序，会导致返回未初始化完全的对象。
*   然后，我们引入了 **`volatile` 关键字** 作为解决方案，它通过保证可见性和禁止相关指令重排序，确保了DCL的正确性。
*   最后，我们简要了解了支撑这些机制的底层规范——**Happens-Before原则**。

![](img/7910be287023a01afd11ad96cfc00c94_77.png)

![](img/7910be287023a01afd11ad96cfc00c94_79.png)

![](img/7910be287023a01afd11ad96cfc00c94_81.png)

![](img/7910be287023a01afd11ad96cfc00c94_83.png)

理解这些内容，是掌握Java并发编程底层原理、编写线程安全代码的重要一步。