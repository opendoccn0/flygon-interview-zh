# 016：Hotspot底层原理与锁升级

在本节课中，我们将要学习Java中`synchronized`关键字的底层实现原理，特别是Hotspot虚拟机中对象的内存布局以及锁的升级过程。通过一个简单的实验，我们将直观地看到锁状态在对象头中的变化。

## 对象内存布局 🧱

上一节我们介绍了`synchronized`的优化过程，本节中我们来看看这些优化是如何在对象内存中体现的。首先，我们需要了解一个Java对象在Hotspot虚拟机内存中的存储布局。请注意，这是Hotspot的具体实现，并非JVM规范强制要求。

一个普通对象在内存中的布局分为四个部分：

以下是对象内存布局的四个组成部分：

1.  **Mark Word（标记字）**：占8字节（64位JVM）。它记录了对象自身的运行时数据，如哈希码、GC分代年龄、锁状态标志等。
2.  **Class Pointer（类型指针）**：指向对象所属的类元数据（`Class`对象）的指针。例如，`new Object()`的对象，其指针指向`Object.class`。
3.  **Instance Data（实例数据）**：存储对象真正的有效信息，即我们在代码中定义的各种类型的成员变量。
4.  **Padding（对齐填充）**：这部分不是必然存在。Hotspot要求对象起始地址必须是8字节的整数倍。如果前三个部分的总大小不是8的倍数，就需要通过对齐填充来补全。

对齐填充的目的是为了提高CPU读取数据的效率。可以想象成用标准尺寸的集装箱装货，即使货物体积小，也使用完整集装箱，这样在搬运和堆叠时效率更高，避免了内存碎片。

## 使用JOL观察内存布局 🔍

为了验证上述理论，我们可以使用一个名为JOL（Java Object Layout）的工具来观察对象的内存布局。JOL是OpenJDK提供的框架，使用起来非常简单。

以下是使用JOL打印`Object`对象内存布局的示例代码：

```java
import org.openjdk.jol.info.ClassLayout;

public class JOLSample {
    public static void main(String[] args) {
        Object o = new Object();
        System.out.println(ClassLayout.parseInstance(o).toPrintable());
    }
}
```

运行上述代码，会输出类似以下内容（具体数值可能因环境而异）：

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
*   **0-7字节**：前8个字节是`Mark Word`。
*   **8-11字节**：接下来的4个字节是`Class Pointer`（可能被压缩）。
*   **12-15字节**：由于前12字节不是8的倍数，这里补充了4字节的`Padding`对齐。
*   因此，一个最简单的`Object`对象在64位JVM中占用了**16字节**。

## Mark Word与锁信息 🔒

现在，我们来探究`Mark Word`的核心作用。`synchronized`给对象上锁，本质上就是修改了对象头中的`Mark Word`。

我们通过一个实验来观察。以下是给对象加锁前后，其内存布局的变化：

```java
public class JOLSample {
    public static void main(String[] args) {
        Object o = new Object();
        System.out.println("加锁前：");
        System.out.println(ClassLayout.parseInstance(o).toPrintable());

        synchronized (o) {
            System.out.println("加锁中：");
            System.out.println(ClassLayout.parseInstance(o).toPrintable());
        }
    }
}
```

对比两次打印结果，你会发现`Mark Word`（前8字节）的内容发生了明显变化。这直接证明了**锁信息记录在`Mark Word`中**。

除了锁信息，`Mark Word`还负责存储对象的哈希码（HashCode）和垃圾回收（GC）标记等信息。它在Hotspot实现中扮演了多重角色。

![](img/d70c5a8da9f9102342b39036e9f11269_1.png)

## 锁升级过程详解 📈

![](img/d70c5a8da9f9102342b39036e9f11269_3.png)

`synchronized`的优化被称为“锁升级”，其状态就体现在`Mark Word`的位信息中。在64位Hotspot中，锁状态主要由最低的几位来标识。

以下是主要的锁状态及其在`Mark Word`中的标志（以特定实现为例，具体位可能因版本而异）：

*   **无锁状态 (001)**：对象刚被创建时的状态。
*   **偏向锁 (101)**：适用于只有一个线程访问同步块的场景。Mark Word会记录偏向的线程ID。
*   **轻量级锁/自旋锁 (00)**：当有少量线程竞争时，锁会升级为此状态。线程会通过CAS操作和自旋尝试获取锁。
*   **重量级锁 (10)**：当竞争激烈，线程自旋超过一定次数后，锁会升级为重量级锁。此时，未获取到锁的线程会被挂起，进入操作系统内核的等待队列。

![](img/d70c5a8da9f9102342b39036e9f11269_5.png)

![](img/d70c5a8da9f9102342b39036e9f11269_7.png)

我们之前JOL实验的输出中，`Mark Word`第一个字节的最后三位（注意字节序，通常为小端存储，低位在前）从`001`（无锁）变成了`000`（轻量级锁），这就是一个简单的锁升级过程的直观体现。

**关于字节序的说明**：在读取`Mark Word`的位标志时，需要注意系统的字节序（Endianness）。Java内部通常采用小端模式（Little Endian），即低位字节排在内存的低地址端。因此，在我们查看的十六进制输出中，**第一个字节的最低位**实际上对应着整个`Mark Word`的**最低有效位**。这就是为什么我们分析锁标志位时，要看输出中第一个字节的最后几位。

## 总结

本节课中我们一起学习了：
1.  Java对象在Hotspot中的内存布局，包括`Mark Word`、`Class Pointer`、实例数据和对齐填充四部分。
2.  使用JOL工具可以直观地查看对象的内存布局。
3.  `synchronized`关键字给对象上锁，本质是修改对象头中的`Mark Word`。
4.  锁升级是`synchronized`的关键优化，其状态（无锁、偏向锁、轻量级锁、重量级锁）通过`Mark Word`中的特定位来标识。

![](img/d70c5a8da9f9102342b39036e9f11269_9.png)

理解这些底层原理，有助于我们更好地理解`synchronized`的工作机制，并明白为什么在简单的同步场景下，优先使用`synchronized`是一个高效的选择。