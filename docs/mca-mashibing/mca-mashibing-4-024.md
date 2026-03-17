# 024：DCL与volatile（指令重排）🚀

![](img/979f7aee6c39f1e8fda15649bf33de3c_1.png)

## 概述
在本节课中，我们将要学习一个经典且复杂的JVM面试问题：在双重检查锁（DCL）单例模式中，是否需要为实例变量添加 `volatile` 关键字。我们将从程序执行顺序的基础知识讲起，逐步深入到指令重排、对象创建过程，最终彻底理解这个问题的本质。

---

## 程序执行顺序与指令重排 🔄

上一节我们介绍了课程主题，本节中我们来看看程序执行的基础概念。

程序中的语句，并不一定按照我们书写的顺序来执行。例如，对于两条语句 `x = x++` 和 `y = 1`，或者 `x = 1` 和 `y = 1`，在实际执行时，后面的语句有可能先于前面的语句执行。

这个结论的原因是CPU的执行速度远快于内存访问速度。如果CPU必须严格按照顺序执行，当遇到需要访问内存的指令时，就不得不等待，造成资源浪费。因此，CPU和编译器会进行优化，允许指令**重排序**，前提是这种重排**必须保证单线程下的最终一致性**。

以下是判断规则：
*   只要在单线程内，两条语句交换顺序后，程序的最终结果保持不变，那么它们就可以被重排。
*   例如 `x = 1; y = 2;` 这两条语句没有依赖关系，可以任意重排。
*   但 `x = 1; x = x++;` 存在依赖关系，重排会导致结果错误，因此不能被重排。

---

## This引用溢出问题 🚧

理解了指令可以重排后，我们来看一个相关的、相对简单的面试题，它有助于我们理解对象创建的中间状态。

考虑以下代码片段：
```java
public class T03 {
    private int number = 8;
    public T03() {
        new Thread(() -> System.out.println(this.number)).start();
    }
    public static void main(String[] args) {
        new T03();
    }
}
```
这段代码存在一个著名的Bug，称为 **“this引用溢出”**。

问题在于，创建一个对象（`new T03()`）并非原子操作。它大致分为几个步骤：
1.  为对象分配内存空间，成员变量 `number` 被赋予默认值 `0`。
2.  调用构造方法进行初始化，将 `number` 赋值为 `8`。
3.  将构造完成的对象引用赋值给变量。

如果在步骤1完成后、步骤2执行前（即对象处于“半初始化”状态，`number` 仍为 `0`），构造函数中启动的线程就已经开始运行并读取 `this.number`，那么线程读到的值就是 `0`，而非预期的 `8`。这就是“this引用溢出”。

---

## 单例模式与双重检查锁（DCL）演变 🏗️

上一节我们看到了对象半初始化状态被访问的问题，本节中我们来看看单例模式如何一步步演化出DCL，并埋下类似的隐患。

### 1. 饿汉式
最简单的单例实现。在类加载时就完成实例化。
```java
public class Singleton {
    private static final Singleton INSTANCE = new Singleton();
    private Singleton() {}
    public static Singleton getInstance() {
        return INSTANCE;
    }
}
```
**缺点**：如果实例化开销大，但程序又迟迟未使用该实例，会造成资源浪费。

### 2. 懒汉式（基础版）
为了解决饿汉式的缺点，改为在第一次调用 `getInstance()` 时才创建实例。
```java
public class Singleton {
    private static Singleton instance;
    private Singleton() {}
    public static Singleton getInstance() {
        if (instance == null) {
            instance = new Singleton();
        }
        return instance;
    }
}
```
**缺点**：多线程环境下，多个线程可能同时通过 `if (instance == null)` 检查，导致创建多个实例，破坏单例。

### 3. 懒汉式（加锁版）
为了解决线程安全问题，最直接的方法是为整个方法加锁。
```java
public synchronized static Singleton getInstance() {
    if (instance == null) {
        instance = new Singleton();
    }
    return instance;
}
```
**缺点**：锁的粒度太粗。每次获取实例都需要同步，即使实例已经创建，这会造成不必要的性能开销。

### 4. 双重检查锁（DCL）雏形
为了减小锁粒度，我们尝试只在第一次创建实例时同步。
```java
public static Singleton getInstance() {
    if (instance == null) { // 第一次检查
        synchronized (Singleton.class) {
            if (instance == null) { // 第二次检查
                instance = new Singleton();
            }
        }
    }
    return instance;
}
```
**外层检查的作用**：避免实例已创建后，所有线程仍需要竞争锁，极大提升了性能。1万个线程中，只有前几个创建者需要竞争锁，后续线程只需一次简单的判空即可返回实例。

