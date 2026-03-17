# 156：RBM（Roaring Bitmaps） 🧮

![](img/e38f241e6b4c12a77af12fefc7368f10_1.png)

![](img/e38f241e6b4c12a77af12fefc7368f10_3.png)

![](img/e38f241e6b4c12a77af12fefc7368f10_4.png)

在本节课中，我们将学习倒排索引的第二种底层压缩算法：**RBM（Roaring Bitmaps）**。我们将了解它的基本原理、如何解决FOR算法的局限性，以及其内部三种容器的运作机制。

![](img/e38f241e6b4c12a77af12fefc7368f10_6.png)

![](img/e38f241e6b4c12a77af12fefc7368f10_8.png)

![](img/e38f241e6b4c12a77af12fefc7368f10_10.png)

上一节我们介绍了FOR算法，它通过存储差值来压缩稠密数组。本节中我们来看看当面对稀疏或数值跨度极大的数组时，RBM算法是如何更高效地进行压缩的。

![](img/e38f241e6b4c12a77af12fefc7368f10_12.png)

## RBM算法概述

RBM，全称 **Roaring Bitmaps**，中文可译为“咆哮位图”。它存在的根本原因是为了解决FOR算法在处理某些特殊数组时的局限性。

![](img/e38f241e6b4c12a77af12fefc7368f10_14.png)

FOR算法的核心思路是压缩倒排表中ID的取值范围，从而减少每个元素存储所需的比特数。然而，当数组中的数值本身非常大，或者差值仍然很大时，FOR算法的压缩效果就会变得很差。

![](img/e38f241e6b4c12a77af12fefc7368f10_16.png)

例如，考虑一个数组：`[10, 1000000, 2000000, 3000000]`。即使使用差值计算（`[10, 999990, 1000000, 1000000]`），得到的差值列表数值依然很大，无法有效减少存储空间。

![](img/e38f241e6b4c12a77af12fefc7368f10_18.png)

![](img/e38f241e6b4c12a77af12fefc7368f10_20.png)

## RBM的核心思想：除法拆分

既然差值（减法）效果不佳，RBM采用了**除法拆分**的思路。它将每个原始的文档ID除以一个固定的数值 **65536**。

![](img/e38f241e6b4c12a77af12fefc7368f10_22.png)

![](img/e38f241e6b4c12a77af12fefc7368f10_23.png)

![](img/e38f241e6b4c12a77af12fefc7368f10_24.png)

![](img/e38f241e6b4c12a77af12fefc7368f10_26.png)

为什么是65536？因为一个`int`类型（32位）可以看作是两个`short`类型（16位）的组合。`2^32 = 2^16 * 2^16`。因此，将一个32位的数拆分成两个16位的数，每个部分的最大值都不会超过 `2^16 - 1 = 65535`。

![](img/e38f241e6b4c12a77af12fefc7368f10_28.png)

具体操作如下：
对于一个文档ID，例如 `196658`：
1.  **计算商（Key）**: `196658 / 65536 = 3`
2.  **计算余数（Value）**: `196658 % 65536 = 50`

![](img/e38f241e6b4c12a77af12fefc7368f10_29.png)

这样，原始的大数值 `196658` 就被拆分成了两个小数值：**Key=3** 和 **Value=50**。这两个值都可以用`short`类型（16位）来存储。

**公式表示**：
对于任意文档ID `x`，可以拆分为：
`key = x / 65536`
`value = x % 65536`

![](img/e38f241e6b4c12a77af12fefc7368f10_31.png)

![](img/e38f241e6b4c12a77af12fefc7368f10_32.png)

![](img/e38f241e6b4c12a77af12fefc7368f10_33.png)

对所有倒排表中的ID执行此操作后，我们会得到一系列`(key, value)`对。

## RBM的数据结构

RBM将具有相同`key`的`value`集合在一起，放入一个称为 **Container（容器）** 的结构中。`key`本身被存储在一个有序的`short`类型数组中。

![](img/e38f241e6b4c12a77af12fefc7368f10_35.png)

以下是RBM内部使用的三种容器类型，系统会根据数据特征动态选择最节省空间的一种。

### 1. Array Container

![](img/e38f241e6b4c12a77af12fefc7368f10_37.png)

当某个`key`对应的`value`数量较少时（通常少于4096个），使用Array Container。它内部就是一个有序的`short`类型数组，直接存储所有的`value`。

**特点**：存储稀疏数据时空间效率高。
**代码示意**：
```java
short[] values; // 例如存储 [50, 123, 456]
```

![](img/e38f241e6b4c12a77af12fefc7368f10_39.png)

![](img/e38f241e6b4c12a77af12fefc7368f10_40.png)

### 2. Bitmap Container

