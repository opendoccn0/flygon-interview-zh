# 094：Redis中Value类型--数值 🔢

在本节课中，我们将要学习Redis中String类型的数值操作。我们将了解如何通过`type`和`object encoding`命令查看键值对的类型与内部编码，并重点掌握对String类型值进行数值计算的相关命令。

![](img/014f8db10ef770f455b45e86139a805e_1.png)

![](img/014f8db10ef770f455b45e86139a805e_3.png)

---

![](img/014f8db10ef770f455b45e86139a805e_5.png)

## 键值对的类型与编码

上一节我们介绍了Redis的基本使用，现在我们来深入了解其高级特性。首先，让我们从查看键值对类型的命令开始。

![](img/014f8db10ef770f455b45e86139a805e_7.png)

在Redis中，每个键（key）对应的值（value）都有其特定的数据类型。使用`type`命令可以查看一个键所存储值的类型。

```bash
type key_name
```

例如，执行`type k1`会返回`k1`对应的值类型。Redis有五种基本值类型，每种类型都绑定了一系列特定的操作方法。如果你尝试用非String类型的方法去操作一个String类型的键，Redis会直接报错，这是一个基本的优化机制。

![](img/014f8db10ef770f455b45e86139a805e_9.png)

除了`type`，还有一个`object`命令可以用来查看键值对象的内部编码信息。

```bash
object encoding key_name
```

![](img/014f8db10ef770f455b45e86139a805e_11.png)

这个命令可以揭示值在Redis内部的存储格式，这对于理解性能优化至关重要。

---

## String类型的数值操作

我们已经知道`type`命令查看的是值的大类型。现在，让我们聚焦于String类型，看看它除了存储字符串，还能做什么。

![](img/014f8db10ef770f455b45e86139a805e_13.png)

当我们使用`set`命令存储一个数字时，例如：

![](img/014f8db10ef770f455b45e86139a805e_15.png)

```bash
set k1 99
```

此时，`type k1`返回的仍然是`string`。但是，如果我们使用`object encoding k1`查看，可能会返回`int`。这引出了一个重要概念：**String类型在Redis中除了支持字符串操作，还支持一系列数值计算操作**。

![](img/014f8db10ef770f455b45e86139a805e_17.png)

以下是String类型支持的数值操作命令：

![](img/014f8db10ef770f455b45e86139a805e_19.png)

*   **`INCR key`**： 将键存储的数字值增加1。
*   **`INCRBY key increment`**： 将键存储的数字值增加指定的整数增量。
*   **`INCRBYFLOAT key increment`**： 将键存储的数字值增加指定的浮点数增量。
*   **`DECR key`**： 将键存储的数字值减少1。
*   **`DECRBY key decrement`**： 将键存储的数字值减少指定的整数减量。

例如：
```bash
INCR k1        # k1 从 99 变为 100
INCRBY k1 22   # k1 从 100 变为 122
DECR k1        # k1 从 122 变为 121
DECRBY k1 22   # k1 从 121 变为 99
INCRBYFLOAT k1 0.5 # k1 从 99 变为 99.5
```

---

## 内部编码与二进制安全

了解了数值操作后，我们再来深入探讨`object encoding`命令的结果。它揭示了Redis为了优化存储和操作效率而采用的不同内部编码格式。

对于String类型的值，其内部编码可能是：
*   **`int`**： 当值可以用长整型表示时。
*   **`embstr`**： 当字符串长度较短时（<=44字节，不同版本有差异），采用的一种优化编码格式。
*   **`raw`**： 当字符串长度较长时，采用的标准动态字符串编码。

![](img/014f8db10ef770f455b45e86139a805e_21.png)

一个有趣的现象是，当我们对一个编码为`int`的键（如存储了数字`9`的`k2`）使用`STRLEN`命令时：

```bash
STRLEN k2
```

![](img/014f8db10ef770f455b45e86139a805e_23.png)

返回的长度是`1`。这是因为在`int`编码下，Redis将其视为一个数值单元，`STRLEN`命令返回的是这个数值转换为字符串后的字符长度（`“9”`的长度是1）。

然而，如果我们对这个键使用`APPEND`命令追加内容：

```bash
APPEND k2 “999”
```

此时，`object encoding k2`可能会从`int`变为`raw`，因为追加操作使其不再是一个纯整数。此时再执行`STRLEN k2`，返回的长度就是整个字符串“9999”的长度，即`4`。

这个例子引出了Redis的一个重要特性：**二进制安全**。Redis的String类型可以安全地存储任何二进制数据（如图片、序列化对象），而不仅仅是文本，因为它关心的是字节序列，而不是字符编码。

---

## 其他有用的String命令

除了基础的设置、获取和数值运算，String类型还提供了一些旨在提升效率和实现原子操作的命令。

### GETSET 命令

![](img/014f8db10ef770f455b45e86139a805e_25.png)

`GETSET`命令用于设置新值并返回旧值，它将`GET`和`SET`两个操作合并为一个原子操作，减少了一次网络I/O。

![](img/014f8db10ef770f455b45e86139a805e_27.png)

```bash
GETSET key new_value
```

示例：
```bash
SET k1 “hello”
GETSET k1 “mashibing” # 返回“hello”，并将k1的值设置为“mashibing”
```

### 批量操作命令

Redis支持批量设置和获取多个键值对，这能显著减少网络往返时间。

*   **`MSET key1 value1 key2 value2 ...`**： 原子性地设置多个键值对。
*   **`MGET key1 key2 ...`**： 原子性地获取多个键的值。
*   **`MSETNX key1 value1 key2 value2 ...`**： 仅当所有给定的键都不存在时，才原子性地设置它们。这是一个**原子性操作**，只要有一个键已存在，整个操作就会失败，所有键都不会被设置。

示例：
```bash
FLUSHDB
MSETNX k1 a k2 b # 成功，因为k1, k2都不存在
MGET k1 k2 # 返回 a, b

MSETNX k2 c k3 d # 失败！因为k2已存在，导致整个操作回滚
MGET k1 k2 k3 # 返回 a, b, (nil)。k3没有被设置。
```

---

## 总结

本节课中我们一起学习了Redis String类型的数值操作及相关高级特性。

![](img/014f8db10ef770f455b45e86139a805e_29.png)

我们首先学习了如何使用`type`和`object encoding`命令来查看键的类型和内部编码。接着，重点探讨了String类型对数值的支持，包括`INCR`、`DECR`等增减命令。然后，我们通过内部编码的变化理解了Redis的存储优化和二进制安全特性。最后，我们介绍了一些提升效率的命令，如合并操作的`GETSET`和保证原子性的批量命令`MSETNX`。

![](img/014f8db10ef770f455b45e86139a805e_31.png)

掌握这些知识，你将能更高效、更精准地使用Redis的String类型来处理各种数据场景。