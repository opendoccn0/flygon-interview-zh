# 090：深入理解MVCC机制与Read View

![](img/1aca5c8354b25d6a40aafbc0f9e96594_0.png)

## 概述

在本节课中，我们将要学习MySQL InnoDB存储引擎中MVCC（多版本并发控制）机制的核心组成部分，特别是隐藏字段、Undo Log和Read View。我们将通过一个具体的案例，一步步解析事务如何通过MVCC实现可重复读的隔离级别，并理解其背后的可见性判断算法。

---

## 隐藏字段

上一节我们介绍了MVCC的基本概念，本节中我们来看看InnoDB为实现MVCC在数据行中添加的隐藏字段。

当创建一张表后，例如创建包含 `id`、`name`、`age` 字段的表，除了这些用户定义的字段，每一行记录还会包含三个隐藏字段，这些字段对用户不可见。

以下是这三个隐藏字段及其含义：

*   **`db_trx_id`**：表示创建这条记录，或者最后一次修改该记录的事务ID。在事务操作中，事务ID的值是递增的。
*   **`db_roll_ptr`**：回滚指针，指向上一个历史版本的数据。如果当前记录就是初始版本，则该值为NULL。
*   **`db_row_id`**：隐藏的行ID。如果表没有主键，InnoDB会自动生成此ID作为聚簇索引的键；如果表有主键，则此字段可能不会使用。

![](img/1aca5c8354b25d6a40aafbc0f9e96594_2.png)

因此，插入一条记录（例如 `name='张三'， age=12`）后，其实际存储结构可能如下（假设是第一个事务，事务ID为1）：
```
| id | name | age | db_trx_id | db_roll_ptr | db_row_id |
|----|------|-----|-----------|-------------|-----------|
|  1 | 张三 |  12 |         1 |        NULL |         x |
```

![](img/1aca5c8354b25d6a40aafbc0f9e96594_4.png)

![](img/1aca5c8354b25d6a40aafbc0f9e96594_6.png)

---

![](img/1aca5c8354b25d6a40aafbc0f9e96594_8.png)

![](img/1aca5c8354b25d6a40aafbc0f9e96594_10.png)

## Undo Log

![](img/1aca5c8354b25d6a40aafbc0f9e96594_12.png)

![](img/1aca5c8354b25d6a40aafbc0f9e96594_14.png)

理解了隐藏字段后，我们来看看它们如何与Undo Log协作。Undo Log（回滚日志）记录了数据的历史版本。

![](img/1aca5c8354b25d6a40aafbc0f9e96594_16.png)

`db_roll_ptr` 指针指向的历史版本就存储在Undo Log中。我们通过一个数据变更场景来具体理解。

**场景模拟：**

![](img/1aca5c8354b25d6a40aafbc0f9e96594_18.png)

![](img/1aca5c8354b25d6a40aafbc0f9e96594_20.png)

1.  **事务1（trx_id=1）** 插入初始记录。此时数据就是最新结果，没有历史版本。Undo Log为空。
2.  **事务2（trx_id=2）** 更新 `name='李四'`。此时会发生：
    *   将当前行（`name='张三'`）的数据拷贝到Undo Log中，形成一个历史版本。
    *   更新当前行的 `name` 字段为“李四”。
    *   更新当前行的 `db_trx_id` 为 2。
    *   更新当前行的 `db_roll_ptr`，指向刚刚存入Undo Log的历史版本记录（例如地址 `0x123`）。
3.  **事务3（trx_id=3）** 更新 `age=21`。过程类似：
    *   将当前行（`name='李四', age=12`）的数据拷贝到Undo Log，形成另一个历史版本。
    *   更新当前行的 `age` 字段为 21。
    *   更新当前行的 `db_trx_id` 为 3。
    *   更新当前行的 `db_roll_ptr`，指向新的历史版本记录（例如地址 `0x345`）。而这个历史版本中的 `db_roll_ptr` 又指向更早的历史版本（`0x123`）。

![](img/1aca5c8354b25d6a40aafbc0f9e96594_22.png)

最终，通过 `db_roll_ptr`，数据行的各个版本在Undo Log中形成了一个**版本链**。链首是最新的历史记录，链尾是最旧的历史记录。

![](img/1aca5c8354b25d6a40aafbc0f9e96594_24.png)

![](img/1aca5c8354b25d6a40aafbc0f9e96594_26.png)

