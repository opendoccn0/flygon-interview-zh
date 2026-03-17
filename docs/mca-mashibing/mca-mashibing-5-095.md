# 095：Redis中Value类型——数值 🔢

![](img/7870ba52ba6893b584ac4972d56b1bff_1.png)

在本节课中，我们将要学习Redis中String类型的另一个重要特性：数值操作。我们将了解如何将String类型的值当作数字来处理，并进行加减运算。

![](img/7870ba52ba6893b584ac4972d56b1bff_3.png)

![](img/7870ba52ba6893b584ac4972d56b1bff_5.png)

---

## 类型与编码

![](img/7870ba52ba6893b584ac4972d56b1bff_7.png)

上一节我们介绍了Redis的基本命令，本节中我们来看看Redis中更高级的概念：类型与编码。

当你使用`type`命令查看一个键（Key）时，它会返回该键对应的值（Value）的数据类型。例如，如果你用`set`命令设置了一个键，那么它的类型就是`string`。

![](img/7870ba52ba6893b584ac4972d56b1bff_9.png)

```bash
127.0.0.1:6379> set k1 hello
OK
127.0.0.1:6379> type k1
string
```

![](img/7870ba52ba6893b584ac4972d56b1bff_11.png)

Redis有五种主要的Value类型，每种类型都绑定了一组特定的命令。如果你尝试用不属于该类型的命令去操作一个键，Redis会直接报错。

除了`type`，还有一个`object encoding`命令可以查看值在Redis内部的编码方式。

```bash
127.0.0.1:6379> object encoding k1
"embstr"
```

![](img/7870ba52ba6893b584ac4972d56b1bff_13.png)

---

![](img/7870ba52ba6893b584ac4972d56b1bff_15.png)

## String类型的数值操作

![](img/7870ba52ba6893b584ac4972d56b1bff_17.png)

虽然`type`命令显示`k1`的类型是`string`，但当我们存入一个纯数字时，其内部编码可能会发生变化。

![](img/7870ba52ba6893b584ac4972d56b1bff_19.png)

```bash
127.0.0.1:6379> set k2 99
OK
127.0.0.1:6379> type k2
string
127.0.0.1:6379> object encoding k2
"int"
```

可以看到，`k2`的类型依然是`string`，但其内部编码是`int`。这意味着Redis识别出这个值可以当作整数来处理，从而开启了一系列数值操作。

以下是String类型支持的数值操作命令：

*   **`INCR key`**：将键对应的整数值加1。
    ```bash
    127.0.0.1:6379> incr k2
    (integer) 100
    ```
*   **`INCRBY key increment`**：将键对应的整数值增加指定的整数。
    ```bash
    127.0.0.1:6379> incrby k2 22
    (integer) 122
    ```
*   **`DECR key`**：将键对应的整数值减1。
*   **`DECRBY key decrement`**：将键对应的整数值减少指定的整数。
*   **`INCRBYFLOAT key increment`**：将键对应的值（浮点数）增加指定的浮点数。
    ```bash
    127.0.0.1:6379> incrbyfloat k2 0.5
    "122.5"
    ```

![](img/7870ba52ba6893b584ac4972d56b1bff_21.png)

这些命令使得String类型不仅可以存储文本，还能方便地进行计数和数值运算。

![](img/7870ba52ba6893b584ac4972d56b1bff_23.png)

---

## 二进制安全与长度计算

这里有一个需要注意的细节。`STRLEN`命令用于获取字符串的长度。

对于普通字符串，它返回字符的个数：
```bash
127.0.0.1:6379> set k1 hello
OK
127.0.0.1:6379> strlen k1
(integer) 5
```

但对于一个内部编码为`int`的数值，`STRLEN`返回的是其字符串表示形式的长度：
```bash
127.0.0.1:6379> set k2 99
OK
127.0.0.1:6379> object encoding k2
"int"
127.0.0.1:6379> strlen k2
(integer) 2 # 因为“99”是两个字符
```

如果你对这个数值进行追加操作，其内部编码可能会从`int`变为`raw`（原始字符串编码）：
```bash
127.0.0.1:6379> append k2 9
(integer) 3
127.0.0.1:6379> get k2
"999"
127.0.0.1:6379> object encoding k2
"raw"
```

此时再进行`INCR`操作，编码可能又会变回`int`。这体现了Redis为了优化性能和内存所做的内部处理。

![](img/7870ba52ba6893b584ac4972d56b1bff_25.png)

---

![](img/7870ba52ba6893b584ac4972d56b1bff_27.png)

## 其他实用命令

除了基本的读写和数值运算，Redis的String类型还提供了一些设计精巧的命令，以提升效率或满足特定场景。

*   **`GETSET key value`**：设置新值并返回旧值。这是一个原子操作，将`GET`和`SET`合并为一次网络通信，减少了IO开销。
    ```bash
    127.0.0.1:6379> set k1 hello
    OK
    127.0.0.1:6379> getset k1 mashibing
    "hello"
    127.0.0.1:6379> get k1
    "mashibing"
    ```

*   **`MSETNX key value [key value ...]`**：同时设置多个键值对，仅当所有给定的键都不存在时才执行。这是一个原子性的“要么全成功，要么全失败”的操作。
    ```bash
    127.0.0.1:6379> flushdb
    OK
    127.0.0.1:6379> msetnx k1 A k2 B
    (integer) 1
    127.0.0.1:6379> mget k1 k2
    1) "A"
    2) "B"
    # 尝试设置k2(已存在)和k3，由于k2已存在，整个操作失败
    127.0.0.1:6379> msetnx k2 C k3 D
    (integer) 0
    127.0.0.1:6379> mget k1 k2 k3
    1) "A"
    2) "B"
    3) (nil) # k3没有被设置
    ```

---

## 总结

本节课中我们一起学习了Redis String类型关于数值处理的核心知识：

1.  **类型与编码**：使用`type`查看数据类型，使用`object encoding`查看内部编码。纯数字的String可能被编码为`int`以优化性能。
2.  **数值运算**：String类型支持`INCR`、`DECR`、`INCRBY`、`INCRBYFLOAT`等命令，可以直接对值进行加减运算，常用于计数器等场景。
3.  **细节特性**：`STRLEN`命令对数值返回的是其字符串形式的长度。对值的操作可能会改变其内部编码。
4.  **高效命令**：`GETSET`命令原子性地替换并返回旧值，减少了网络通信次数。`MSETNX`命令保证了多键设置的原子性。

![](img/7870ba52ba6893b584ac4972d56b1bff_29.png)

![](img/7870ba52ba6893b584ac4972d56b1bff_31.png)

理解这些内容，能帮助你在实际应用中更高效、更准确地使用Redis的String类型。