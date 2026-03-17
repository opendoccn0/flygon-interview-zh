# 042：Volatile禁止指令重排序 🚫

在本节课中，我们将要学习 `volatile` 关键字的另一个核心作用：**禁止指令重排序**。我们将从指令重排序的概念讲起，并通过一个经典的“双重检查锁定单例模式”案例，深入理解为什么以及何时需要使用 `volatile` 来保证线程安全。

---

## 什么是指令重排序？🤔

上一节我们介绍了 `volatile` 保证线程可见性的原理。本节中，我们来看看它的另一个重要特性。

指令重排序是一种为了提高程序运行效率而进行的优化，它与现代CPU的设计密切相关。早期的CPU顺序执行指令，而现代CPU为了提高效率，采用了**流水线式**的执行方式，允许指令并发执行。

为了充分利用CPU的这种特性，编译器在将源代码编译成机器指令时，可能会在不改变程序**最终结果**的前提下，对指令的执行顺序进行重新排列。这就是指令重排序。

例如，你的代码顺序是：
```java
A = 3;
B = 4;
B = 5;
```
编译器可能会优化为：
```java
B = 4;
B = 5;
A = 3;
```
因为先执行B的两次赋值在逻辑上并不影响最终结果。

---

## Volatile 如何禁止重排序？🔒

![](img/907bee47b093e8428605acb0e6f8b0cb_1.png)

![](img/907bee47b093e8428605acb0e6f8b0cb_3.png)

`volatile` 关键字的一个关键作用就是**禁止指令重排序**。它会通过内存屏障（Memory Barrier）指令，确保在 `volatile` 变量之前的操作不会重排序到其之后，反之亦然。

![](img/907bee47b093e8428605acb0e6f8b0cb_5.png)

![](img/907bee47b093e8428605acb0e6f8b0cb_7.png)

那么，禁止指令重排序在实际编程中起什么作用呢？最经典的例子就是**单例模式的双重检查锁定（Double-Checked Locking）**。

---

![](img/907bee47b093e8428605acb0e6f8b0cb_9.png)

![](img/907bee47b093e8428605acb0e6f8b0cb_10.png)

![](img/907bee47b093e8428605acb0e6f8b0cb_12.png)

## 案例：单例模式的演进 🏗️

![](img/907bee47b093e8428605acb0e6f8b0cb_14.png)

为了更好地理解问题，我们先回顾下单例模式的几种写法。

### 1. 饿汉式
这种写法最简单，由JVM在类加载时完成初始化，保证了线程安全。
```java
public class Manager01 {
    private static final Manager01 INSTANCE = new Manager01();
    private Manager01() {} // 私有构造器
    public static Manager01 getInstance() {
        return INSTANCE;
    }
}
```
**优点**：实现简单，线程安全。
**缺点**：无论是否使用，实例都会被创建，可能造成资源浪费。

### 2. 简单的懒汉式（非线程安全）
为了解决资源浪费问题，我们只在需要时才创建实例。
```java
public class Manager02 {
    private static Manager02 instance;
    private Manager02() {}
    public static Manager02 getInstance() {
        if (instance == null) {
            instance = new Manager02(); // 非线程安全点
        }
        return instance;
    }
}
```
**问题**：当多个线程同时执行到 `if (instance == null)` 时，可能会创建多个实例，违反单例原则。

### 3. 同步懒汉式（线程安全但效率低）
通过给整个方法加锁 `synchronized` 来保证线程安全。
```java
public synchronized static Manager03 getInstance() {
    if (instance == null) {
        instance = new Manager03();
    }
    return instance;
}
```
**问题**：每次调用 `getInstance()` 都需要获取锁，即使实例已经创建，造成了不必要的性能开销。

