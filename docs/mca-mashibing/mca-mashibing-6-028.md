# 028：并发编程底层原理（二）

## 概述
在本节课中，我们将要学习对象在内存中的构建过程，并深入探讨一个经典的多线程设计模式——单例模式。我们将从对象创建的底层步骤开始，分析一个常见的编程错误“this指针溢出”，并最终引出“双重检查锁”这一高级技巧及其潜在的风险。理解这些内容是掌握并发编程核心思想的关键。

---

## 对象的构建过程 🔍

上一节我们介绍了并发编程的一些基本概念，本节中我们来看看一个对象在Java虚拟机中是如何被创建出来的。理解这个过程是分析后续并发问题的基石。

假设我们有这样一个简单的类：
```java
class T {
    int m = 8;
}
```
当我们执行 `T t = new T();` 时，底层究竟发生了什么？

以下是对象构建的三个核心步骤：

1.  **分配内存空间并设置默认值**
    执行 `new` 指令。JVM会在堆内存中为对象分配一块大小合适的内存空间。此时，对象中的成员变量（如 `m`）会被赋予其类型的**默认值**（对于 `int` 类型，默认值是 `0`）。所以在这一步之后，`m` 的值是 `0`。

2.  **调用构造方法进行初始化**
    执行 `invokespecial` 指令。JVM会调用对象的构造方法 (`<init>`)。在构造方法中，才会执行我们编写的初始化代码（如 `m = 8`）。只有在这一步完成后，`m` 的值才会从默认的 `0` 变为我们期望的 `8`。

3.  **建立引用关联**
    执行 `astore` 指令。将栈中的引用 `t` 指向刚才在堆中创建并初始化完成的对象。至此，我们可以通过变量 `t` 来访问这个对象。

简单总结：**申请空间（赋默认值） -> 调用构造方法（赋初始值） -> 建立引用关联**。

---

## “this”指针溢出问题 ⚠️

理解了对象的构建过程后，我们来看看一个著名的并发编程陷阱：“this”指针溢出。

考虑以下代码：
```java
public class T03_ThisEscape {
    private int number = 8;

    public T03_ThisEscape() {
        new Thread(() -> System.out.println(this.number)).start();
    }

    public static void main(String[] args) {
        new T03_ThisEscape();
    }
}
```
我们期望新建对象后，线程打印出的 `number` 是 `8`。但实际运行中，**有可能打印出 `0`**。

**原因分析：**
根据对象创建过程，在构造方法执行完毕之前，对象的初始化可能尚未完成。在上述代码中，构造方法内部启动了一个新线程，并将 `this` 引用传递给了该线程。如果新线程在构造方法完成初始化（即 `number` 被赋值为 `8`）之前就开始运行并读取 `number`，那么它读到的就是默认值 `0`。

这种现象被称为“**this指针溢出**”或“**发布了一个未完全构造的对象**”。`this` 引用在对象尚未构建完成时就被其他线程所见并使用，导致了数据不一致。

**最佳实践：**
《Effective Java》一书中明确指出了一条规则：**不要在构造方法中启动线程**。这是避免此类隐蔽错误的重要原则。

---

## 单例模式与双重检查锁 🧩

![](img/7d63f0a9fa3723140375f669f6d81b23_1.png)

![](img/7d63f0a9fa3723140375f669f6d81b23_3.png)

上一节我们看到了对象构造过程中的并发风险，本节中我们来看看如何安全地设计一个在多线程环境下也能正常工作的单例模式。

单例模式确保一个类只有一个实例，并提供全局访问点。其最简单的实现方式是“饿汉式”：
```java
public class Singleton01 {
    private static final Singleton01 INSTANCE = new Singleton01();
    private Singleton01() {}
    public static Singleton01 getInstance() {
        return INSTANCE;
    }
}
```
这种方式线程安全，但缺点是不管是否用到，实例都在类加载时创建，可能造成资源浪费。

于是我们有了“懒汉式”，只在需要时才创建实例：
```java
public class Singleton02 {
    private static Singleton02 INSTANCE = null;
    private Singleton02() {}
    public static Singleton02 getInstance() {
        if (INSTANCE == null) { // 第一次检查
            INSTANCE = new Singleton02();
        }
        return INSTANCE;
    }
}
```
但这种方式在**多线程下是线程不安全的**。如果两个线程同时通过第一次检查，就可能创建出多个实例。

