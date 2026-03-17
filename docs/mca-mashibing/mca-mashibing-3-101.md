# 101：Redis中的Value类型 - Hash 🗂️

在本节课中，我们将要学习Redis五种基本数据类型中的Hash（哈希）类型。我们将了解它的结构、基本命令、应用场景，以及它如何帮助我们更高效地存储和访问数据。

![](img/92b7517cbd2c62d65ee59e9401540a9a_1.png)

---

## 什么是Hash类型？🤔

上一节我们介绍了List类型，本节中我们来看看Hash类型。Hash在Redis中指的是键值对（Key-Value）里的Value类型是哈希。这意味着，一个Key对应的Value本身又是一个键值对集合。

这类似于Java中的`HashMap`，即一个`HashMap`的Value里又可以嵌套一个`HashMap`。在Redis中，Hash类型就是用来存储这种字段-值（field-value）映射的。

## 为什么需要Hash？💡

假设我们需要存储一个用户的信息，包括姓名、年龄和地址。每个用户都有这三个维度。如果不使用Hash，我们可能会为每个维度单独设置一个Key。

以下是使用普通字符串键值对的存储方式：
```bash
SET sean::name "周志磊"
SET sean::age 18
SET sean::address "北京"
```
要获取用户“sean”的所有信息，你可能需要：
1.  使用`KEYS sean*`命令获取所有相关的Key。
2.  然后使用`MGET`命令一次性获取这些Key的值。

这种方法存在两个问题：
*   **网络通信成本高**：需要至少两次与服务端的通信（`KEYS`和`MGET`）。
*   **服务端压力大**：`KEYS`命令在Key数量庞大时性能开销很高。

Hash类型解决了这个问题。它允许我们用一个Key（如“sean”）来存储一个包含多个字段（如name, age, address）和对应值的映射。这样，一次操作就能获取或设置一个对象的所有字段。

## Hash的基本命令 ⚙️

Hash类型的命令通常以`H`开头。以下是一些常用命令：

**设置值**
*   `HSET key field value`：设置哈希表中指定字段的值。
*   `HMSET key field1 value1 [field2 value2 ...]`：同时设置多个字段-值对。

**获取值**
*   `HGET key field`：获取哈希表中指定字段的值。
*   `HMGET key field1 [field2 ...]`：获取哈希表中一个或多个指定字段的值。
*   `HGETALL key`：获取哈希表中所有的字段和值。
*   `HKEYS key`：获取哈希表中的所有字段名。
*   `HVALS key`：获取哈希表中的所有值。

**其他操作**
*   `HDEL key field1 [field2 ...]`：删除哈希表中的一个或多个字段。
*   `HEXISTS key field`：检查哈希表中指定字段是否存在。
*   `HINCRBY key field increment`：为哈希表中的整数字段值加上增量。
*   `HINCRBYFLOAT key field increment`：为哈希表中的数字字段值加上浮点数增量。

## 命令演示 🖥️

让我们通过命令来演示Hash的用法。

首先，为用户“sean”设置一个字段：
```bash
HSET sean name "周志磊"
```
接着，为用户“sean”同时设置多个字段：
```bash
HMSET sean age 18 address "北京"
```
现在，获取用户“sean”的姓名：
```bash
HGET sean name
```
同时获取姓名和年龄：
```bash
HMGET sean name age
```
获取用户“sean”哈希表的所有字段：
```bash
HKEYS sean
```
获取用户“sean”哈希表的所有值：
```bash
HVALS sean
```
获取用户“sean”哈希表的完整内容（字段和值）：
```bash
HGETALL sean
```

## Hash的数值计算 ➕➖

Hash类型也支持对字段值进行数值运算，这在处理计数器等场景时非常有用。

例如，将用户“sean”的年龄增加0.5岁：
```bash
HINCRBYFLOAT sean age 0.5
```
执行后，`HGET sean age` 将返回 `18.5`。

如果需要将年龄减1岁，可以通过增加一个负值来实现：
```bash
HINCRBYFLOAT sean age -1
```
现在，`HGET sean age` 将返回 `17.5`。

**注意**：当字段值已经是浮点数时，必须使用`HINCRBYFLOAT`命令进行增减操作。如果使用`HINCRBY`（仅用于整数），会报错提示“hash value is not an integer”。

## Hash的应用场景 🎯

![](img/92b7517cbd2c62d65ee59e9401540a9a_3.png)

![](img/92b7517cbd2c62d65ee59e9401540a9a_4.png)

了解了Hash的基本操作后，我们来看看它的典型应用场景：

1.  **存储对象信息**：这是Hash最直接的应用。例如存储用户信息、商品详情等。用一个Key对应一个对象，对象的所有属性作为字段存储。这样可以**极大地减少Key的数量**，并且通过`HGETALL`或`HMGET`**一次网络请求就能获取对象的大部分或全部属性**，提升了效率。
2.  **实现计数器组**：例如在社交网站中，一篇帖子可能有点赞数、收藏数、浏览数等多个需要频繁更新和查询的计数器。将这些计数器作为Hash的字段存储在一个Key下，管理起来非常方便，并且可以利用`HINCRBY`命令进行原子性的增减操作。

与文档型数据库（如MongoDB）相比，Redis Hash是一种简单的、字段值仅为字符串的“文档”结构。它适合存储扁平化的对象，但不支持嵌套的复杂文档。

## 总结 📝

![](img/92b7517cbd2c62d65ee59e9401540a9a_6.png)

本节课中我们一起学习了Redis的Hash类型：
*   **结构**：Hash是Value为字段-值映射的键值对类型。
*   **优势**：能有效整合一个对象的多个属性，减少Key的数量和网络请求次数，提升访问效率。
*   **命令**：掌握了以`H`开头的一系列设置、获取、删除和计算命令。
*   **应用**：特别适用于存储对象详情（如用户、商品）和需要聚合管理的计数器场景（如点赞、收藏）。

![](img/92b7517cbd2c62d65ee59e9401540a9a_8.png)

Hash类型是Redis中用于组织关联数据的强大工具，在设计和优化数据存储结构时，应充分考虑其特性。