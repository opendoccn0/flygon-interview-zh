# 184：磁盘IO 🖥️

![](img/473015ca4fd228bfe05fc3f71a3b0e3c_0.png)

![](img/473015ca4fd228bfe05fc3f71a3b0e3c_2.png)

![](img/473015ca4fd228bfe05fc3f71a3b0e3c_3.png)

![](img/473015ca4fd228bfe05fc3f71a3b0e3c_5.png)

![](img/473015ca4fd228bfe05fc3f71a3b0e3c_7.png)

在本节课中，我们将深入学习Java中的磁盘IO操作，特别是直接IO与缓冲IO的区别，以及NIO中`ByteBuffer`和`FileChannel`的核心概念。通过追踪系统调用和实际代码演示，你将理解为什么推荐使用缓冲IO，并掌握NIO中`ByteBuffer`的工作原理及其与文件通道的配合使用。

![](img/473015ca4fd228bfe05fc3f71a3b0e3c_9.png)

---

![](img/473015ca4fd228bfe05fc3f71a3b0e3c_11.png)

![](img/473015ca4fd228bfe05fc3f71a3b0e3c_13.png)

![](img/473015ca4fd228bfe05fc3f71a3b0e3c_15.png)

## 追踪系统调用：直接IO vs. 缓冲IO 🔍

![](img/473015ca4fd228bfe05fc3f71a3b0e3c_17.png)

![](img/473015ca4fd228bfe05fc3f71a3b0e3c_19.png)

![](img/473015ca4fd228bfe05fc3f71a3b0e3c_21.png)

上一节我们介绍了Page Cache，本节中我们来看看Java程序员在编写代码时，为什么推荐使用缓冲IO而非直接IO。

以下是追踪系统调用的步骤和观察结果：

1.  首先，我们运行一个使用基本IO方式（无缓冲）写入文件的Java程序。
2.  使用`strace`命令追踪该Java进程（例如进程ID 1350）的系统调用。
3.  在追踪文件（如`out.1350`）中，可以看到大量连续的`write`系统调用，每次只写入少量数据（例如字符串“123456789”）。
4.  每次`write`调用都意味着一次用户态到内核态的切换，这个过程涉及寄存器保护现场等操作，会消耗大量CPU时间。
5.  因此，直接IO方式写入速度较慢，原因在于单位时间内发生了太多次内核态切换，造成了时间浪费。

接下来，我们测试使用缓冲IO（`BufferedOutputStream`）的方式。

![](img/473015ca4fd228bfe05fc3f71a3b0e3c_23.png)

![](img/473015ca4fd228bfe05fc3f71a3b0e3c_25.png)

![](img/473015ca4fd228bfe05fc3f71a3b0e3c_27.png)

![](img/473015ca4fd228bfe05fc3f71a3b0e3c_28.png)

1.  运行使用缓冲IO写入文件的程序（参数为1，表示测试Buffer）。
2.  `BufferedOutputStream`内部有一个8KB的缓冲区。
3.  再次使用`strace`追踪，观察其系统调用。
4.  你会发现，同样是调用`write`，但每次写入的数据量是缓冲区的大小（例如8192字节），调用频率远低于直接IO。
5.  这种方式减少了用户态和内核态之间的切换次数，从而提升了IO效率。

![](img/473015ca4fd228bfe05fc3f71a3b0e3c_30.png)

![](img/473015ca4fd228bfe05fc3f71a3b0e3c_31.png)

![](img/473015ca4fd228bfe05fc3f71a3b0e3c_32.png)

**核心结论**：使用缓冲IO的核心优势在于**减少系统调用次数**，从而降低性能损耗。这个思想在网络IO（如多路复用器）中同样适用，都是为了减少昂贵的系统调用。

![](img/473015ca4fd228bfe05fc3f71a3b0e3c_34.png)

![](img/473015ca4fd228bfe05fc3f71a3b0e3c_36.png)

![](img/473015ca4fd228bfe05fc3f71a3b0e3c_37.png)

---

![](img/473015ca4fd228bfe05fc3f71a3b0e3c_39.png)

![](img/473015ca4fd228bfe05fc3f71a3b0e3c_41.png)

![](img/473015ca4fd228bfe05fc3f71a3b0e3c_43.png)

![](img/473015ca4fd228bfe05fc3f71a3b0e3c_44.png)

## NIO 基础：深入理解 ByteBuffer 📦

![](img/473015ca4fd228bfe05fc3f71a3b0e3c_46.png)

![](img/473015ca4fd228bfe05fc3f71a3b0e3c_48.png)

在开始讲解NIO中基于文件的`FileChannel`之前，我们需要先理解`ByteBuffer`这个核心组件。

`ByteBuffer`本质上是一个字节数组，并提供了一套API来方便地操作这个数组，例如`put`（填充数据）、`flip`（翻转）、`get`（获取数据）、`clear`（清除）等。

