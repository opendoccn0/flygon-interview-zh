# 026：Volatile禁止指令重排序 🔄

在本节课中，我们将要学习 `volatile` 关键字的另一个重要作用：**禁止指令重排序**。我们将从指令重排序的概念讲起，并通过一个经典的面试题——单例模式中的双重检查锁（Double Check Lock）——来深入理解为什么以及如何使用 `volatile` 来保证线程安全。

## 什么是指令重排序？🧠

上一节我们介绍了 `volatile` 保证线程可见性的原理。本节中我们来看看它的第二个作用：禁止指令重排序。

指令重排序是现代CPU为了提高执行效率而采用的一种优化技术。在早期的CPU中，指令是按顺序一条一条执行的。但现代CPU采用了流水线式的执行架构，允许在执行一条指令的同时，开始执行下一条甚至下下条指令。

为了充分利用这种架构，编译器在将源代码编译成机器指令时，可能会在不改变程序最终结果的前提下，对指令的执行顺序进行重新排列。例如，代码中写的是 `a = 3; b = 4;`，但编译器可能会将 `b = 4` 这条指令提前执行。

`volatile` 关键字的作用之一，就是禁止编译器或处理器对标记了 `volatile` 的变量进行指令重排序优化。

## 单例模式与双重检查锁 🔒

为了理解禁止指令重排序的重要性，我们来看一个在并发编程中非常著名的例子：单例模式的双重检查锁实现。

### 什么是单例模式？

单例模式确保一个类在JVM内存中只有一个实例。这在很多场景下非常有用，例如一个系统的权限管理器，通常只需要一个全局实例即可。

以下是单例模式最简单的实现方式——饿汉式：

![](img/8df4f58c2c1cf014615432380ab4c318_1.png)

```java
public class Manager01 {
    private static final Manager01 INSTANCE = new Manager01();

    private Manager01() {} // 私有构造方法，防止外部new

    public static Manager01 getInstance() {
        return INSTANCE;
    }
}
```

![](img/8df4f58c2c1cf014615432380ab4c318_3.png)

这种写法由JVM保证 `INSTANCE` 只被初始化一次，因为 `static` 变量在类加载时初始化。但它有一个“缺点”：无论你是否使用这个单例，它都会在类加载时被创建。

![](img/8df4f58c2c1cf014615432380ab4c318_5.png)

![](img/8df4f58c2c1cf014615432380ab4c318_7.png)

### 懒汉式与线程安全问题

![](img/8df4f58c2c1cf014615432380ab4c318_9.png)

于是，出现了懒汉式，即只在第一次调用 `getInstance()` 时才创建实例：

![](img/8df4f58c2c1cf014615432380ab4c318_11.png)

```java
public class Manager02 {
    private static Manager02 INSTANCE;

    private Manager02() {}

    public static Manager02 getInstance() {
        if (INSTANCE == null) {
            INSTANCE = new Manager02();
        }
        return INSTANCE;
    }
}
```

![](img/8df4f58c2c1cf014615432380ab4c318_13.png)

![](img/8df4f58c2c1cf014615432380ab4c318_15.png)

然而，这种写法在多线程环境下是**不安全**的。如果两个线程同时检查到 `INSTANCE == null`，它们会各自创建一个实例，从而违反了单例的原则。

为了解决线程安全问题，最直接的方法是给整个 `getInstance()` 方法加锁：

```java
public synchronized static Manager03 getInstance() {
    if (INSTANCE == null) {
        INSTANCE = new Manager03();
    }
    return INSTANCE;
}
```

加锁保证了线程安全，但每次调用方法都要获取锁，带来了性能开销。实际上，只有在第一次创建实例时才需要同步。

### 双重检查锁（Double Check Lock）

为了减少锁的粒度，提高性能，人们提出了双重检查锁模式：

```java
public class Manager04 {
    private static Manager04 INSTANCE;

    private Manager04() {}

    public static Manager04 getInstance() {
        if (INSTANCE == null) { // 第一次检查，避免不必要的加锁
            synchronized (Manager04.class) {
                if (INSTANCE == null) { // 第二次检查，确保线程安全
                    INSTANCE = new Manager04();
                }
            }
        }
        return INSTANCE;
    }
}
```