为了解决线程安全问题，最直接的想法是给整个 `getInstance()` 方法加锁 (`synchronized`)。但这会导致每次调用都串行化，性能低下。我们的目标是**减小临界区**，只锁住必要的代码。

以下是改进后的“双重检查锁”实现：
```java
public class Singleton03 {
    private static Singleton03 INSTANCE = null;
    private Singleton03() {}
    public static Singleton03 getInstance() {
        if (INSTANCE == null) { // 第一次检查：避免不必要的加锁
            synchronized (Singleton03.class) { // 加锁
                if (INSTANCE == null) { // 第二次检查：防止重复创建
                    INSTANCE = new Singleton03();
                }
            }
        }
        return INSTANCE;
    }
}
```
**双重检查锁（Double-Checked Locking, DCL）** 的精妙之处在于：
*   **外层 `if`**：如果实例已存在，直接返回，避免了绝大多数情况下的加锁开销，提升了性能。
*   **内层 `synchronized`**：保证只有一个线程能进入创建实例的临界区。
*   **内层 `if`**：防止在等待锁的线程进入临界区后，重复创建实例。

---

## DCL的隐患与volatile关键字 ⚡

![](img/7d63f0a9fa3723140375f669f6d81b23_5.png)

![](img/7d63f0a9fa3723140375f669f6d81b23_7.png)

上一节我们看似得到了一个完美的解决方案，但DCL模式仍然存在一个隐蔽的、与对象创建过程相关的Bug。

问题根源在于 `INSTANCE = new Singleton03();` 这行代码并非一个原子操作。它对应着我们之前讲的对象创建三步：
1.  分配内存空间（`m=0`）
2.  调用构造方法（`m=8`）
3.  将引用赋值给变量 `INSTANCE`

由于Java内存模型允许**指令重排序**，编译器或处理器可能为了优化性能，将步骤2和步骤3的顺序交换。即可能出现以下情况：
1.  分配内存空间。
2.  将引用赋值给 `INSTANCE`（此时 `INSTANCE` 不为 `null`，但对象未初始化）。
3.  调用构造方法。

如果一个线程执行到重排序后的步骤2，此时另一个线程在外层第一次检查时发现 `INSTANCE` 不为 `null`，便会直接返回一个**尚未初始化完成**（半初始化）的对象，从而导致程序错误。

**解决方案：** 使用 `volatile` 关键字修饰 `INSTANCE` 变量。
```java
public class Singleton03 {
    private static volatile Singleton03 INSTANCE = null; // 添加 volatile
    private Singleton03() {}
    public static Singleton03 getInstance() {
        if (INSTANCE == null) {
            synchronized (Singleton03.class) {
                if (INSTANCE == null) {
                    INSTANCE = new Singleton03(); // 利用 volatile 禁止指令重排序
                }
            }
        }
        return INSTANCE;
    }
}
```
`volatile` 关键字有两个重要作用：
1.  **保证可见性**：一个线程对变量的修改能立刻被其他线程看到。
2.  **禁止指令重排序**：确保 `new Singleton03()` 这个操作按照“分配内存 -> 初始化 -> 赋值引用”的顺序执行。

因此，**在实现DCL单例时，必须为实例变量加上 `volatile` 修饰符**，这才是完全正确且线程安全的版本。

---

![](img/7d63f0a9fa3723140375f669f6d81b23_9.png)

## 总结
本节课中我们一起学习了：
1.  **对象的构建过程**：分为分配内存（赋默认值）、调用构造方法（赋初始值）、建立引用关联三步。
2.  **“this指针溢出”问题**：在构造方法完成前将 `this` 引用传递给其他线程，可能导致其他线程访问到半初始化的对象。应避免在构造方法中启动线程。
3.  **单例模式与双重检查锁**：DCL是一种兼顾性能与线程安全的懒加载单例实现方式，它通过两次非空检查和一次加锁来确保唯一性。
4.  **DCL的完整实现**：必须使用 `volatile` 关键字修饰单例实例，以禁止指令重排序，防止其他线程获取到未初始化完成的对象。

理解这些底层原理和经典模式，是编写健壮、高效并发程序的基础。