![](img/e38f241e6b4c12a77af12fefc7368f10_42.png)

当某个`key`对应的`value`数量较多时（通常大于4096个），使用Bitmap Container。它使用一个长度为65536的位图（bitmap）来表示所有可能的`value`（0-65535）。如果某个`value`存在，则将位图中对应的比特位设为1。

![](img/e38f241e6b4c12a77af12fefc7368f10_44.png)

![](img/e38f241e6b4c12a77af12fefc7368f10_45.png)

![](img/e38f241e6b4c12a77af12fefc7368f10_46.png)

**特点**：存储稠密数据时空间效率极高。
**原理**：
- 一个Bitmap Container固定占用 `65536 bits = 8192 bytes = 8 KB` 内存。
- 它可以表示最多65536个不重复的`value`。

![](img/e38f241e6b4c12a77af12fefc7368f10_48.png)

**示例**：
假设`value`集合为 `{2, 5, 7}`，在位图中的表示如下（以8位简化示意）：
```
位图索引： 7 6 5 4 3 2 1 0
比特值：   0 0 1 0 0 1 0 1
```
（1代表该数字存在）

![](img/e38f241e6b4c12a77af12fefc7368f10_50.png)

### 3. Run Container

![](img/e38f241e6b4c12a77af12fefc7368f10_52.png)

![](img/e38f241e6b4c12a77af12fefc7368f10_53.png)

这是一种特殊的容器，在Roaring Bitmaps的后期版本中引入，适用于存储**连续的数字序列**。

![](img/e38f241e6b4c12a77af12fefc7368f10_55.png)

![](img/e38f241e6b4c12a77af12fefc7368f10_57.png)

例如，对于连续的ID序列 `[1, 2, 3, ..., 1000000]`，Run Container只需存储起始值和长度（例如 `(start=1, length=1000000)`），用极小的空间表示大量连续数据。

![](img/e38f241e6b4c12a77af12fefc7368f10_59.png)

![](img/e38f241e6b4c12a77af12fefc7368f10_60.png)

**特点**：存储连续数据时空间效率最高。

![](img/e38f241e6b4c12a77af12fefc7368f10_62.png)

## 容器的动态选择策略

![](img/e38f241e6b4c12a77af12fefc7368f10_64.png)

![](img/e38f241e6b4c12a77af12fefc7368f10_66.png)

RBM的核心优势在于能智能地在Array Container和Bitmap Container之间做出选择，以达到最优压缩。

![](img/e38f241e6b4c12a77af12fefc7368f10_68.png)

![](img/e38f241e6b4c12a77af12fefc7368f10_70.png)

选择依据是**存储的`value`数量**：
- 当数量 **≤ 4096** 时，使用Array Container更节省空间。
- 当数量 **> 4096** 时，使用固定8KB的Bitmap Container更节省空间。

下图清晰地展示了这种关系：
（横轴：文档数量，纵轴：占用内存）
- Array Container的内存占用随数量线性增长：`内存 ≈ 数量 * 2 bytes`。
- Bitmap Container的内存占用是恒定的8KB。
- 两条线在文档数量约为4096时相交，此后Bitmap Container更优。

![](img/e38f241e6b4c12a77af12fefc7368f10_72.png)

![](img/e38f241e6b4c12a77af12fefc7368f10_73.png)

## 总结

![](img/e38f241e6b4c12a77af12fefc7368f10_75.png)

![](img/e38f241e6b4c12a77af12fefc7368f10_77.png)

本节课中我们一起学习了倒排索引的压缩算法RBM（Roaring Bitmaps）。

![](img/e38f241e6b4c12a77af12fefc7368f10_78.png)

![](img/e38f241e6b4c12a77af12fefc7368f10_80.png)

1.  **核心思想**：通过将大整数ID除以65536，拆分成`(key, value)`对，从而将存储压力从32位降至16位。
2.  **数据结构**：使用三种容器（Array, Bitmap, Run）来存储`value`，并根据数据特征（数量、连续性）动态选择最节省空间的容器类型。
3.  **与FOR对比**：
    - **FOR算法** 更适合**稠密数组**（数值相对连续、差值小）。
    - **RBM算法** 更适合**稀疏数组**（数值跨度大、分布散乱）。
4.  **共同目标**：两者都是为了压缩倒排表（Posting List），减少存储空间，提升检索效率。

![](img/e38f241e6b4c12a77af12fefc7368f10_82.png)

![](img/e38f241e6b4c12a77af12fefc7368f10_84.png)

![](img/e38f241e6b4c12a77af12fefc7368f10_86.png)

理解FOR和RBM这两种压缩算法及其适用场景，是深入理解搜索引擎（如Elasticsearch）底层原理的关键。