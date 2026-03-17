# Java多线程与锁机制：P28：自旋锁何时升级重量级锁 🔒

在本节课中，我们将学习Java对象在内存中的布局，并理解`synchronized`锁升级过程中，对象头（Mark Word）的关键作用。通过一个名为JOL（Java Object Layout）的工具，我们可以直观地观察对象在内存中的结构变化。

---

## 对象内存布局 🧱

上一节我们介绍了锁升级的基本概念，本节中我们来看看锁信息具体存储在对象的哪个部分。在Java中，一个对象在内存中由四部分构成。

以下是对象内存的四个组成部分：

1.  **Mark Word**：存储对象的哈希码、GC分代年龄、锁状态标志、线程持有的锁、偏向线程ID等信息。这是锁升级过程中信息变化的核心区域。
2.  **Class Pointer**：指向对象所属类元数据（`Class`对象）的指针，用于确定对象的类型。
3.  **Instance Data**：对象中各个实例字段的数据。
4.  **Padding**：对齐填充字节。为了确保对象起始地址是8字节的整数倍（64位JVM常见对齐方式），可能需要添加一些无意义的字节。

例如，一个没有任何成员变量的`Object`对象，在64位JVM（开启指针压缩）下，其内存布局如下代码所示，总大小为16字节：

![](img/a1776d4b4700b86a6a58aac09fba6bc7_1.png)

![](img/a1776d4b4700b86a6a58aac09fba6bc7_3.png)

```java
Object o = new Object();
System.out.println(ClassLayout.parseInstance(o).toPrintable());
```

![](img/a1776d4b4700b86a6a58aac09fba6bc7_5.png)

**对齐（Padding）** 是为了提高内存访问效率。可以想象成用标准尺寸的集装箱运输货物，即使货物体积不足，也会使用一个完整的集装箱，以避免零散搬运带来的低效。

![](img/a1776d4b4700b86a6a58aac09fba6bc7_7.png)

---

## 使用JOL观察对象头 👀

理解了对象的基本结构后，我们使用JOL工具来观察一个普通对象和上锁后对象的内存布局差异。

![](img/a1776d4b4700b86a6a58aac09fba6bc7_9.png)

![](img/a1776d4b4700b86a6a58aac09fba6bc7_11.png)

以下是使用JOL观察对象头的步骤：

![](img/a1776d4b4700b86a6a58aac09fba6bc7_13.png)

1.  引入JOL依赖（例如Maven坐标：`org.openjdk.jol:jol-core`）。
2.  创建一个对象并打印其布局。
3.  对该对象使用`synchronized`关键字上锁，再次打印其布局。

运行以下代码进行对比：

```java
Object o = new Object();
// 1. 查看新对象布局
System.out.println("新对象:");
System.out.println(ClassLayout.parseInstance(o).toPrintable());

![](img/a1776d4b4700b86a6a58aac09fba6bc7_15.png)

![](img/a1776d4b4700b86a6a58aac09fba6bc7_17.png)

synchronized (o) {
    // 2. 查看上锁后对象布局
    System.out.println("上锁后对象:");
    System.out.println(ClassLayout.parseInstance(o).toPrintable());
}
```

通过对比输出，我们可以发现对象头（Mark Word）中的内容发生了变化。**给一个对象上锁，本质上就是修改该对象Mark Word中的特定比特位，以记录锁状态和持有锁的线程信息。** 这正是锁升级（如从无锁到偏向锁、轻量级锁、重量级锁）在内存层面的体现。

---

## 总结与课程展望 🚀

本节课中我们一起学习了Java对象的内存布局，并借助JOL工具直观地看到了`synchronized`锁对对象头（Mark Word）的修改。这帮助我们理解了锁升级的底层基础——锁信息是存储在对象本身的。

锁升级的详细过程（如自旋次数、何时升级为重量级锁等）涉及更复杂的位标志判断，在我们的系统课程中会有深入剖析。我们的课程体系庞大，包含超过1500课时的深度内容，采用“知识点+项目”双驱动模式，旨在通过系统、细致、落地的讲解，帮助学员从底层到应用全面掌握Java核心技术，并实现技能提升与职业发展的目标。

![](img/a1776d4b4700b86a6a58aac09fba6bc7_19.png)

---
*（注：本教程根据公开课内容整理，聚焦于技术原理讲解，省略了课程推广及相关案例展示部分。）*