### 4. 双重检查锁定（DCL）
为了兼顾线程安全和效率，出现了双重检查锁定模式。
```java
public class Manager04 {
    private static Manager04 instance; // 注意：这里没有 volatile
    private Manager04() {}
    public static Manager04 getInstance() {
        if (instance == null) { // 第一次检查，避免不必要的加锁
            synchronized (Manager04.class) {
                if (instance == null) { // 第二次检查，确保线程安全
                    instance = new Manager04(); // 问题所在！
                }
            }
        }
        return instance;
    }
}
```
这种写法看起来完美：只有第一次创建实例时需要同步，后续调用直接返回实例，效率很高。

![](img/907bee47b093e8428605acb0e6f8b0cb_16.png)

---

![](img/907bee47b093e8428605acb0e6f8b0cb_18.png)

![](img/907bee47b093e8428605acb0e6f8b0cb_20.png)

## 隐藏的陷阱：指令重排序带来的问题 ⚠️

然而，上述第4种写法在不使用 `volatile` 的情况下，在**超高并发**场景下可能存在风险。问题出在 `instance = new Manager04();` 这行代码上。

这行代码在JVM中实际执行时分为三个步骤：
1.  **分配内存空间**（为对象申请内存）。
2.  **初始化对象**（调用构造方法，设置成员变量的初始值）。
3.  **将引用指向内存地址**（将 `instance` 变量指向分配好的内存）。

由于**指令重排序**的优化，步骤2和步骤3的执行顺序**可能被颠倒**，变成：
1.  分配内存空间。
2.  **将引用指向内存地址**（此时 `instance` 已不为 `null`，但对象尚未初始化）。
3.  **初始化对象**。

![](img/907bee47b093e8428605acb0e6f8b0cb_22.png)

以下是问题发生的时序分析：

1.  线程A进入同步块，开始执行 `new Manager04()`。
2.  由于指令重排序，线程A先执行了步骤1和步骤2。此时 `instance` 已经指向了一块内存（非 `null`），但对象内部的字段还是默认值（如 `int` 类型为0）。
3.  此时线程B调用 `getInstance()`，进行第一次检查 `if (instance == null)`。
4.  由于 `instance` 已非 `null`（尽管对象未完全初始化），线程B会**直接返回这个“半初始化”的对象**并使用。
5.  线程B使用了一个状态不正确的对象，可能导致程序逻辑错误。

---

## 解决方案：使用 Volatile ✨

为了解决这个问题，我们需要禁止 `instance = new Manager04();` 这行代码内部的指令重排序。这正是 `volatile` 的用武之地。

将 `instance` 声明为 `volatile`：
```java
private static volatile Manager04 instance;
```
`volatile` 关键字在此处的作用是：
*   **保证可见性**：一个线程修改 `instance` 后，新值立即对其他线程可见。
*   **禁止指令重排序**：确保 `new Manager04()` 这个操作内部的三个步骤按顺序执行，从而避免返回一个“半初始化”的对象。

修改后的完整线程安全双重检查锁定单例代码如下：
```java
public class SafeDCLSingleton {
    private static volatile SafeDCLSingleton instance;
    private SafeDCLSingleton() {}
    public static SafeDCLSingleton getInstance() {
        if (instance == null) {
            synchronized (SafeDCLSingleton.class) {
                if (instance == null) {
                    instance = new SafeDCLSingleton(); // volatile 禁止了此处的指令重排序
                }
            }
        }
        return instance;
    }
}
```

---

## 总结 📚

本节课中我们一起学习了 `volatile` 关键字的第二个核心作用：**禁止指令重排序**。

1.  **指令重排序**是编译器和CPU为了优化性能而采取的手段，但在并发编程中可能引发问题。
2.  我们通过**单例模式的双重检查锁定（DCL）** 这一经典案例，深入分析了指令重排序如何导致对象“半初始化”状态被其他线程访问。
3.  解决问题的关键是为单例实例声明加上 `volatile` 关键字。它通过插入内存屏障，确保了对象创建步骤（分配内存、初始化、赋值引用）的顺序性，从而实现了真正的线程安全。

![](img/907bee47b093e8428605acb0e6f8b0cb_24.png)

因此，在实现双重检查锁定的单例模式时，务必使用 `volatile` 来修饰单例实例变量。这是编写正确、高效并发代码的一个重要细节。