**Undo Log清理**：Undo Log不会无限增长。InnoDB有后台的 `purge` 线程负责清理不再需要的Undo Log记录。

![](img/1aca5c8354b25d6a40aafbc0f9e96594_28.png)

![](img/1aca5c8354b25d6a40aafbc0f9e96594_30.png)

---

![](img/1aca5c8354b25d6a40aafbc0f9e96594_32.png)

## Read View（读视图）

![](img/1aca5c8354b25d6a40aafbc0f9e96594_34.png)

掌握了版本链的构建方式后，最关键的问题是：一个事务在读取时，应该看到版本链中的哪个版本？这由Read View决定。

Read View是事务在执行**快照读**（普通的SELECT语句）操作时产生的读视图。它决定了当前事务能看到哪些数据版本。

Read View主要包含三个关键字段：

*   **`trx_ids`**：一个列表，表示Read View生成时刻，系统内所有**活跃**（未提交）的事务ID。
*   **`up_limit_id`**：活跃事务列表中，最小的事务ID值。
*   **`low_limit_id`**：系统尚未分配的下一个事务ID值（即当前最大事务ID+1）。

生成Read View后，InnoDB会使用**可见性算法**，根据当前事务的Read View和版本链中每条记录的 `db_trx_id`，来判断该版本对当前事务是否可见。

---

## 可见性算法实战分析

现在，我们结合一个具体案例，运用可见性算法进行分析。

**事务执行时序：**
*   **t1时刻**：事务1（trx_id=1）开始。
*   **t2时刻**：事务2（trx_id=2）开始，更新数据并提交。
*   **t3时刻**：事务1执行一次SELECT查询（快照读）。

![](img/1aca5c8354b25d6a40aafbc0f9e96594_36.png)

![](img/1aca5c8354b25d6a40aafbc0f9e96594_38.png)

**问题**：在t3时刻，事务1的这次SELECT查询，能否读到事务2修改后的数据？

![](img/1aca5c8354b25d6a40aafbc0f9e96594_40.png)

![](img/1aca5c8354b25d6a40aafbc0f9e96594_42.png)

**分析过程：**

1.  **生成Read View**：事务1在t3时刻执行快照读，生成一个Read View。
    *   系统当前活跃事务列表 `trx_ids`：事务1（id=1）未提交，事务2（id=2）已提交。所以 `trx_ids = [1]`。
    *   活跃事务最小ID `up_limit_id` = 1。
    *   下一个事务ID `low_limit_id` = 4（假设2之后是3，但3未分配，下一个是4）。
    *   当前要判断的数据版本，其 `db_trx_id` = 2（由事务2修改）。

2.  **应用可见性算法判断**：
    *   判断 `db_trx_id` (2) < `up_limit_id` (1)？ **否**。进入下一判断。
    *   判断 `db_trx_id` (2) >= `low_limit_id` (4)？ **否**。进入下一判断。
    *   判断 `db_trx_id` (2) 是否在 `trx_ids` ([1]) 中？ **不在**。
        *   结论：说明事务2在本次Read View生成之前就已经提交了。因此，**事务1可以看到事务2的修改结果**。

![](img/1aca5c8354b25d6a40aafbc0f9e96594_44.png)

![](img/1aca5c8354b25d6a40aafbc0f9e96594_46.png)

这个判断结果与我们实际的演示结果一致。如果事务2在Read View生成时仍未提交，则判断结果会不同，事务1将看不到其修改，从而实现了可重复读。

![](img/1aca5c8354b25d6a40aafbc0f9e96594_48.png)

---

## 总结

本节课中我们一起学习了MVCC机制的核心三要素：
1.  **隐藏字段**：`db_trx_id` 和 `db_roll_ptr` 是构建数据版本链的基础。
2.  **Undo Log**：存储数据的历史版本，通过 `db_roll_ptr` 形成版本链，是MVCC的“历史档案馆”。
3.  **Read View**：事务进行快照读时产生的视图，结合**可见性算法**，决定了该事务能看到版本链中的哪个数据版本，是MVCC的“访问规则控制器”。

![](img/1aca5c8354b25d6a40aafbc0f9e96594_50.png)

![](img/1aca5c8354b25d6a40aafbc0f9e96594_52.png)

通过这三者的协同工作，InnoDB得以在不加锁的情况下，实现高并发的读写，并保障了事务的隔离性（如可重复读）。