# 多线程与高并发：1.10：DCL单例与volatile必要性 🔍

![](img/a94b19aa23262b5124a47192115009dd_1.png)

![](img/a94b19aa23262b5124a47192115009dd_3.png)

在本节课中，我们将深入探讨一个经典的多线程设计模式——DCL（Double Check Lock）单例。我们将分析其潜在的问题，并解释为什么需要使用 `volatile` 关键字来确保线程安全。通过理解指令重排序和对象初始化过程，你将明白为何看似简单的代码在并发环境下可能隐藏着严重的缺陷。

## 代码示例与问题引入

以下是DCL单例模式的一个常见实现：

```java
public class Singleton {
    private static Singleton instance;
    private int m = 8;

    private Singleton() {}

    public static Singleton getInstance() {
        if (instance == null) {
            synchronized (Singleton.class) {
                if (instance == null) {
                    instance = new Singleton();
                }
            }
        }
        return instance;
    }
}
```

这段看似简单的代码存在一个隐蔽的问题。问题根源在于 `instance = new Singleton();` 这行代码。

## 对象创建过程与指令重排序

为了理解问题，我们需要回顾对象的创建过程。`new Singleton()` 并非一个原子操作，它大致包含以下步骤：
1.  为对象分配内存空间。
2.  初始化对象成员变量（例如，将 `m` 设置为默认值 `0`）。
3.  将 `instance` 引用指向分配好的内存地址（即建立关联）。

**关键在于**：JVM 为了提高执行效率，可能会对指令进行重排序。在特定条件下，步骤 2 和步骤 3 的执行顺序可能会被交换。

## 问题场景推演

上一节我们介绍了对象创建和指令重排序的概念，本节中我们来看看这会导致什么具体问题。

假设第一个线程（Thread-1）执行 `getInstance()` 方法：
1.  第一次检查 `instance` 为 `null`，进入同步块。
2.  第二次检查 `instance` 仍为 `null`，开始执行 `instance = new Singleton()`。
3.  不幸发生了指令重排序：JVM 先执行了步骤 3（建立引用关联），此时 `instance` 已不再为 `null`，但它指向的是一个**尚未完全初始化**的对象（成员变量 `m` 仍是默认值 `0`，而非 `8`）。
4.  就在此时，Thread-1 被挂起。

紧接着，第二个线程（Thread-2）也来调用 `getInstance()` 方法：
1.  它进行第一次检查 `if (instance == null)`。由于 `instance` 已被 Thread-1 赋予了非 `null` 的引用（尽管指向的是半初始化对象），因此检查失败。
2.  Thread-2 会直接返回这个**半初始化**的 `instance` 对象并使用它。

这会导致 Thread-2 使用了一个状态不正确的对象（例如，`m` 的值是 `0` 而不是预期的 `8`），从而引发程序错误。这种错误在测试中可能极难复现，是典型的、最难调试的多线程问题之一。

## volatile 关键字的作用

理解了问题的根源，解决方案就变得清晰。我们需要阻止 JVM 对 `instance = new Singleton();` 这行代码中的指令进行重排序。

`volatile` 关键字的作用之一正是**禁止指令重排序**。当一个变量被声明为 `volatile` 后：
*   对该变量的写操作之前的任何操作，都不会被重排序到写操作之后。
*   对该变量的读操作之后的任何操作，都不会被重排序到读操作之前。

因此，将 `instance` 声明为 `volatile`，可以确保 `new Singleton()` 过程中的步骤 2（初始化）一定在步骤 3（建立引用）之前完成。

以下是修正后的正确代码：

```java
public class Singleton {
    // 添加 volatile 关键字
    private static volatile Singleton instance;
    private int m = 8;

    private Singleton() {}

    public static Singleton getInstance() {
        if (instance == null) {
            synchronized (Singleton.class) {
                if (instance == null) {
                    instance = new Singleton(); // 指令重排序被禁止
                }
            }
        }
        return instance;
    }
}
```

## 指令重排序的限制

有同学可能会问：指令可以随意重排序吗？答案是否定的。重排序必须遵循一个基本原则：**保持线程内程序的最终一致性**。

以下是重排序的基本规则：
*   重排序不能改变单线程程序的执行结果（as-if-serial 语义）。
*   存在数据依赖关系的操作不会被重排序。例如 `a = 1; b = a + 1;`，第二条语句依赖第一条语句的结果，它们的顺序不能交换。
*   JVM 规范（如 Happens-Before 规则）明确规定了在某些特定场景下（如同步块、volatile变量、线程启动等）的操作顺序必须得到保证。

简单来说，只要重排序不影响单线程执行的最终结果，且不违反 JVM 明确规定的限制，JVM 就可以进行优化。而我们讨论的 DCL 单例问题，正是一个重排序**被允许**但会导致**多线程**下出现错误结果的典型案例。

## 总结

本节课中我们一起学习了 DCL 单例模式中一个关键但易被忽视的细节。我们分析了由于 JVM 指令重排序，可能导致其他线程获取到“半初始化”对象的问题。通过将单例实例声明为 `volatile`，我们可以有效禁止相关指令的重排序，从而确保 DCL 单例在多线程环境下的绝对安全。理解这一机制，对于编写正确、健壮的高并发程序至关重要。