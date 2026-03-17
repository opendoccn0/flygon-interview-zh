# 100：Redis中的Value类型——List 📚

在本节课中，我们将要学习Redis中一个非常重要的数据结构——List（列表）。我们将了解它的底层设计、核心操作命令，以及如何利用它来实现栈、队列等常见数据结构。通过本课的学习，你将能够熟练使用List类型来解决实际问题。

---

## 回顾与引入 🔄

上一节我们介绍了Redis的String类型及其操作。本节中我们来看看另一种Value类型——List。

![](img/32dcb154152df8dd650edfe5aebc3235_1.png)

Redis是一个运行在服务器上的进程，默认包含16个数据库。你可以在一个数据库中创建许多键值对。键（Key）始终是字符串类型，而值（Value）则可以是多种类型。List就是其中一种。

## List的基本概念 🧠

提到List，如果你是一名程序员，首先会想到链表。链表分为单向链表、双向链表，以及有环和无环链表。它是一个线性结构，可以从前往后或从后往前遍历。

![](img/32dcb154152df8dd650edfe5aebc3235_3.png)

在Redis中，当Value的类型为List时，其内部是以双向链表的形式存储元素的。每个Key（其Value是List类型）自身会维护两个指针属性：`head` 和 `tail`。`head`指向链表的第一个元素，`tail`指向链表的最后一个元素。这样设计的好处是，可以快速地访问列表的首尾元素。

![](img/32dcb154152df8dd650edfe5aebc3235_5.png)

![](img/32dcb154152df8dd650edfe5aebc3235_7.png)

**核心数据结构示意：**
```
Key (e.g., "mylist")
    |
    |-- head -> [Element A] <-> [Element B] <-> [Element C] <- tail
    |
Value Type: List
```

![](img/32dcb154152df8dd650edfe5aebc3235_9.png)

理解了这个基础设计后，我们再来探讨其具体操作。

![](img/32dcb154152df8dd650edfe5aebc3235_11.png)

## List的核心命令与操作 ⚙️

![](img/32dcb154152df8dd650edfe5aebc3235_13.png)

Redis为List类型提供了丰富的命令。命令通常以 `L`（List的首字母，或表示Left）、`R`（表示Right）、`B`（表示Blocking，阻塞）开头。这有助于我们识别命令的用途。

### 元素的添加（PUSH）

以下是向List中添加元素的基本命令：

![](img/32dcb154152df8dd650edfe5aebc3235_15.png)

*   **`LPUSH key value [value ...]`**：将一个或多个值**从列表左边**插入。
*   **`RPUSH key value [value ...]`**：将一个或多个值**从列表右边**插入。

![](img/32dcb154152df8dd650edfe5aebc3235_17.png)

**示例：**
```bash
# 从左边依次插入 a, b, c, d, e, f
LPUSH k1 a b c d e f
# 此时 k1 中的列表顺序为：f e d c b a (最后插入的f在左边)

![](img/32dcb154152df8dd650edfe5aebc3235_19.png)

![](img/32dcb154152df8dd650edfe5aebc3235_21.png)

# 从右边依次插入 a, b, c, d, e, f
RPUSH k2 a b c d e f
# 此时 k2 中的列表顺序为：a b c d e f (最后插入的f在右边)
```

![](img/32dcb154152df8dd650edfe5aebc3235_23.png)

### 元素的移除与弹出（POP）

与PUSH对应，我们可以从List中弹出元素：

![](img/32dcb154152df8dd650edfe5aebc3235_25.png)

*   **`LPOP key`**：移除并返回列表**左边**的第一个元素。
*   **`RPOP key`**：移除并返回列表**右边**的第一个元素。

![](img/32dcb154152df8dd650edfe5aebc3235_27.png)

**示例：**
```bash
LPOP k1 # 返回 ‘f’，列表变为：e d c b a
RPOP k2 # 返回 ‘f’，列表变为：a b c d e
```

![](img/32dcb154152df8dd650edfe5aebc3235_29.png)

![](img/32dcb154152df8dd650edfe5aebc3235_31.png)

### 实现栈与队列 🥞🚶

![](img/32dcb154152df8dd650edfe5aebc3235_33.png)

通过组合PUSH和POP命令的方向，List可以轻松模拟常见数据结构：

*   **栈（LIFO，后进先出）**：使用**同向**的PUSH和POP命令。
    *   例如：`LPUSH` + `LPOP` 或 `RPUSH` + `RPOP`。
