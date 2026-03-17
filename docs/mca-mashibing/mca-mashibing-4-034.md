# 034：锁的特性 🔒

![](img/8441fdefba2615ec250b0416859753a3_0.png)

在本节课中，我们将要学习 `synchronized` 关键字在Java多线程编程中的几种使用方式及其特性。我们将重点探讨锁定当前对象、同步方法以及静态同步方法的区别与等价关系，帮助初学者理解如何有效地使用锁来保证线程安全。

## 锁定当前对象

![](img/8441fdefba2615ec250b0416859753a3_2.png)

上一节我们介绍了锁的基本概念，本节中我们来看看如何更方便地使用锁。如果每次加锁都需要显式地创建一个新的 `Object` 对象，操作会非常繁琐。

为了避免这种麻烦，最简单的方式是使用 `synchronized(this)` 来锁定当前对象。

![](img/8441fdefba2615ec250b0416859753a3_4.png)

```java
synchronized(this) {
    // 需要同步的代码块
}
```

## 同步方法与 synchronized(this) 的等价性

![](img/8441fdefba2615ec250b0416859753a3_6.png)

如果你要锁定当前对象，完全可以将其写成一个 `public synchronized` 方法。

![](img/8441fdefba2615ec250b0416859753a3_8.png)

因此，`synchronized` 方法和 `synchronized(this)` 在锁定当前对象 `this` 并执行代码块时，其效果是等值的。

![](img/8441fdefba2615ec250b0416859753a3_9.png)

```java
public synchronized void method() {
    // 方法体
}
// 等价于
public void method() {
    synchronized(this) {
        // 方法体
    }
}
```

## 静态同步方法

静态方法（`static` 方法）没有 `this` 对象，因为不需要创建类的实例就能执行该方法。

如果在静态方法上添加 `synchronized` 关键字，它代表的是 `synchronized(T.class)`。这里的 `T.class` 指的是 `T` 这个类的 `Class` 对象。

每个 `.class` 文件被加载到内存后，都会生成一个对应的 `Class` 类的对象。因此，`synchronized T.class` 锁定的就是这个 `Class` 对象。

![](img/8441fdefba2615ec250b0416859753a3_11.png)

```java
public static synchronized void staticMethod() {
    // 静态方法体
}
// 等价于
public static void staticMethod() {
    synchronized(T.class) {
        // 静态方法体
    }
}
```

![](img/8441fdefba2615ec250b0416859753a3_13.png)

它也是一个对象，只不过是 `Class` 类的对象，与其他对象在作为锁的用途上没有本质区别。

![](img/8441fdefba2615ec250b0416859753a3_15.png)

---

![](img/8441fdefba2615ec250b0416859753a3_17.png)

本节课中我们一起学习了 `synchronized` 关键字的三种主要使用方式：通过 `synchronized(this)` 锁定当前对象、使用同步方法（等价于 `synchronized(this)`），以及在静态方法上使用 `synchronized`（等价于 `synchronized(T.class)`）。理解这些等价关系有助于我们更灵活、更简洁地编写线程安全的代码。