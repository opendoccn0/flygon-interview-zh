# 127：单例模式双重检查与volatile 🔍

在本节课中，我们将深入探讨单例模式中的“双重检查锁定”（DCL）实现，并重点分析为何必须使用 `volatile` 关键字来保证其线程安全性。我们将从代码示例出发，逐步解析其潜在问题及解决方案。

---

## 概述 📖

单例模式是一种常见的设计模式，用于确保一个类只有一个实例，并提供全局访问点。在多线程环境下，实现线程安全的单例模式需要特别注意。双重检查锁定是一种优化后的实现方式，但它隐藏着一个由指令重排序导致的陷阱，而 `volatile` 关键字正是解决这个问题的关键。

上一节我们介绍了单例模式的基本概念，本节中我们来看看双重检查锁定这一具体实现的细节与挑战。

---

## 双重检查锁定（DCL）单例模式 ⚙️

以下是一个典型的DCL单例模式代码示例：

```java
public class Singleton {
    private static Singleton instance; // 注意：此处未使用 volatile

    private Singleton() {}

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

代码逻辑如下：
1.  首先检查 `instance` 是否为空。如果为空，说明可能还没有线程进行初始化。
2.  进入同步代码块并加锁，确保只有一个线程能执行初始化代码。
3.  在锁内进行第二次检查，防止在第一次检查后、加锁前，已有其他线程完成了初始化。
4.  如果 `instance` 仍为空，则执行 `new Singleton()` 进行初始化。

这个设计看似完美，但其中 `instance = new Singleton()` 这行代码在JVM底层并非一个原子操作，这导致了问题。

---

## 不加volatile会导致什么问题？ ⚠️

问题的核心在于**指令重排序**。`instance = new Singleton()` 这行代码在JVM中大致分为三个步骤：
1.  **分配内存空间**（`new`）
2.  **初始化对象**（调用构造方法 `invokespecial`）
3.  **将引用指向内存地址**（`astore`）

在JVM的即时编译优化下，步骤2和步骤3的执行顺序**有可能被重排**。即可能先执行步骤3（将引用赋值给 `instance`），再执行步骤2（初始化对象）。

以下是可能出错的执行序列：

![](img/fafb0f33809a6eccd4d0e27bd2159d10_1.png)

```java
// 线程A执行初始化
1. memory = allocate(); // 1.分配内存
2. instance = memory;   // 3.引用指向内存（重排后先执行！）
3. ctorInstance(memory);// 2.初始化对象（构造方法未执行完）
```
此时，`instance` 已经不为 `null`，但它指向的是一个**半初始化状态**的对象（成员变量可能是默认值0，而非构造方法设定的值）。

此时，如果另一个线程B执行 `getInstance()`：
*   线程B进行第一次检查 `if (instance == null)`，发现 `instance` 已不为空。
*   线程B便直接返回了这个半初始化的对象并使用，从而导致程序出现错误行为（例如，使用了未正确初始化的成员变量）。

---

## 为什么volatile能解决问题？ 🛡️

`volatile` 关键字主要有两大作用：
1.  **保证可见性**：一个线程对 `volatile` 变量的修改，能立刻被其他线程看到。
2.  **禁止指令重排序**：这正是解决DCL单例问题的关键。

![](img/fafb0f33809a6eccd4d0e27bd2159d10_3.png)

当我们将 `instance` 声明为 `volatile` 后：

![](img/fafb0f33809a6eccd4d0e27bd2159d10_5.png)

```java
private static volatile Singleton instance;
```

JVM会在 `instance` 的写操作（即 `instance = new Singleton()`）前后插入**内存屏障**，防止步骤2（初始化）和步骤3（赋值）之间的重排序。这样就确保了其他线程在看到 `instance` 引用不为 `null` 时，该对象一定是被完全初始化好的。

因此，在DCL单例模式中，`volatile` 是必不可少的，它通过禁止指令重排序，堵住了线程获取到半初始化对象的漏洞。

---

## 总结 🎯

本节课中我们一起学习了单例模式的双重检查锁定实现及其核心隐患。
*   DCL单例通过两次判空和同步锁来提高性能。
*   但由于JVM的指令重排序优化，`new` 操作可能使其他线程获取到**半初始化**的对象。
*   使用 `volatile` 关键字修饰单例实例，可以**禁止相关指令的重排序**，从而保证线程安全。

![](img/fafb0f33809a6eccd4d0e27bd2159d10_7.png)

理解这个问题，不仅有助于写出正确的单例模式，更是深入理解JVM内存模型、指令重排序和 `volatile` 语义的绝佳案例。在后续课程中，我们将继续探讨JVM底层的更多细节。