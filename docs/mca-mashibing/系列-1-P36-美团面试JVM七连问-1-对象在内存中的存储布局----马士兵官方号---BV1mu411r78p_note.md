# JVM面试精讲：P36：美团面试JVM七连问：1.对象在内存中的存储布局？ 🧠

在本节课中，我们将要学习一个在大型互联网公司面试中经常出现的核心JVM问题：Java对象在内存中的存储布局。理解这个布局是深入理解JVM内存管理、垃圾回收和同步机制的基础。我们将通过简单的代码演示，直观地展示一个对象在堆内存中究竟是如何组织的。

上一节我们介绍了本系列课程要解决的九个JVM难题，本节中我们来看看第一个核心问题：对象在内存中的存储布局到底长什么样。

## 对象内存布局详解 📐

一个普通的Java对象在内存（堆）中的存储布局，可以清晰地分为四个部分。以下是这四个部分的构成：

1.  **Mark Word**：这部分占8个字节（在64位JVM上），它就像一个对象的“身份证”和“状态记录本”。
2.  **类型指针 (Class Pointer)**：这部分指向该对象的类元数据（`T.class`），告诉JVM这个对象是哪个类的实例。
3.  **实例数据 (Instance Data)**：这部分存储了对象中所有成员变量的具体值。
4.  **对齐填充 (Padding)**：这部分是为了让整个对象的总大小是8字节的整数倍，以满足内存对齐的要求，提高CPU访问效率。

我们可以用一个简单的公式来描述一个对象的总大小：
`对象总大小 = Mark Word (8字节) + 类型指针 (4/8字节) + ∑实例数据大小 + 对齐填充字节`

为了让大家深刻理解这个布局，我们使用一个名为JOL（Java Object Layout）的工具库来实际查看。JOL可以让我们直观地看到一个Java对象在内存中的字节级布局。

![](img/ef643a236b80d85e65312d68f46ada22_1.png)

以下是演示代码的核心部分：

![](img/ef643a236b80d85e65312d68f46ada22_3.png)

```java
// 引入JOL库后，分析一个空对象
Object obj = new Object();
System.out.println(ClassLayout.parseInstance(obj).toPrintable());

// 分析一个包含成员变量的对象
class T {
    int m;
}
T t = new T();
System.out.println(ClassLayout.parseInstance(t).toPrintable());
```

运行上述代码，JOL会输出类似以下的内容（具体数字可能因JVM配置不同而略有差异）：

```
java.lang.Object object internals:
 OFFSET  SIZE   TYPE DESCRIPTION                               VALUE
      0     4        (object header)                           01 00 00 00 (00000001 00000000 00000000 00000000) (1)
      4     4        (object header)                           00 00 00 00 (00000000 00000000 00000000 00000000) (0)
      8     4        (object header)                           e5 01 00 f8 (11100101 00000001 00000000 11111000) (-134217243)
     12     4        (loss due to the next object alignment)
Instance size: 16 bytes
```

我们来解读这个输出：
*   **前8个字节（0-7）** 是 `Mark Word`。
*   **接着的4个字节（8-11）** 是压缩后的 `类型指针`，指向 `Object.class`。
*   由于 `Object` 没有实例数据，所以接下来是 **对齐填充**。因为 `8 + 4 = 12` 字节，不能被8整除，所以补充了4个字节，使总大小达到16字节。

如果我们创建一个包含 `int m` 成员变量的类 `T` 的对象，其布局会变成：`Mark Word (8字节) + 类型指针 (4字节) + int m (4字节) = 16字节`，刚好是8的倍数，因此无需对齐填充。

![](img/ef643a236b80d85e65312d68f46ada22_5.png)

## 深入对象头：Mark Word 🔍

![](img/ef643a236b80d85e65312d68f46ada22_7.png)

对象的前两部分（Mark Word 和 类型指针）合称为 **对象头 (Object Header)**。其中，**Mark Word 是面试的重灾区**，因为它存储了对象运行时至关重要的多种数据。

以下是Mark Word中通常包含的信息（具体布局因JVM实现和对象状态而异）：

*   **锁状态信息**：记录对象当前的锁状态（无锁、偏向锁、轻量级锁、重量级锁）。
*   **哈希码 (HashCode)**：调用 `hashCode()` 方法后，结果会缓存于此。
*   **GC分代年龄**：对象经历垃圾回收的次数，用于分代回收。
*   **线程持有的锁**等。

![](img/ef643a236b80d85e65312d68f46ada22_9.png)

我们可以通过代码观察锁信息对Mark Word的影响：

![](img/ef643a236b80d85e65312d68f46ada22_11.png)

```java
T t = new T();
System.out.println(“刚创建的对象:”);
System.out.println(ClassLayout.parseInstance(t).toPrintable());

![](img/ef643a236b80d85e65312d68f46ada22_13.png)

synchronized (t) {
    System.out.println(“上锁后的对象:”);
    System.out.println(ClassLayout.parseInstance(t).toPrintable());
}
System.out.println(“释放锁后的对象:”);
System.out.println(ClassLayout.parseInstance(t).toPrintable());
```

运行后你会发现，对象上锁前后，其Mark Word部分的比特位发生了明显变化。这正是synchronized关键字在底层通过修改对象头来实现同步的直观体现。同样，调用 `t.hashCode()` 后，哈希值也会被记录在Mark Word中。

## 总结 📝

本节课中我们一起学习了Java对象在内存中的存储布局。我们了解到，一个对象由 **对象头（Mark Word和类型指针）**、**实例数据** 和 **对齐填充** 四部分组成。我们使用JOL工具验证了这一结构，并重点探讨了对象头，特别是Mark Word中存储的锁状态、哈希码等关键运行时数据。理解这个布局是回答后续关于对象创建、定位、分配等高级JVM问题的基础。

![](img/ef643a236b80d85e65312d68f46ada22_15.png)

在下一节中，我们将基于对对象布局的理解，探讨“对象是如何被创建的？”这个过程。