![](img/473015ca4fd228bfe05fc3f71a3b0e3c_50.png)

![](img/473015ca4fd228bfe05fc3f71a3b0e3c_51.png)

以下是`ByteBuffer`的关键状态属性及其演示：

*   **capacity**: 缓冲区总容量。
*   **limit**: 缓冲区中第一个不能被读或写的元素索引。
*   **position**: 下一个要被读或写的元素索引。

我们通过一段代码来演示其工作流程：

```java
ByteBuffer buffer = ByteBuffer.allocate(1024); // 在堆上分配一个1024字节的缓冲区
System.out.println("初始状态: " + buffer); // position=0, limit=1024, capacity=1024

buffer.put((byte)1);
buffer.put((byte)2);
buffer.put((byte)3);
System.out.println("put 3个字节后: " + buffer); // position=3, limit=1024, capacity=1024

buffer.flip(); // 翻转，准备读取
System.out.println("flip之后: " + buffer); // position=0, limit=3, capacity=1024

System.out.println("get 1个字节: " + buffer.get()); // 读取position=0的字节，position变为1
System.out.println("get之后: " + buffer); // position=1, limit=3, capacity=1024

buffer.compact(); // 压缩，将未读数据（position到limit之间）移动到数组开头，准备再次写入
System.out.println("compact之后: " + buffer); // position=2, limit=1024, capacity=1024
```

**状态转换图解**：
1.  **写入状态**：`put`操作使`position`向后移动。
2.  **切换至读取**：调用`flip()`，将`limit`设置为当前`position`，再将`position`重置为0。此时缓冲区可读范围是`[0, limit)`。
3.  **读取状态**：`get`操作使`position`向后移动。
4.  **切换至写入**：调用`compact()`，将未读取的数据（`position`到`limit`之间）复制到缓冲区起始处，然后将`position`设置到未读数据之后，`limit`设置为`capacity`，准备接受新的写入。

![](img/473015ca4fd228bfe05fc3f71a3b0e3c_53.png)

![](img/473015ca4fd228bfe05fc3f71a3b0e3c_55.png)

简单来说：**想从写到读，调用`flip()`；想从读到写，调用`compact()`或`clear()`。**

![](img/473015ca4fd228bfe05fc3f71a3b0e3c_57.png)

![](img/473015ca4fd228bfe05fc3f71a3b0e3c_59.png)

![](img/473015ca4fd228bfe05fc3f71a3b0e3c_61.png)

---

![](img/473015ca4fd228bfe05fc3f71a3b0e3c_62.png)

![](img/473015ca4fd228bfe05fc3f71a3b0e3c_63.png)

![](img/473015ca4fd228bfe05fc3f71a3b0e3c_65.png)

## NIO 文件操作：FileChannel 与 MappedByteBuffer 🗂️

![](img/473015ca4fd228bfe05fc3f71a3b0e3c_67.png)

![](img/473015ca4fd228bfe05fc3f71a3b0e3c_69.png)

![](img/473015ca4fd228bfe05fc3f71a3b0e3c_71.png)

理解了`ByteBuffer`后，我们将其与NIO的文件操作结合起来。NIO引入了`Channel`（通道）的概念，将输入输出统一，并且其操作基于`Buffer`。

![](img/473015ca4fd228bfe05fc3f71a3b0e3c_73.png)

![](img/473015ca4fd228bfe05fc3f71a3b0e3c_75.png)

![](img/473015ca4fd228bfe05fc3f71a3b0e3c_77.png)

以下是使用`RandomAccessFile`和`FileChannel`的示例流程：

![](img/473015ca4fd228bfe05fc3f71a3b0e3c_79.png)

![](img/473015ca4fd228bfe05fc3f71a3b0e3c_81.png)

![](img/473015ca4fd228bfe05fc3f71a3b0e3c_83.png)

![](img/473015ca4fd228bfe05fc3f71a3b0e3c_85.png)

1.  **创建与基本写入**：
    ```java
    RandomAccessFile raf = new RandomAccessFile("out.txt", "rw");
    raf.write("hello 马士兵\n".getBytes());
    raf.write("hello 肖婉珠\n".getBytes());
    ```
    此时数据在Page Cache中，尚未刷写到磁盘。

![](img/473015ca4fd228bfe05fc3f71a3b0e3c_87.png)

![](img/473015ca4fd228bfe05fc3f71a3b0e3c_89.png)

![](img/473015ca4fd228bfe05fc3f71a3b0e3c_90.png)

![](img/473015ca4fd228bfe05fc3f71a3b0e3c_92.png)

2.  **随机读写（seek）**：
    ```java
    raf.seek(4); // 将指针移动到文件第4个字节处（0-based）
    raf.write("圈圈叉叉".getBytes());
    ```
    `seek()`方法可以灵活移动文件指针，实现随机访问或断点续传等功能。