然而，这个版本的DCL在极高并发下依然存在**严重问题**。

---

## DCL的致命隐患：指令重排 💥

上一节我们得到了DCL的代码，但它并不完美。本节中我们来深入剖析其核心问题。

![](img/979f7aee6c39f1e8fda15649bf33de3c_3.png)

问题出在 `instance = new Singleton();` 这行代码。它并非一个原子操作，在JVM中至少包含以下步骤：
1.  **分配内存空间**：为对象分配内存，此时成员变量为默认值（如 `0`/`null`）。
2.  **初始化对象**：调用构造方法，执行初始化赋值。
3.  **建立关联**：将内存地址赋值给 `instance` 引用变量。

![](img/979f7aee6c39f1e8fda15649bf33de3c_5.png)

JVM和CPU为了优化性能，可能会进行**指令重排序**。步骤2和步骤3之间没有数据依赖，因此可能被重排为：1 -> 3 -> 2。

现在，我们模拟一个并发场景：
*   **线程A** 执行到 `instance = new Singleton();`，并发生了指令重排（先执行了步骤3，`instance` 已指向一块内存，但对象尚未初始化完成）。
*   此时，**线程B** 执行到外层检查 `if (instance == null)`。由于 `instance` 已非空（指向了一个半初始化对象），线程B会直接返回这个对象并使用。
*   线程B使用了一个**未初始化完成**（成员变量可能是默认值）的 `Singleton` 实例，从而导致程序出错。

### 关于synchronized的疑问
有同学会问：`synchronized` 不是保证了同步吗？为什么里面的指令还能被重排？为什么其他线程能看到中间状态？

以下是两个关键点：
1.  **synchronized块内部可以重排序吗？**
    **可以**。只要保证在**当前线程内**的最终结果一致，JVM就可以对`synchronized`块内的指令进行重排序。创建对象时，“初始化”和“建立关联”在单线程下结果一致，因此可以被重排。
2.  **synchronized块内的中间状态会被其他线程看到吗？**
    **对于未加锁的代码，会**。`synchronized` 保证的是：**多个线程竞争同一把锁时，对共享变量的读写同步**。在DCL中，线程B执行的是**未加锁**的外层 `if (instance == null)` 判断。线程A在锁内对 `instance` 的写操作，与线程B在锁外对 `instance` 的读操作，之间**并没有建立 happens-before 关系**。因此，线程B完全可能读到线程A写入的中间状态。

---

## 解决方案：volatile关键字 ✅

要解决DCL的问题，核心在于禁止 `instance = new Singleton();` 这行代码内部的指令重排序，并保证写操作对后续读操作的**可见性**。

这正是 `volatile` 关键字的作用。为 `instance` 声明添加 `volatile`：
```java
private static volatile Singleton instance;
```
`volatile` 在此处提供了两种保障：
1.  **禁止指令重排序**：通过插入**内存屏障**，确保 `instance` 赋值操作（写屏障）之前的指令不会重排到之后，防止“指向半初始化对象”的问题。
2.  **保证可见性**：当线程A完成对 `volatile` 变量的写入后，能立即将修改同步到主内存，并使得其他线程中该变量的缓存行失效，从而强制它们从主内存重新读取最新值。

因此，**完整的、线程安全的DCL单例模式**如下：
```java
public class Singleton {
    private static volatile Singleton instance;
    private Singleton() {}
    public static Singleton getInstance() {
        if (instance == null) {
            synchronized (Singleton.class) {
                if (instance == null) {
                    instance = new Singleton(); // 此行代码被volatile保护
                }
            }
        }
        return instance;
    }
}
```

---

## 总结
本节课中我们一起学习了JVM大厂面试中的经典难题：DCL单例模式为何需要 `volatile` 关键字。

1.  我们从**程序指令重排**的基础知识出发，理解了CPU和编译器为了优化性能，会在保证单线程最终一致性的前提下重排指令。
2.  通过 **“this引用溢出”** 问题，我们认识了对象“半初始化”状态的概念。
3.  我们回顾了**单例模式**从饿汉式、懒汉式到双重检查锁（DCL）的演变过程，理解了DCL在性能上的优势。
4.  我们深入剖析了**DCL的隐患**：由于 `new` 操作可能被指令重排，导致其他线程可能拿到一个未初始化完全的对象。
5.  最终，我们明确了解决方案：使用 **`volatile`** 关键字修饰单例实例变量。`volatile` 通过禁止指令重排序和保证内存可见性，确保了DCL单例模式的线程安全。

![](img/979f7aee6c39f1e8fda15649bf33de3c_7.png)

所以，答案是：**在DCL单例实现中，必须为实例变量添加 `volatile` 关键字。**