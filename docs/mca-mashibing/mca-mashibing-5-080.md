# 080：MySQL的redolog、undolog、binlog分别有什么作用？ 📚

![](img/a2a69da68c1722adf569ee9dc2fabb08_0.png)

![](img/a2a69da68c1722adf569ee9dc2fabb08_2.png)

![](img/a2a69da68c1722adf569ee9dc2fabb08_4.png)

![](img/a2a69da68c1722adf569ee9dc2fabb08_6.png)

在本节课中，我们将深入探讨MySQL中三种核心日志：**redolog**、**undolog**和**binlog**的作用与原理。我们将从数据存储的底层结构开始，逐步解析它们如何协同工作，以实现事务的持久性、原子性和数据恢复等功能。课程内容将尽可能简单直白，确保初学者能够理解。

![](img/a2a69da68c1722adf569ee9dc2fabb08_8.png)

![](img/a2a69da68c1722adf569ee9dc2fabb08_10.png)

---

![](img/a2a69da68c1722adf569ee9dc2fabb08_12.png)

## 隐藏字段与数据存储结构 🔍

![](img/a2a69da68c1722adf569ee9dc2fabb08_14.png)

上一节我们介绍了MySQL日志的基本概念，本节中我们来看看数据在InnoDB引擎中是如何实际存储的。

![](img/a2a69da68c1722adf569ee9dc2fabb08_16.png)

![](img/a2a69da68c1722adf569ee9dc2fabb08_18.png)

创建一张表时，除了我们定义的字段（如`id`、`name`、`age`），InnoDB还会为每行记录自动添加三个隐藏字段。这些字段是用户不可见的。

![](img/a2a69da68c1722adf569ee9dc2fabb08_20.png)

例如，创建一张包含`name`、`age`、`gender`字段的表。实际上，存储的记录结构如下：

![](img/a2a69da68c1722adf569ee9dc2fabb08_22.png)

![](img/a2a69da68c1722adf569ee9dc2fabb08_24.png)

```
| DB_TRX_ID | DB_ROLL_PTR | DB_ROW_ID | name | age | gender |
```

![](img/a2a69da68c1722adf569ee9dc2fabb08_26.png)

![](img/a2a69da68c1722adf569ee9dc2fabb08_28.png)

![](img/a2a69da68c1722adf569ee9dc2fabb08_30.png)

以下是这三个隐藏字段的含义：
*   **DB_TRX_ID**：记录创建或最后一次修改该记录的事务ID。
*   **DB_ROLL_PTR**：回滚指针，指向该记录上一个历史版本在`undolog`中的位置。
*   **DB_ROW_ID**：如果表没有定义主键，InnoDB会自动生成一个隐藏的主键ID。

![](img/a2a69da68c1722adf569ee9dc2fabb08_32.png)

![](img/a2a69da68c1722adf569ee9dc2fabb08_34.png)

当插入一条新记录（例如：`name=‘张三’， age=12， gender=‘man’`）时，假设是事务ID为1的事务操作的，那么这条记录的初始状态可能是：
*   `DB_TRX_ID = 1`
*   `DB_ROLL_PTR = NULL` （因为是第一条记录，没有历史版本）
*   `DB_ROW_ID = 1` （假设值）

![](img/a2a69da68c1722adf569ee9dc2fabb08_36.png)

![](img/a2a69da68c1722adf569ee9dc2fabb08_38.png)

事务ID是全局递增的。`DB_ROLL_PTR`在记录有历史版本时会指向具体的`undolog`地址。

![](img/a2a69da68c1722adf569ee9dc2fabb08_40.png)

![](img/a2a69da68c1722adf569ee9dc2fabb08_42.png)

---

![](img/a2a69da68c1722adf569ee9dc2fabb08_44.png)

![](img/a2a69da68c1722adf569ee9dc2fabb08_46.png)

![](img/a2a69da68c1722adf569ee9dc2fabb08_47.png)