![](img/8df4f58c2c1cf014615432380ab4c318_17.png)

外层 `if` 判断避免了每次调用都进入同步块，提高了效率。内层 `if` 判断在同步块内，确保了即使多个线程同时通过了外层检查，也只有一个线程能创建实例。

![](img/8df4f58c2c1cf014615432380ab4c318_19.png)

## `volatile` 的必要性 ⚡️

![](img/8df4f58c2c1cf014615432380ab4c318_21.png)

上一节我们介绍了看似完美的双重检查锁。本节中我们来看看它潜藏的一个致命问题，以及 `volatile` 如何解决它。

问题出在 `INSTANCE = new Manager04();` 这行代码上。这并非一个原子操作，在JVM中它大致分为三个步骤：

1.  **申请内存空间**，并为成员变量赋默认值（如 `int` 类型为0）。
2.  **调用构造方法**，初始化成员变量，赋予我们代码中指定的值。
3.  **将内存地址赋值**给引用变量 `INSTANCE`。

在指令重排序的优化下，步骤2和步骤3的执行顺序**有可能被颠倒**。即可能出现这种情况：内存空间已申请，`INSTANCE` 已经指向了这块内存（非 `null`），但构造方法还未执行，对象处于“半初始化”状态。

以下是可能出错的执行序列：

![](img/8df4f58c2c1cf014615432380ab4c318_23.png)

1.  线程A进入同步块，开始执行 `new Manager04()`。
2.  由于指令重排序，线程A先执行了步骤1和步骤3。此时 `INSTANCE` 已不为 `null`，但对象内的值仍是默认值（半初始化状态）。
3.  线程B调用 `getInstance()`，在外层 `if` 判断时发现 `INSTANCE` 不为 `null`，于是直接返回了这个**半初始化**的对象。
4.  线程B使用这个对象时，就可能访问到未正确初始化的成员变量，导致程序错误。

### 解决方案：使用 `volatile`

为 `INSTANCE` 变量加上 `volatile` 关键字，可以禁止JVM对 `new` 操作进行指令重排序，从而保证对象的初始化过程严格按照1->2->3的顺序完成。

```java
public class Manager05 {
    private static volatile Manager05 INSTANCE; // 添加 volatile 关键字

    private Manager05() {}

    public static Manager05 getInstance() {
        if (INSTANCE == null) {
            synchronized (Manager05.class) {
                if (INSTANCE == null) {
                    INSTANCE = new Manager05(); // 此行指令不会被重排序
                }
            }
        }
        return INSTANCE;
    }
}
```

这样，在线程A完成完整的对象初始化（步骤2）之前，`INSTANCE` 不会被赋值（步骤3）。线程B在外层判断时，要么看到 `INSTANCE` 为 `null`，要么看到一个完全初始化好的对象，从而保证了线程安全。

## 验证指令步骤 🔍

为了更直观地理解 `new` 一个对象在字节码层面的步骤，我们可以使用工具查看其汇编指令。虽然细节复杂，但可以简化为以下核心过程：

```
new           // 1. 申请内存
invokespecial // 2. 调用构造方法，初始化
astore        // 3. 将引用赋值给变量
```

`volatile` 确保了这些步骤，特别是步骤2和步骤3，不会因为优化而被重新排序。

## 总结 📚

本节课中我们一起学习了 `volatile` 关键字的第二个核心作用：**禁止指令重排序**。

*   我们首先了解了指令重排序是CPU和编译器为了提升性能而进行的优化。
*   然后，通过分析**单例模式的双重检查锁（DCL）** 这一经典案例，我们发现了在超高并发下，由于指令重排序可能导致对象“半初始化”并被其他线程访问的问题。
*   最后，我们明确了解决方案：**使用 `volatile` 修饰单例变量**。`volatile` 通过内存屏障（Memory Barrier）技术，禁止了初始化对象过程中的指令重排序，从而保证了DCL单例的绝对线程安全。

因此，一个完整、正确的双重检查锁单例模式必须满足两个条件：
1.  使用 `synchronized` 进行同步。
2.  将单例实例声明为 `private static volatile`。

![](img/8df4f58c2c1cf014615432380ab4c318_25.png)

记住这个结论，它不仅是面试高频考点，更是编写正确并发程序的重要实践。