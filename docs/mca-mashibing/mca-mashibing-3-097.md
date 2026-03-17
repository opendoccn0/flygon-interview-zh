# 097：Redis中的Value类型——Bitmap 🗺️

![](img/0e583e17de661c2dc1981c24e7f8743b_1.png)

![](img/0e583e17de661c2dc1981c24e7f8743b_3.png)

在本节课中，我们将要学习Redis中一种特殊的Value类型——Bitmap（位图）。我们将从底层存储原理讲起，理解Redis如何以二进制位为单位进行操作，并学习相关的命令及其应用场景。

---

![](img/0e583e17de661c2dc1981c24e7f8743b_5.png)

## 二进制安全与字节流存储

![](img/0e583e17de661c2dc1981c24e7f8743b_7.png)

![](img/0e583e17de661c2dc1981c24e7f8743b_9.png)

上一节我们介绍了Redis字符串的二进制安全特性。本节中我们来看看这如何为Bitmap的学习打下基础。

![](img/0e583e17de661c2dc1981c24e7f8743b_11.png)

Redis底层存储的是字节流，而非字符流。这意味着数据在Redis中被视为一系列字节，每个字节由8个二进制位组成。理解这种存储形式是学习Bitmap的关键。

![](img/0e583e17de661c2dc1981c24e7f8743b_13.png)

## Bitmap基础：SETBIT命令

![](img/0e583e17de661c2dc1981c24e7f8743b_15.png)

![](img/0e583e17de661c2dc1981c24e7f8743b_17.png)

Bitmap本质上是一个基于二进制位的操作，它归属于Redis的String类型。核心命令是`SETBIT`。

![](img/0e583e17de661c2dc1981c24e7f8743b_19.png)

`SETBIT`命令的语法是：`SETBIT key offset value`。这里的`offset`指的是**二进制位的偏移量**，而不是字节的偏移量。`value`只能是`0`或`1`。

![](img/0e583e17de661c2dc1981c24e7f8743b_21.png)

为了理解这个概念，我们可以想象一个很长的二进制位序列。每个字节有8个位，但Redis的位操作命令将这些位视为一个连续的序列，索引从0开始递增。

![](img/0e583e17de661c2dc1981c24e7f8743b_23.png)

![](img/0e583e17de661c2dc1981c24e7f8743b_25.png)

例如，执行命令：
```bash
SETBIT k1 1 1
```
这个操作会将键`k1`对应的二进制位序列中，偏移量为1（即从左向右数第2个位）的位置设置为1。此时，`k1`在内存中占用1个字节，其二进制表示为`01000000`。

![](img/0e583e17de661c2dc1981c24e7f8743b_27.png)

## 理解位操作与ASCII码

让我们通过一个例子来加深理解。依次执行以下命令：
```bash
SETBIT k1 1 1
SETBIT k1 7 1
SETBIT k1 9 1
```

![](img/0e583e17de661c2dc1981c24e7f8743b_29.png)

以下是每一步操作的解释：
1.  `SETBIT k1 1 1`：将第2个二进制位设为1。此时字节为 `01000000`。
2.  `SETBIT k1 7 1`：将第8个二进制位设为1。此时字节变为 `01000001`。在ASCII码中，`01000001` 对应大写字母 **A**。所以此时执行 `GET k1` 会得到 `A`。
3.  `SETBIT k1 9 1`：偏移量9已经超出了第一个字节的范围（0-7），因此Redis会分配第二个字节。此时，第一个字节仍是 `01000001` (A)，第二个字节的第2个位（整体偏移量9）被设为1，即 `01000000`。所以 `k1` 现在存储了两个字节：`A` 和 `@`（`01000000` 对应 `@`）。

![](img/0e583e17de661c2dc1981c24e7f8743b_31.png)

这个例子清晰地展示了`SETBIT`如何基于二进制位偏移量进行操作，以及Redis如何将二进制数据解释为字符串。

## 其他Bitmap操作命令

![](img/0e583e17de661c2dc1981c24e7f8743b_33.png)

除了`SETBIT`，Redis还提供了其他几个用于位图操作的命令。

![](img/0e583e17de661c2dc1981c24e7f8743b_35.png)

### BITPOS 命令

![](img/0e583e17de661c2dc1981c24e7f8743b_37.png)

`BITPOS`命令用于查找指定二进制值（0或1）在给定范围内**首次出现的位置**。

命令语法：`BITPOS key bit [start] [end]`
*   `start` 和 `end` 参数指的是**字节的索引范围**。
*   返回的值是**在整个二进制位序列中的偏移量**。

![](img/0e583e17de661c2dc1981c24e7f8743b_39.png)

例如，对于上面存储了 `A@` 的 `k1`：
*   `BITPOS k1 1 0 0`：在第一个字节（`A`）中查找第一个`1`，返回位偏移量 `1`。
*   `BITPOS k1 1 1 1`：在第二个字节（`@`）中查找第一个`1`，返回位偏移量 `9`。
*   `BITPOS k1 1 0 1`：在前两个字节中查找第一个`1`，返回位偏移量 `1`。