## Undo Log：数据的时光机 ⏳

![](img/a2a69da68c1722adf569ee9dc2fabb08_49.png)

![](img/a2a69da68c1722adf569ee9dc2fabb08_51.png)

![](img/a2a69da68c1722adf569ee9dc2fabb08_53.png)

上一节我们看到了数据行中的回滚指针，本节中我们来看看它指向的**Undo Log**具体是什么。

![](img/a2a69da68c1722adf569ee9dc2fabb08_55.png)

![](img/a2a69da68c1722adf569ee9dc2fabb08_57.png)

![](img/a2a69da68c1722adf569ee9dc2fabb08_59.png)

`Undo Log`（回滚日志）的核心作用是记录数据被修改前的历史版本。它为实现事务的**回滚**和**多版本并发控制（MVCC）** 提供了基础。

![](img/a2a69da68c1722adf569ee9dc2fabb08_61.png)

![](img/a2a69da68c1722adf569ee9dc2fabb08_63.png)

![](img/a2a69da68c1722adf569ee9dc2fabb08_65.png)

让我们通过一个数据变更序列来具体化这个概念。假设初始有一条由**事务1**插入的记录，其`DB_TRX_ID=1`，`DB_ROLL_PTR=NULL`。

![](img/a2a69da68c1722adf569ee9dc2fabb08_67.png)

![](img/a2a69da68c1722adf569ee9dc2fabb08_69.png)

![](img/a2a69da68c1722adf569ee9dc2fabb08_71.png)

**事务2**到来，执行`UPDATE`操作，将`name`改为‘李四’。
1.  首先，InnoDB会将当前记录（`name=‘张三’`的版本）拷贝到`Undo Log`中。
2.  然后，更新当前行数据：`name`改为‘李四’，`DB_TRX_ID`改为2（事务2的ID）。
3.  最后，将当前行的`DB_ROLL_PTR`指向刚刚存入`Undo Log`中的历史版本（假设地址为`0x123`）。

![](img/a2a69da68c1722adf569ee9dc2fabb08_73.png)

此时，磁盘上的当前行是最新数据（李四），而`Undo Log`中保存了上一个版本的数据（张三）。

![](img/a2a69da68c1722adf569ee9dc2fabb08_75.png)

![](img/a2a69da68c1722adf569ee9dc2fabb08_77.png)

![](img/a2a69da68c1722adf569ee9dc2fabb08_79.png)

**事务3**到来，执行`UPDATE`操作，将`age`改为21。
1.  将当前记录（`name=‘李四’， age=12`的版本）拷贝到`Undo Log`中，并链接到上一个版本（地址`0x123`）。
2.  更新当前行数据：`age`改为21，`DB_TRX_ID`改为3。
3.  将当前行的`DB_ROLL_PTR`指向新存入`Undo Log`的版本（假设地址为`0x345`）。

![](img/a2a69da68c1722adf569ee9dc2fabb08_81.png)

![](img/a2a69da68c1722adf569ee9dc2fabb08_83.png)

![](img/a2a69da68c1722adf569ee9dc2fabb08_85.png)

最终，`Undo Log`中会形成一个按修改时间倒序的版本链（链表），链头是最新的旧记录，链尾是最旧的旧记录。当前行数据则指向链头。

![](img/a2a69da68c1722adf569ee9dc2fabb08_87.png)

![](img/a2a69da68c1722adf569ee9dc2fabb08_89.png)

![](img/a2a69da68c1722adf569ee9dc2fabb08_91.png)

**一个自然的疑问是：`Undo Log`会无限增长吗？**
不会。InnoDB有后台的`PURGE`线程，它会定期清理那些不再被任何事务需要的`Undo Log`记录，以回收空间。关于`PURGE`线程更详细的工作机制，同学们可以课后自行深入了解。

![](img/a2a69da68c1722adf569ee9dc2fabb08_93.png)

