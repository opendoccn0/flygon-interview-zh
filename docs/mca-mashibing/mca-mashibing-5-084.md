# 084：磁盘、内存与I/O基础

![](img/a7b849be6d64340e7aaa2de1d8f925fe_0.png)

![](img/a7b849be6d64340e7aaa2de1d8f925fe_2.png)

![](img/a7b849be6d64340e7aaa2de1d8f925fe_4.png)

![](img/a7b849be6d64340e7aaa2de1d8f925fe_6.png)

![](img/a7b849be6d64340e7aaa2de1d8f925fe_8.png)

在本节课中，我们将学习计算机系统中关于磁盘、内存和I/O的基础常识。这些知识是理解计算机如何存储和处理数据的基石。

![](img/a7b849be6d64340e7aaa2de1d8f925fe_10.png)

![](img/a7b849be6d64340e7aaa2de1d8f925fe_12.png)

## 数据存储的基本位置

![](img/a7b849be6d64340e7aaa2de1d8f925fe_14.png)

![](img/a7b849be6d64340e7aaa2de1d8f925fe_16.png)

![](img/a7b849be6d64340e7aaa2de1d8f925fe_18.png)

首先，在计算机中，数据存储在磁盘里。

![](img/a7b849be6d64340e7aaa2de1d8f925fe_20.png)

![](img/a7b849be6d64340e7aaa2de1d8f925fe_22.png)

![](img/a7b849be6d64340e7aaa2de1d8f925fe_23.png)

## 磁盘的性能指标

![](img/a7b849be6d64340e7aaa2de1d8f925fe_25.png)

![](img/a7b849be6d64340e7aaa2de1d8f925fe_27.png)

![](img/a7b849be6d64340e7aaa2de1d8f925fe_29.png)

从磁盘的维度来看，它有两个核心性能指标。

![](img/a7b849be6d64340e7aaa2de1d8f925fe_31.png)

![](img/a7b849be6d64340e7aaa2de1d8f925fe_33.png)

以下是这两个指标：

![](img/a7b849be6d64340e7aaa2de1d8f925fe_35.png)

![](img/a7b849be6d64340e7aaa2de1d8f925fe_37.png)

![](img/a7b849be6d64340e7aaa2de1d8f925fe_39.png)

1.  **寻址速度**：寻址的速度是毫秒级的。
2.  **带宽**：带宽指单位时间内可以传输的字节数量，其速度通常是G或兆级别，例如几百兆或几GB/s。

![](img/a7b849be6d64340e7aaa2de1d8f925fe_41.png)

![](img/a7b849be6d64340e7aaa2de1d8f925fe_43.png)

这是磁盘的基础知识。

![](img/a7b849be6d64340e7aaa2de1d8f925fe_45.png)

![](img/a7b849be6d64340e7aaa2de1d8f925fe_47.png)

![](img/a7b849be6d64340e7aaa2de1d8f925fe_49.png)

## 内存的性能指标

![](img/a7b849be6d64340e7aaa2de1d8f925fe_51.png)

![](img/a7b849be6d64340e7aaa2de1d8f925fe_53.png)

上一节我们介绍了磁盘，本节中我们来看看内存。内存同样有寻址速度这一指标。

![](img/a7b849be6d64340e7aaa2de1d8f925fe_55.png)

![](img/a7b849be6d64340e7aaa2de1d8f925fe_57.png)

![](img/a7b849be6d64340e7aaa2de1d8f925fe_59.png)

内存的寻址速度是纳秒级的，具体约为十纳秒。

![](img/a7b849be6d64340e7aaa2de1d8f925fe_61.png)

![](img/a7b849be6d64340e7aaa2de1d8f925fe_63.png)

时间单位从大到小依次是：秒、毫秒、微秒、纳秒。

![](img/a7b849be6d64340e7aaa2de1d8f925fe_65.png)

![](img/a7b849be6d64340e7aaa2de1d8f925fe_67.png)

![](img/a7b849be6d64340e7aaa2de1d8f925fe_69.png)