![](img/473015ca4fd228bfe05fc3f71a3b0e3c_94.png)

3.  **获取 FileChannel 并内存映射（MappedByteBuffer）**：
    ```java
    FileChannel fc = raf.getChannel();
    // 映射文件0-4096字节区域到内存，模式为读写
    MappedByteBuffer mappedBuffer = fc.map(FileChannel.MapMode.READ_WRITE, 0, 4096);
    mappedBuffer.put("@@@".getBytes()); // 直接操作内存，无需系统调用
    ```
    *   **关键点1**：只有`FileChannel`有`map()`方法，因为文件是块设备，支持随机寻址。
    *   **关键点2**：`MappedByteBuffer`是**堆外内存**，并且与文件的某个区域通过操作系统的内存映射（`mmap`）系统调用直接关联。
    *   **关键点3**：向`MappedByteBuffer`中`put`数据，**不是系统调用**，数据直接进入内核的Page Cache。这比通过`channel.write(buffer)`（必然触发系统调用）效率更高。
    *   **验证**：通过`pmap`或`proc`文件系统查看Java进程，可以看到新增的内存映射区域。文件大小也会被扩展为映射的大小（4096字节）。

![](img/473015ca4fd228bfe05fc3f71a3b0e3c_96.png)

![](img/473015ca4fd228bfe05fc3f71a3b0e3c_97.png)

4.  **使用普通 ByteBuffer 与 Channel 配合**：
    ```java
    ByteBuffer heapBuffer = ByteBuffer.allocate(8192); // 堆内分配
    // ByteBuffer directBuffer = ByteBuffer.allocateDirect(8192); // 堆外分配
    fc.position(0); // 通道指针归零
    fc.read(heapBuffer); // 将文件内容读入buffer
    heapBuffer.flip(); // 翻转准备读
    while(heapBuffer.hasRemaining()) {
        System.out.print((char)heapBuffer.get()); // 从buffer中读取并打印
    }
    ```

---

## 内存模型总结与性能对比 📊

现在，让我们总结一下Java中几种IO操作所涉及的内存区域和性能关系。

1.  **JVM 堆内（On-Heap） ByteBuffer**：
    *   通过`ByteBuffer.allocate()`分配。
    *   字节数组位于JVM管理的堆内存中。
    *   数据若要写入文件，需要先拷贝到堆外或通过Channel进行系统调用，存在额外开销。

![](img/473015ca4fd228bfe05fc3f71a3b0e3c_99.png)

![](img/473015ca4fd228bfe05fc3f71a3b0e3c_101.png)

2.  **JVM 堆外（Off-Heap/Direct） ByteBuffer**：
    *   通过`ByteBuffer.allocateDirect()`分配。
    *   字节数组位于JVM进程的堆内存中，但不在JVM的GC堆内。
    *   减少了从JVM堆内到进程堆的一次数据拷贝，性能优于堆内Buffer。

![](img/473015ca4fd228bfe05fc3f71a3b0e3c_103.png)

![](img/473015ca4fd228bfe05fc3f71a3b0e3c_105.png)

3.  **内存映射（Mapped） ByteBuffer**：
    *   通过`FileChannel.map()`获得。
    *   内存区域由`mmap`系统调用创建，**直接映射到内核的Page Cache**。
    *   操作该缓冲区相当于直接操作Page Cache，**无需系统调用**，性能最高。
    *   **注意**：它依然受内核Page Cache管理，数据有丢失风险（除非调用`force()`强制刷盘）。

**性能关系**：`On-Heap Buffer` < `Off-Heap/Direct Buffer` < `MappedByteBuffer`（仅限文件操作）。

**关于数据可靠性**：操作系统设计Page Cache是为了**减少硬件IO、提升性能**，这必然在**性能**和**数据可靠性**（延迟写入导致丢失风险）之间做出权衡。即使每次写入后调用`flush()`，也只能保证数据进入内核，单点硬件故障仍会导致数据丢失。因此，在生产环境中，高可靠性通常通过**多副本机制**（如Kafka、ES的副本）在架构层面解决，而非单纯依赖单机IO配置。

---

![](img/473015ca4fd228bfe05fc3f71a3b0e3c_107.png)

本节课中我们一起学习了磁盘IO的核心原理。我们通过追踪系统调用直观看到了缓冲IO的优势，深入剖析了NIO中`ByteBuffer`的状态机模型，并实践了`FileChannel`的多种文件操作方式，包括普通读写、随机访问和高效的内存映射。最后，我们对比了不同`ByteBuffer`类型背后的内存模型和性能差异，并探讨了IO性能与数据可靠性的深层权衡。理解这些底层机制，将帮助你做出更合理的架构和技术选型决策。