![](img/a2a69da68c1722adf569ee9dc2fabb08_95.png)

![](img/a2a69da68c1722adf569ee9dc2fabb08_97.png)

---

![](img/a2a69da68c1722adf569ee9dc2fabb08_99.png)

## Read View：可见性的裁决者 ⚖️

![](img/a2a69da68c1722adf569ee9dc2fabb08_101.png)

![](img/a2a69da68c1722adf569ee9dc2fabb08_103.png)

![](img/a2a69da68c1722adf569ee9dc2fabb08_105.png)

上一节我们了解了数据如何通过`Undo Log`保存多个版本，本节中我们来看看MySQL如何决定一个事务应该看到哪个版本的数据，这就要引入**Read View**的概念。

`Read View`（读视图）是InnoDB在事务执行**快照读**（普通的`SELECT`语句）时产生的一个一致性视图。它决定了这个事务能看到哪些数据版本。

![](img/a2a69da68c1722adf569ee9dc2fabb08_107.png)

`Read View`主要包含三个核心字段：

![](img/a2a69da68c1722adf569ee9dc2fabb08_109.png)

![](img/a2a69da68c1722adf569ee9dc2fabb08_111.png)

1.  **trx_list**：一个列表，存放**在`Read View`生成时刻**，系统内所有**活跃**（未提交）的事务ID。
2.  **up_limit_id**：`trx_list`中事务ID的**最小值**。
3.  **low_limit_id**：系统尚未分配的下一个事务ID值，也就是当前最大事务ID+1。

![](img/a2a69da68c1722adf569ee9dc2fabb08_113.png)

![](img/a2a69da68c1722adf569ee9dc2fabb08_115.png)

**关键在于**：生成`Read View`后，InnoDB会使用一套**可见性算法**，根据当前事务的`Read View`和版本链中每个版本的`DB_TRX_ID`，来判断该版本数据对当前事务是否可见。

![](img/a2a69da68c1722adf569ee9dc2fabb08_117.png)

![](img/a2a69da68c1722adf569ee9dc2fabb08_119.png)

![](img/a2a69da68c1722adf569ee9dc2fabb08_121.png)

---

![](img/a2a69da68c1722adf569ee9dc2fabb08_123.png)

![](img/a2a69da68c1722adf569ee9dc2fabb08_125.png)

## 实战：可见性算法推演 🧮

![](img/a2a69da68c1722adf569ee9dc2fabb08_127.png)

让我们结合之前的例子，实际推演一下可见性算法。场景回顾：
*   **T1时刻**：事务1（id=1）开始并插入记录（name=‘张三‘）。
*   **T2时刻**：事务2（id=2）开始，更新记录（name=‘李四‘），然后提交。
*   **T3时刻**：事务3（id=3）开始，执行一个`SELECT`查询。

![](img/a2a69da68c1722adf569ee9dc2fabb08_129.png)

**问题**：在T3时刻的`SELECT`，能读到`name=‘李四‘`这个结果吗？

![](img/a2a69da68c1722adf569ee9dc2fabb08_131.png)

**第一步：生成Read View**
在T3时刻执行`SELECT`（快照读），会生成一个`Read View`。
*   **trx_list**：当前活跃事务有事务1和事务3，所以是`[1, 3]`。事务2已提交，不在其中。
*   **up_limit_id**：活跃列表中最小ID是`1`。
*   **low_limit_id**：下一个未分配事务ID是`4`。

![](img/a2a69da68c1722adf569ee9dc2fabb08_133.png)

![](img/a2a69da68c1722adf569ee9dc2fabb08_135.png)

![](img/a2a69da68c1722adf569ee9dc2fabb08_137.png)

**第二步：获取当前行的`DB_TRX_ID`**
我们要判断的记录，其当前行的`DB_TRX_ID`是`2`（由事务2最后修改）。

