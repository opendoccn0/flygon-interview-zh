# Java面试精讲：P23：马士兵老师面试题：DCL与volatile

![](img/55d95b144cff14d948181543b8137716_1.png)

![](img/55d95b144cff14d948181543b8137716_3.png)

在本节课中，我们将要学习Java中一个经典且重要的面试知识点——双重检查锁（Double Check Lock， DCL）单例模式。我们将从单例模式的基础实现开始，逐步分析其在多线程环境下可能遇到的问题，并最终引出为何必须使用`volatile`关键字来保证其正确性。

## 单例模式简介

上一节我们介绍了课程的整体目标，本节中我们来看看什么是单例模式。单例模式是一种设计模式，其核心目标是**保证某一个类的对象在内存中只能有一个实例**，不允许创建第二个。

以下是单例模式最简单的实现方式，称为“饿汉式”：

```java
public class Singleton {
    // 类加载时就立即初始化实例
    private static final Singleton INSTANCE = new Singleton();

    // 私有化构造方法，防止外部new
    private Singleton() {};

    // 提供全局访问点
    public static Singleton getInstance() {
        return INSTANCE;
    }
}
```

这种写法简单直接，但存在一个潜在问题：无论程序是否用到这个`Singleton`实例，它都会在类加载时被创建，可能占用不必要的资源。

## 懒汉式单例及其线程安全问题

为了解决“饿汉式”可能带来的资源浪费问题，我们引入了“懒汉式”单例，即**在第一次使用时才创建实例**。

以下是懒汉式单例的初始写法：

```java
public class Singleton {
    private static Singleton instance;

    private Singleton() {};

    public static Singleton getInstance() {
        if (instance == null) {
            instance = new Singleton();
        }
        return instance;
    }
}
```

然而，这种写法在多线程环境下存在严重问题。当多个线程同时调用`getInstance()`方法时，它们可能都通过了`instance == null`的判断，从而导致创建多个实例，破坏了单例的唯一性。

为了验证这个问题，我们可以用以下代码模拟多线程环境：

```java
public static void main(String[] args) {
    for (int i = 0; i < 100; i++) {
        new Thread(() -> {
            System.out.println(Singleton.getInstance().hashCode());
        }).start();
    }
}
```

运行后，控制台会打印出多个不同的哈希码，证明创建了多个对象。

## 使用synchronized保证线程安全

为了解决线程安全问题，最直接的想法是使用`synchronized`关键字对整个`getInstance()`方法加锁。

```java
public static synchronized Singleton getInstance() {
    if (instance == null) {
        instance = new Singleton();
    }
    return instance;
}
```

![](img/55d95b144cff14d948181543b8137716_5.png)

这种方法可以保证线程安全，但锁的粒度太粗。每次调用`getInstance()`方法都需要获取锁，即使实例已经创建，这会造成不必要的性能开销。

![](img/55d95b144cff14d948181543b8137716_7.png)

## 双重检查锁（DCL）的引入

为了减小锁的粒度，我们只在实例未创建时才进行同步，于是引入了**双重检查锁（Double Check Lock）** 模式。

以下是DCL的经典写法：

```java
public class Singleton {
    private static Singleton instance;

    private Singleton() {};

    public static Singleton getInstance() {
        // 第一次检查：避免实例已创建后的无谓加锁
        if (instance == null) {
            synchronized (Singleton.class) {
                // 第二次检查：防止首次创建时的多线程问题
                if (instance == null) {
                    instance = new Singleton();
                }
            }
        }
        return instance;
    }
}
```

这种写法看起来完美：既保证了线程安全，又将同步范围控制在了最小。然而，它依然存在一个隐蔽但致命的问题。

## DCL的隐患：指令重排序

要理解这个问题，我们需要回顾对象初始化的过程和CPU的指令重排序。

**对象`new`操作并非原子操作**，它大致分为三步：
1.  **分配内存空间**，并赋予成员变量默认值（如0， null）。
2.  **执行构造方法**，进行初始化（赋予我们设定的值，如8）。
3.  **建立关联**，将内存地址赋值给引用变量`instance`。

![](img/55d95b144cff14d948181543b8137716_9.png)

CPU和JVM为了优化性能，可能会对指令进行**重排序**。这意味着步骤2和步骤3的执行顺序可能被颠倒。即可能出现：先分配内存并建立关联（`instance`不再为`null`），但还未执行构造方法初始化。

考虑以下并发场景：
1.  线程A进入同步块，开始执行`instance = new Singleton();`。
2.  由于指令重排，线程A先执行了步骤1和步骤3（`instance`已指向一块内存，但对象未初始化），此时被挂起。
3.  线程B调用`getInstance()`，在第一次检查时发现`instance != null`，于是直接返回了这个**尚未初始化完成**的半成品对象。
4.  线程B使用这个不完整的对象，可能导致程序出错。

## 解决方案：volatile关键字

要解决DCL的指令重排序问题，需要将`instance`声明为`volatile`。

```java
public class Singleton {
    private static volatile Singleton instance;

    private Singleton() {};

    public static Singleton getInstance() {
        if (instance == null) {
            synchronized (Singleton.class) {
                if (instance == null) {
                    instance = new Singleton(); // 此处初始化受volatile保护
                }
            }
        }
        return instance;
    }
}
```

`volatile`关键字在这里起到了两个关键作用：
1.  **禁止指令重排序**：通过插入内存屏障（Memory Barrier），确保`new Singleton()`这个操作内部的步骤1、2、3按顺序执行。
2.  **保证可见性**：当一个线程完成对`instance`的写入后，能立即将修改同步到主内存，并使其他线程的本地缓存失效，从而让其他线程能立刻看到最新的值。

加上`volatile`后，DCL单例模式才是真正线程安全的完美实现。

## 总结

本节课中我们一起学习了Java面试中的经典问题——DCL单例模式。我们从最简单的单例实现开始，逐步分析了“饿汉式”、“懒汉式”的优缺点，并引出了线程安全问题。通过引入`synchronized`和优化锁粒度，我们得到了DCL模式。最后，我们深入剖析了DCL因CPU指令重排序而存在的隐患，并给出了最终的解决方案：使用`volatile`关键字来禁止重排序和保证可见性。理解这个过程，对于掌握Java并发编程的核心思想至关重要。