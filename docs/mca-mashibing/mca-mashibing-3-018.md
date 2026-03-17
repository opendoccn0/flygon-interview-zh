# 018：锁的特性 🔒

![](img/9d50ae848071bdf8f8d27226ebe0f13e_0.png)

在本节课中，我们将要学习 `synchronized` 关键字的一些核心特性，特别是如何锁定当前对象以及静态方法的锁定方式。理解这些特性对于编写正确的并发程序至关重要。

## 锁定当前对象

![](img/9d50ae848071bdf8f8d27226ebe0f13e_2.png)

上一节我们介绍了使用特定对象作为锁的基本概念。本节中我们来看看如何更方便地锁定当前对象。

如果每次都定义一个新的 `Object` 对象作为锁，操作会非常繁琐。每次都需要创建一个新的对象。因此，有一个更简单的方式是使用 `synchronized(this)`，直接锁定当前对象。

![](img/9d50ae848071bdf8f8d27226ebe0f13e_4.png)

```java
synchronized(this) {
    // 需要同步的代码块
}
```

## synchronized 方法

![](img/9d50ae848071bdf8f8d27226ebe0f13e_6.png)

![](img/9d50ae848071bdf8f8d27226ebe0f13e_8.png)

那么如果你要锁定当前对象，其实完全可以写成 `public synchronized` 方法。所以，`synchronized` 方法和 `synchronized(this)` 在功能上是等值的。

![](img/9d50ae848071bdf8f8d27226ebe0f13e_9.png)

```java
public synchronized void method() {
    // 方法体
}
```

`synchronized` 方法和 `synchronized(this)` 在执行代码时，其锁定机制是一样的。

## 静态方法的锁定

静态方法（`static` 方法）没有 `this` 对象，因为不需要实例化类就能执行该方法。这时如果在静态方法上加 `synchronized`，它代表的是 `synchronized(T.class)`。

说到 `T.class`，需要知道每个 `.class` 文件被加载到内存后，会生成一个对应的 `Class` 对象。这里的 `synchronized(T.class)` 锁定的就是这个 `Class` 对象。

![](img/9d50ae848071bdf8f8d27226ebe0f13e_11.png)

```java
public static synchronized void staticMethod() {
    // 方法体
}
// 等价于
public static void staticMethod() {
    synchronized(T.class) {
        // 方法体
    }
}
```

![](img/9d50ae848071bdf8f8d27226ebe0f13e_13.png)

它也是一个对象，是 `Class` 类的对象。除了锁定的目标特殊，其锁机制与其他对象锁没有任何区别。

![](img/9d50ae848071bdf8f8d27226ebe0f13e_15.png)

---

![](img/9d50ae848071bdf8f8d27226ebe0f13e_16.png)

本节课中我们一起学习了 `synchronized` 的两种主要使用方式：锁定当前实例对象（通过 `synchronized(this)` 或同步实例方法）和锁定类的 `Class` 对象（通过 `synchronized(T.class)` 或同步静态方法）。理解这两种锁定范围的区别，是掌握对象级别锁和类级别锁的关键。