![](img/0e583e17de661c2dc1981c24e7f8743b_41.png)

![](img/0e583e17de661c2dc1981c24e7f8743b_43.png)

### BITCOUNT 命令

![](img/0e583e17de661c2dc1981c24e7f8743b_45.png)

![](img/0e583e17de661c2dc1981c24e7f8743b_47.png)

![](img/0e583e17de661c2dc1981c24e7f8743b_49.png)

`BITCOUNT`命令用于统计指定字节范围内，值为`1`的二进制位的数量。

![](img/0e583e17de661c2dc1981c24e7f8743b_51.png)

![](img/0e583e17de661c2dc1981c24e7f8743b_53.png)

命令语法：`BITCOUNT key [start end]`

![](img/0e583e17de661c2dc1981c24e7f8743b_55.png)

![](img/0e583e17de661c2dc1981c24e7f8743b_57.png)

![](img/0e583e17de661c2dc1981c24e7f8743b_59.png)

对于 `k1` (`A@`)：
*   `BITCOUNT k1 0 1`：统计前两个字节中`1`的数量。`A`(01000001)有2个1，`@`(01000000)有1个1，总共返回 `3`。
*   `BITCOUNT k1 0 0`：只统计第一个字节，返回 `2`。
*   `BITCOUNT k1 1 1`：只统计第二个字节，返回 `1`。

![](img/0e583e17de661c2dc1981c24e7f8743b_61.png)

![](img/0e583e17de661c2dc1981c24e7f8743b_63.png)

### BITOP 命令

![](img/0e583e17de661c2dc1981c24e7f8743b_65.png)

![](img/0e583e17de661c2dc1981c24e7f8743b_67.png)

![](img/0e583e17de661c2dc1981c24e7f8743b_69.png)

`BITOP`命令用于对多个Bitmap进行位运算，并将结果存储到一个新的key中。

![](img/0e583e17de661c2dc1981c24e7f8743b_71.png)

![](img/0e583e17de661c2dc1981c24e7f8743b_73.png)

命令语法：`BITOP operation destkey key [key ...]`
支持的运算（`operation`）有：`AND`（与）， `OR`（或）， `XOR`（异或）， `NOT`（非）。

![](img/0e583e17de661c2dc1981c24e7f8743b_75.png)

![](img/0e583e17de661c2dc1981c24e7f8743b_77.png)

让我们通过一个例子来理解。首先设置两个key：
```bash
# k1 对应二进制 01000001， 即大写字母 A
SETBIT k1 1 1
SETBIT k1 7 1

# k2 对应二进制 01000010， 即大写字母 B
SETBIT k2 1 1
SETBIT k2 6 1
```

现在进行位操作：
*   **按位与（AND）**：有0则0，全1才1。
    ```bash
    BITOP AND and_key k1 k2
    ```
    运算结果：`01000001` AND `01000010` = `01000000` (对应 `@`)。所以 `GET and_key` 得到 `@`。

*   **按位或（OR）**：有1则1，全0才0。
    ```bash
    BITOP OR or_key k1 k2
    ```
    运算结果：`01000001` OR `01000010` = `01000011` (对应 `C`)。所以 `GET or_key` 得到 `C`。

![](img/0e583e17de661c2dc1981c24e7f8743b_79.png)

![](img/0e583e17de661c2dc1981c24e7f8743b_81.png)

## Bitmap的应用场景

![](img/0e583e17de661c2dc1981c24e7f8743b_83.png)

Bitmap是Redis中非常强大且节省空间的数据结构，一个经典的用途是**用户签到统计**。

![](img/0e583e17de661c2dc1981c24e7f8743b_85.png)

例如，可以用一个Bitmap来表示一年中用户的签到情况：
*   将Bitmap的每一个位对应一年中的一天（偏移量0对应第1天）。
*   用户签到时，使用 `SETBIT user:sign:2023:userId offset 1` 将对应位置设为1。
*   使用 `BITCOUNT` 可以快速统计该用户今年的签到总天数。
*   使用 `BITPOS` 可以查找用户第一次签到或某次未签到的日期。
这种方法极其节省内存，并且计算效率非常高。

![](img/0e583e17de661c2dc1981c24e7f8743b_87.png)

![](img/0e583e17de661c2dc1981c24e7f8743b_89.png)

![](img/0e583e17de661c2dc1981c24e7f8743b_91.png)

---

![](img/0e583e17de661c2dc1981c24e7f8743b_93.png)

本节课中我们一起学习了Redis的Bitmap类型。我们从其底层基于二进制位存储的原理出发，详细讲解了`SETBIT`、`BITPOS`、`BITCOUNT`和`BITOP`等核心命令的用法，并通过ASCII码的例子将二进制操作与实际存储值联系起来。最后，我们了解了Bitmap在诸如用户签到等场景下的高效应用。掌握Bitmap，能够帮助你在处理大量布尔值或状态标记时，设计出更节省空间、更高性能的解决方案。