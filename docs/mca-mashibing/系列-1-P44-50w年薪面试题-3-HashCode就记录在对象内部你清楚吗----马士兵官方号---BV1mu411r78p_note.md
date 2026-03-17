# Java对象内存布局：P44：3：深入理解对象头与指针压缩

![](img/52703df38187e2348880fd81d716688d_1.png)

在本节课中，我们将要学习Java对象在内存中的布局，特别是对象头的构成，以及64位JVM中指针压缩的原理。理解这些底层知识对于回答高级面试题和进行性能调优至关重要。

## 对象大小与指针压缩

上一节我们介绍了对象的基本内存布局，本节中我们来看看对象大小的计算以及一个关键特性：指针压缩。

一个看似简单的问题是：一个空的`Object`对象在内存中占多少字节？答案是**16字节**。这16字节主要包含对象头和对齐填充。

![](img/52703df38187e2348880fd81d716688d_3.png)

但对象的大小并非完全固定，它受到JVM位数和运行参数的影响。我们首先需要了解当前使用的JVM是32位还是64位。可以通过命令行输入`java -version`来查看。

![](img/52703df38187e2348880fd81d716688d_5.png)

在64位机器中，理论上一个指针（或引用）的长度应该是**8字节**，因为其寻址能力是2的64次方。然而，在观察Java对象布局时，我们常常发现引用的大小显示为**4字节**。

这引出了JVM的一个重要优化：**指针压缩**。

![](img/52703df38187e2348880fd81d716688d_7.png)

以下是验证和操作指针压缩的步骤：

![](img/52703df38187e2348880fd81d716688d_9.png)

1.  查看JVM默认参数，寻找指针压缩设置。
    ```bash
    java -XX:+PrintCommandLineFlags -version
    ```
    在输出中，你会看到类似 `-XX:+UseCompressedClassPointers` 和 `-XX:+UseCompressedOops` 的参数。`+`号表示启用。

![](img/52703df38187e2348880fd81d716688d_11.png)

![](img/52703df38187e2348880fd81d716688d_13.png)

2.  关闭类指针压缩，观察对象头变化。
    ```bash
    java -XX:-UseCompressedClassPointers YourClassName
    ```
    此时，对象头中的`Class Pointer`部分会从4字节变为8字节，导致整个对象头变大。

3.  关闭普通对象指针压缩，观察引用大小变化。
    ```bash
    java -XX:-UseCompressedOops YourClassName
    ```
    此时，对象中的引用字段（如`String`类型字段）的大小会从4字节变为8字节。

**为什么默认启用压缩？**
因为对于绝大多数应用，4字节（32位寻址，最大支持4GB）的寻址空间已经足够。启用压缩可以显著节省内存空间，尤其是在存在大量小对象的场景中。只有当堆内存超过32GB时，压缩指针才会失效。

![](img/52703df38187e2348880fd81d716688d_15.png)

![](img/52703df38187e2348880fd81d716688d_17.png)

![](img/52703df38187e2348880fd81d716688d_19.png)

## 深入对象头：Mark Word

聊完指针压缩，我们进入更核心也更复杂的部分：对象头，特别是其中的**Mark Word**。这是面试的重灾区。

![](img/52703df38187e2348880fd81d716688d_21.png)

![](img/52703df38187e2348880fd81d716688d_23.png)

![](img/52703df38187e2348880fd81d716688d_25.png)

![](img/52703df38187e2348880fd81d716688d_27.png)

对象头主要包含两部分：
*   **Mark Word**：用于存储对象自身的运行时数据，如哈希码、GC分代年龄、锁状态标志等。
*   **Class Pointer**：指向对象类元数据的指针，JVM通过它来确定对象是哪个类的实例。

其中，**Mark Word**在64位JVM中占**8字节**，其内容会根据对象的状态动态变化。它主要记录三类关键信息：

1.  **哈希码 (Identity Hash Code)**：对象的原始哈希码（未重写`hashCode()`方法时的值）。
2.  **锁信息**：与`synchronized`关键字相关的锁状态（无锁、偏向锁、轻量级锁、重量级锁）。
3.  **GC标记**：垃圾回收相关的信息，如分代年龄。

我们可以通过实验来验证前两点：

以下是验证Mark Word内容的示例思路：

```java
// 1. 查看一个普通对象的布局
Object obj = new Object();
// 使用JOL工具打印对象布局
System.out.println(ClassLayout.parseInstance(obj).toPrintable());

// 2. 调用hashCode后，再次查看布局
obj.hashCode();
System.out.println(ClassLayout.parseInstance(obj).toPrintable());
// 对比两次输出，Mark Word部分发生了变化，写入了哈希码。

// 3. 给对象加锁后，查看布局
synchronized (obj) {
    System.out.println(ClassLayout.parseInstance(obj).toPrintable());
}
// 观察Mark Word，其内容变为与锁相关的信息。
```

**核心结论：**
*   对象的`identityHashCode`一经计算，就会存储在**Mark Word**中，后续调用直接获取，不会改变。
*   当一个对象被用作`synchronized`的锁时，其锁状态（哪个线程持有、锁的等级等）也记录在**Mark Word**中。这使得JVM可以高效地管理同步状态。

## 总结

本节课中我们一起学习了：
1.  **对象大小与指针压缩**：64位JVM默认启用指针压缩（`UseCompressedOops`/`UseCompressedClassPointers`），将引用和类指针压缩为4字节以节省内存。可通过JVM参数控制其开关。
2.  **对象头结构**：对象头包含Mark Word和Class Pointer。Class Pointer指向类元信息。
3.  **Mark Word的核心作用**：它是一个动态的结构，主要记录对象的**哈希码**、**锁状态信息**和**GC标记**。这是理解Java对象并发和内存管理的基础。

![](img/52703df38187e2348880fd81d716688d_29.png)

理解这些底层细节，能帮助你更好地分析内存使用、理解同步机制，并从容应对高级技术面试。