由此我们可以得出一个基本常识：从磁盘中获取数据是毫秒级，速度很慢；而如果数据在内存里，找到它并交给CPU计算会非常快。

![](img/a7b849be6d64340e7aaa2de1d8f925fe_71.png)

![](img/a7b849be6d64340e7aaa2de1d8f925fe_73.png)

![](img/a7b849be6d64340e7aaa2de1d8f925fe_75.png)

在寻址速度上，磁盘比内存慢了约**10万倍**。

![](img/a7b849be6d64340e7aaa2de1d8f925fe_77.png)

![](img/a7b849be6d64340e7aaa2de1d8f925fe_79.png)

内存的带宽同样很高，因为内存直接通过前端总线与CPU连接进行数据交换。因此，内存的各项性能指标都优于磁盘。

![](img/a7b849be6d64340e7aaa2de1d8f925fe_81.png)

![](img/a7b849be6d64340e7aaa2de1d8f925fe_83.png)

![](img/a7b849be6d64340e7aaa2de1d8f925fe_85.png)

## I/O Buffer与磁盘扇区

![](img/a7b849be6d64340e7aaa2de1d8f925fe_87.png)

![](img/a7b849be6d64340e7aaa2de1d8f925fe_89.png)

还有一个常识是关于I/O Buffer的。首先，这是一个成本问题。

![](img/a7b849be6d64340e7aaa2de1d8f925fe_91.png)

![](img/a7b849be6d64340e7aaa2de1d8f925fe_93.png)

![](img/a7b849be6d64340e7aaa2de1d8f925fe_95.png)

磁盘由磁道和扇区组成。一个扇区的大小通常是**512字节**。

![](img/a7b849be6d64340e7aaa2de1d8f925fe_97.png)

![](img/a7b849be6d64340e7aaa2de1d8f925fe_99.png)

这里存在一个成本问题：如果我们访问硬盘时，每次都以最小的512字节扇区为单位，那么一块1T或2T的硬盘将包含海量的小扇区。为了定位每一个512字节的数据，操作系统需要维护一个庞大的索引，这会显著增加索引的成本。

![](img/a7b849be6d64340e7aaa2de1d8f925fe_101.png)

![](img/a7b849be6d64340e7aaa2de1d8f925fe_103.png)

因此，在格式化磁盘时，我们会进行“4K对齐”。这意味着硬件和操作系统并非以512字节为最小读写单位。

![](img/a7b849be6d64340e7aaa2de1d8f925fe_105.png)

![](img/a7b849be6d64340e7aaa2de1d8f925fe_107.png)

![](img/a7b849be6d64340e7aaa2de1d8f925fe_109.png)

即使你只请求读取1个字节或512字节，硬盘也会一次性返回**4K**的数据。将最小操作单位从512字节提升到4K，扇区的“点”变少了，索引的体量也随之减小，从而优化了成本。

![](img/a7b849be6d64340e7aaa2de1d8f925fe_111.png)

![](img/a7b849be6d64340e7aaa2de1d8f925fe_113.png)

所以，操作系统从磁盘读取数据时，无论请求多少，最少都会读取**4K**。

![](img/a7b849be6d64340e7aaa2de1d8f925fe_115.png)

![](img/a7b849be6d64340e7aaa2de1d8f925fe_117.png)

![](img/a7b849be6d64340e7aaa2de1d8f925fe_119.png)

## 总结

![](img/a7b849be6d64340e7aaa2de1d8f925fe_121.png)

![](img/a7b849be6d64340e7aaa2de1d8f925fe_123.png)

本节课中我们一起学习了计算机存储的基础常识。我们了解到数据存储在磁盘，其寻址慢、带宽较大；而内存寻址极快，性能全面优于磁盘。我们还探讨了磁盘扇区与I/O Buffer的关系，理解了操作系统以4K为最小单位进行磁盘读写是为了优化索引成本。掌握这些常识是进一步学习计算机系统原理的重要基础。