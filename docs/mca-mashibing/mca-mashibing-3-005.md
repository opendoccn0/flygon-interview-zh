# 005：对象的内存布局（大厂必问题）🔍

在本节课中，我们将要学习Java对象在HotSpot虚拟机内存中的具体布局。理解对象的内存布局是深入学习`synchronized`等并发机制的基础，也是大厂面试中的高频考点。

---

上一节我们介绍了系统调用和用户态/内核态的切换。本节中我们来看看一个Java对象在堆内存中究竟是如何存储的。

首先需要明确，对象的内存布局与具体的JVM实现有关。我们今天讲解的是HotSpot虚拟机的实现。当我们使用`new`关键字创建一个对象时，它在堆内存中的布局由以下四个部分构成：

以下是对象内存布局的四个组成部分：

1.  **Mark Word（标记字）**：占用**8个字节**。它是一个多功能区域，记录了对象自身的运行时数据，如哈希码（HashCode）、GC分代年龄、锁状态标志、线程持有的锁、偏向线程ID等。**锁信息（synchronized）就记录在这里**。
2.  **Class Pointer（类型指针）**：默认开启压缩时占用**4个字节**。它指向该对象的类元数据（`Class`对象），JVM通过这个指针来确定这个对象是哪个类的实例。
3.  **Instance Data（实例数据）**：这部分存储了对象中各个成员变量的值。其大小完全取决于你定义的成员变量的类型和数量。例如，一个`int`类型占4字节，一个`long`类型占8字节。
4.  **Padding（对齐填充）**：这部分不是必然存在的。HotSpot虚拟机要求对象的起始地址必须是8字节的整数倍，即**对象的大小必须是8字节的整数倍**。对齐填充就是为了满足这个要求而额外占位的空白字节。

我们可以用一个简单的公式来描述一个对象的总大小：
`对象大小 = Mark Word + Class Pointer + Instance Data + Padding`

其中，Padding的大小由以下计算决定：`Padding = (对象总大小 % 8 == 0) ? 0 : (8 - 对象总大小 % 8)`。

---

![](img/de79b20164b8ac30b4402d12c70a4adb_1.png)

![](img/de79b20164b8ac30b4402d12c70a4adb_2.png)

为了验证上述理论，我们可以使用一个名为`Java Object Layout (JOL)`的工具，它来自OpenJDK，可以直观地查看对象的内存布局。

![](img/de79b20164b8ac30b4402d12c70a4adb_4.png)

以下是使用JOL的示例代码：

![](img/de79b20164b8ac30b4402d12c70a4adb_6.png)

```java
import org.openjdk.jol.info.ClassLayout;

![](img/de79b20164b8ac30b4402d12c70a4adb_8.png)

public class JOLDemo {
    public static void main(String[] args) {
        Object o = new Object();
        System.out.println(ClassLayout.parseInstance(o).toPrintable());
    }
}
```

![](img/de79b20164b8ac30b4402d12c70a4adb_10.png)

运行这段代码，你会得到类似下面的输出（具体数值可能因环境而异）：

```
java.lang.Object object internals:
 OFFSET  SIZE   TYPE DESCRIPTION                               VALUE
      0     4        (object header)                           01 00 00 00 (00000001 00000000 00000000 00000000) (1)
      4     4        (object header)                           00 00 00 00 (00000000 00000000 00000000 00000000) (0)
      8     4        (object header)                           e5 01 00 f8 (11100101 00000001 00000000 11111000) (-134217243)
     12     4        (loss due to the next object alignment)
Instance size: 16 bytes
Space losses: 0 bytes internal + 4 bytes external = 4 bytes total
```

输出解析：
*   `OFFSET 0-7`：这8个字节是**Mark Word**。
*   `OFFSET 8-11`：这4个字节是**Class Pointer**，指向`Object.class`。
*   `OFFSET 12-15`：这4个字节就是**Padding**，因为前12字节（8+4）不是8的倍数，所以补充了4个字节，使总大小达到16字节（8的倍数）。
*   由于`Object`类没有实例变量，所以没有**Instance Data**部分。

![](img/de79b20164b8ac30b4402d12c70a4adb_12.png)

---

理解了普通对象的内存布局后，我们来看看`synchronized`关键字对对象布局产生了什么影响。

![](img/de79b20164b8ac30b4402d12c70a4adb_14.png)

以下是加锁前后的对象布局对比代码：

```java
public class JOLDemo {
    public static void main(String[] args) {
        Object o = new Object();
        System.out.println("===== 加锁前 =====");
        System.out.println(ClassLayout.parseInstance(o).toPrintable());

        synchronized (o) {
            System.out.println("===== 加锁后 =====");
            System.out.println(ClassLayout.parseInstance(o).toPrintable());
        }
    }
}
```

![](img/de79b20164b8ac30b4402d12c70a4adb_16.png)

运行后对比输出，你会发现**加锁前后，对象的Mark Word部分发生了变化**。这清晰地证明了：在HotSpot虚拟机的实现中，给一个对象加锁（`synchronized`），本质上是修改了该对象**Mark Word**中的数据，以记录锁状态、持有锁的线程等信息。

---

![](img/de79b20164b8ac30b4402d12c70a4adb_18.png)

关于Mark Word，它内部的结构非常精妙，像一个位图（Bitmap），在不同状态下（无锁、偏向锁、轻量级锁、重量级锁、GC标记），这64位（或32位）空间被复用来存储不同的信息。

![](img/de79b20164b8ac30b4402d12c70a4adb_20.png)

如果你想深入了解，可以查阅HotSpot源码中的`markOop.hpp`文件。其注释清晰地描述了64位Mark Word的布局，例如：
*   最低2-3位表示**锁状态标志**。
*   根据锁状态的不同，其他位分别用于存储：线程ID、epoch、指向栈中锁记录的指针、指向重量级锁（Monitor）的指针、分代年龄、哈希码等。

![](img/de79b20164b8ac30b4402d12c70a4adb_22.png)

![](img/de79b20164b8ac30b4402d12c70a4adb_24.png)

![](img/de79b20164b8ac30b4402d12c70a4adb_26.png)

---

![](img/de79b20164b8ac30b4402d12c70a4adb_28.png)

![](img/de79b20164b8ac30b4402d12c70a4adb_29.png)

本节课中我们一起学习了Java对象在HotSpot虚拟机中的内存布局。我们了解到一个对象由**Mark Word**、**Class Pointer**、**Instance Data**和可选的**Padding**组成。其中，**Mark Word是理解`synchronized`锁机制的关键**，因为锁信息就存储在这里。通过JOL工具，我们可以直观地验证这一理论，观察加锁前后对象头部的变化。掌握这些知识，是进一步学习Java并发编程和JVM调优的重要基石。