*   **队列（FIFO，先进先出）**：使用**反向**的PUSH和POP命令。
    *   例如：`LPUSH` + `RPOP` 或 `RPUSH` + `LPOP`。

![](img/32dcb154152df8dd650edfe5aebc3235_35.png)

![](img/32dcb154152df8dd650edfe5aebc3235_37.png)

**核心概念：**
*   **栈**：`同向命令`（如 `LPUSH`/`LPOP`）。
*   **队列**：`反向命令`（如 `LPUSH`/`RPOP`）。

这意味着，在程序开发中，你可以直接使用Redis的List来代替JDK中的栈或队列实现，数据将持久化在Redis中，而不仅存在于应用进程的内存里。

### 列表的查看与截取

![](img/32dcb154152df8dd650edfe5aebc3235_39.png)

我们可以查看列表指定范围的元素：

![](img/32dcb154152df8dd650edfe5aebc3235_41.png)

*   **`LRANGE key start stop`**：返回列表中指定区间内的元素。
    *   Redis使用正负索引，`0`表示第一个元素，`-1`表示最后一个元素。

**示例：**
```bash
# 查看 k1 中所有元素
LRANGE k1 0 -1
# 查看 k2 中第2到第4个元素（索引1到3）
LRANGE k2 1 3
```

### 按索引操作与更新

List也支持类似数组的按索引操作：

*   **`LINDEX key index`**：通过索引获取列表中的元素。
*   **`LSET key index value`**：通过索引设置列表元素的值。

**示例：**
```bash
LINDEX k1 2 # 获取k1中索引为2（第三个）的元素
LSET k1 1 “newValue” # 将k1中索引为1的元素设置为“newValue”
```

### 其他常用命令

以下是List的其他一些实用命令：

*   **`LLEN key`**：获取列表长度。
*   **`LREM key count value`**：移除列表中与参数`value`相等的元素。
    *   `count > 0`：从表头开始向表尾搜索，移除数量为`count`。
    *   `count < 0`：从表尾开始向表头搜索，移除数量为`abs(count)`。
    *   `count = 0`：移除表中所有与`value`相等的值。
*   **`LINSERT key BEFORE|AFTER pivot value`**：在列表的元素`pivot`前或后插入元素`value`。
*   **`LTRIM key start stop`**：对一个列表进行修剪，只保留指定区间内的元素，区间外的都将被删除。

### 阻塞操作（Blocking Operations）

List提供了阻塞版本的弹出命令，常用于实现简单的消息队列：

![](img/32dcb154152df8dd650edfe5aebc3235_43.png)

*   **`BLPOP key [key ...] timeout`**：移出并获取列表的**第一个元素**。如果列表没有元素，命令将**阻塞**连接直到等待超时或发现可弹出元素为止。
*   **`BRPOP key [key ...] timeout`**：移出并获取列表的**最后一个元素**，行为同`BLPOP`。

**示例：**
在客户端A执行：
```bash
BLPOP myqueue 0 # 阻塞等待myqueue列表有元素
```
在客户端B执行：
```bash
LPUSH myqueue “task1”
```
此时，客户端A会立即获取到“task1”并解除阻塞。**这是一个“单播”队列**，一个消息只会被一个正在等待的消费者取走。

![](img/32dcb154152df8dd650edfe5aebc3235_45.png)

---

## 总结 📝

![](img/32dcb154152df8dd650edfe5aebc3235_47.png)

本节课中我们一起学习了Redis的List类型。我们首先了解了其底层双向链表的设计。然后，我们深入探讨了如何使用`LPUSH`/`RPUSH`、`LPOP`/`RPOP`等命令对列表进行增删，并利用这些命令的不同组合实现了**栈**和**队列**。我们还学习了按索引操作（`LINDEX`/`LSET`）、范围查询（`LRANGE`）、修剪（`LTRIM`）以及移除特定元素（`LREM`）等高级操作。最后，我们介绍了阻塞命令`BLPOP`/`BRPOP`，它们为构建简单的任务队列提供了基础。

![](img/32dcb154152df8dd650edfe5aebc3235_49.png)

记住，Redis的List不仅仅是一个链表，它是一个强大的多功能数据结构，可以有效地在你的应用中替代许多传统的内存数据结构，同时提供数据持久化的能力。