![](img/a2a69da68c1722adf569ee9dc2fabb08_139.png)

![](img/a2a69da68c1722adf569ee9dc2fabb08_141.png)

**第三步：应用可见性算法**
算法逻辑如下（`trx_id`指版本链中某个版本的`DB_TRX_ID`）：

1.  如果 `trx_id < up_limit_id`，说明该版本在`Read View`创建前已提交，**可见**。
2.  如果 `trx_id >= low_limit_id`，说明该版本在`Read View`创建后才生成，**不可见**。
3.  如果 `up_limit_id <= trx_id < low_limit_id`，则检查`trx_id`是否在`trx_list`中：
    *   若在，说明创建`Read View`时该事务仍活跃，其修改**不可见**，需要沿版本链继续查找更早的版本。
    *   若不在，说明创建`Read View`时该事务已提交，其修改**可见**。

![](img/a2a69da68c1722adf569ee9dc2fabb08_143.png)

![](img/a2a69da68c1722adf569ee9dc2fabb08_145.png)

![](img/a2a69da68c1722adf569ee9dc2fabb08_147.png)

![](img/a2a69da68c1722adf569ee9dc2fabb08_149.png)

代入我们的值：
*   `trx_id = 2`， `up_limit_id = 1`， `low_limit_id = 4`。
*   `2 < 1`？ 否。进入下一步。
*   `2 >= 4`？ 否。进入下一步。
*   `1 <= 2 < 4` 成立。检查`2`是否在`[1, 3]`中？**不在**。
*   结论：该版本（`DB_TRX_ID=2`）对当前事务**可见**。

![](img/a2a69da68c1722adf569ee9dc2fabb08_151.png)

![](img/a2a69da68c1722adf569ee9dc2fabb08_153.png)

![](img/a2a69da68c1722adf569ee9dc2fabb08_155.png)

因此，事务3的`SELECT`查询能够读取到事务2修改后的结果（name=‘李四‘）。这与我们之前的实验现象一致。

![](img/a2a69da68c1722adf569ee9dc2fabb08_157.png)

![](img/a2a69da68c1722adf569ee9dc2fabb08_159.png)

![](img/a2a69da68c1722adf569ee9dc2fabb08_161.png)

---

![](img/a2a69da68c1722adf569ee9dc2fabb08_163.png)

![](img/a2a69da68c1722adf569ee9dc2fabb08_165.png)

## 总结 📝

![](img/a2a69da68c1722adf569ee9dc2fabb08_167.png)

![](img/a2a69da68c1722adf569ee9dc2fabb08_169.png)

本节课中我们一起学习了MySQL InnoDB引擎中三种重要日志之一`Undo Log`的工作原理，以及与之紧密相关的**MVCC**机制。

![](img/a2a69da68c1722adf569ee9dc2fabb08_171.png)

![](img/a2a69da68c1722adf569ee9dc2fabb08_173.png)

*   **隐藏字段**：数据行包含`DB_TRX_ID`、`DB_ROLL_PTR`等隐藏字段，记录了事务和版本信息。
*   **Undo Log**：存储数据的历史版本，形成版本链。它支持事务回滚，并为MVCC提供多版本数据源。
*   **Read View**：事务进行快照读时生成的一致性视图，包含`trx_list`、`up_limit_id`、`low_limit_id`等关键信息。
*   **可见性算法**：利用`Read View`和版本链中的`DB_TRX_ID`，判断数据版本对当前事务的可见性，从而实现了**可重复读**等隔离级别。

![](img/a2a69da68c1722adf569ee9dc2fabb08_175.png)

![](img/a2a69da68c1722adf569ee9dc2fabb08_177.png)

![](img/a2a69da68c1722adf569ee9dc2fabb08_179.png)

通过本课的学习，你应该对“为什么事务能读到特定版本的数据”有了更底层的认识。`Redo Log`和`Binlog`我们将在后续章节详细探讨。