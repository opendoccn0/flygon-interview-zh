# 091：MVCC如何实现多版本并发控制？如何解决读写冲突？ 🧠

在本节课中，我们将深入探讨MySQL中MVCC（多版本并发控制）的实现机制，以及它如何解决读写冲突。我们会通过具体的案例和算法，帮助你理解不同隔离级别下数据可见性的差异，并解释幻读问题的本质及解决方案。

---

## 概述 📋

MVCC是MySQL实现高并发读写的核心技术之一。它通过为数据行维护多个版本来避免读写操作之间的锁竞争。理解MVCC的关键在于掌握`Read View`的生成规则和可见性判断算法。

---

## Read View的生成与使用 🔍

上一节我们介绍了MVCC的基本概念，本节中我们来看看`Read View`的具体生成时机和使用规则。

`Read View`是事务进行快照读时生成的一个一致性视图，用于判断数据版本的可见性。它包含几个关键信息：
*   `m_ids`: 当前系统中活跃（未提交）的事务ID列表。
*   `min_trx_id`: 活跃事务列表中最小的事务ID。
*   `max_trx_id`: 系统尚未分配的下一个事务ID。
*   `creator_trx_id`: 创建这个`Read View`的事务ID。

**核心规则**：
*   在**RC（读已提交）**隔离级别下，**每次**执行快照读操作时，都会生成一个新的`Read View`。因此，每次都能查询到其他已提交事务的最新结果。
*   在**RR（可重复读）**隔离级别下，只有在事务**第一次**执行快照读操作时，才会生成`Read View`。之后在该事务内的所有快照读操作，都会**沿用**这个第一次生成的`Read View`。这就保证了在同一个事务内，多次读取同一数据的结果是一致的。

---

## 可见性判断算法详解 ⚙️

了解了`Read View`的生成规则后，我们来看看如何利用它来判断一个数据版本对当前事务是否可见。

判断数据行（记录）的`DB_TRX_ID`（创建或最后一次修改它的事务ID）是否对当前`Read View`可见，遵循以下算法：

![](img/356142b0a4191045de70d4e89deeb6ee_1.png)

1.  如果 `DB_TRX_ID` **小于** `Read View`中的`min_trx_id`，说明该版本在`Read View`创建前就已提交，**可见**。
2.  如果 `DB_TRX_ID` **大于等于** `Read View`中的`max_trx_id`，说明该版本在`Read View`创建后才生成，**不可见**。需要根据`undo log`链找到更早的版本继续判断。
3.  如果 `DB_TRX_ID` 在 `min_trx_id` 和 `max_trx_id` 之间，则检查它是否存在于`Read View`的活跃事务列表`m_ids`中：
    *   如果**存在**，说明生成该版本的事务在`Read View`创建时还未提交，**不可见**。
    *   如果**不存在**，说明生成该版本的事务在`Read View`创建时已经提交，**可见**。

**代码描述**：
```pseudocode
function is_visible(DB_TRX_ID, ReadView):
    if DB_TRX_ID < ReadView.min_trx_id:
        return VISIBLE
    else if DB_TRX_ID >= ReadView.max_trx_id:
        return NOT_VISIBLE // 需查找更早版本
    else:
        if DB_TRX_ID in ReadView.m_ids:
            return NOT_VISIBLE
        else:
            return VISIBLE
```

![](img/356142b0a4191045de70d4e89deeb6ee_3.png)

---

## 幻读问题及其解决方案 🧩

![](img/356142b0a4191045de70d4e89deeb6ee_5.png)

MVCC机制完美解决了不可重复读问题，但它**无法完全解决幻读问题**。让我们来看看什么是幻读以及如何解决它。

![](img/356142b0a4191045de70d4e89deeb6ee_7.png)

### 什么是幻读？

![](img/356142b0a4191045de70d4e89deeb6ee_9.png)

幻读是指在一个事务内，两次相同的查询条件，后一次查询看到了前一次查询没有看到的“新”行（这些行通常是由其他事务插入的）。

**幻读产生的本质原因**：如果事务中进行的**都是快照读**，那么由于`Read View`的一致性，不会产生幻读。但是，当**快照读**和**当前读**一起使用时，就可能产生幻读。

*   **快照读**：普通的`SELECT`语句（不加锁），基于MVCC读取可见版本。
*   **当前读**：读取数据的最新版本，包括`SELECT ... FOR UPDATE`、`SELECT ... LOCK IN SHARE MODE`、`UPDATE`、`DELETE`、`INSERT`等操作。

### 幻读案例演示

以下是幻读问题的一个典型场景：

1.  事务A执行快照读：`SELECT * FROM user WHERE age = 20;` // 假设返回2条记录
2.  事务B插入一条新数据并提交：`INSERT INTO user VALUES (25, ‘Tom’, 20);` // 插入age=20的记录
3.  事务A执行当前读（如更新操作）：`UPDATE user SET name = ‘Leo’ WHERE age = 20;` // 此时会更新到**3条**记录（包括事务B新插入的那条）
4.  事务A再次执行快照读：`SELECT * FROM user WHERE age = 20;` // 在RR级别下，由于沿用旧的`Read View`，仍然只看到2条记录

此时，事务A发现“我明明只查到2条，怎么更新了3条？”，这就是幻读现象。

### 如何解决幻读？

![](img/356142b0a4191045de70d4e89deeb6ee_11.png)

幻读需要通过**加锁**来解决，特别是**间隙锁（Gap Lock）** 和**临键锁（Next-Key Lock）**。

**解决方案**：
在需要防止幻读的查询中，使用`SELECT ... FOR UPDATE`或`SELECT ... LOCK IN SHARE MODE`进行**当前读**并加锁。

例如：
```sql
-- 事务A
BEGIN;
SELECT * FROM user WHERE age = 20 FOR UPDATE; -- 当前读，对满足条件的记录及间隙加锁
-- 此时事务B尝试 INSERT INTO user VALUES (25, ‘Tom’, 20); 会被阻塞
COMMIT;
```
通过加锁（特别是间隙锁），阻止了其他事务在查询条件范围内插入新的数据，从而消除了幻读的可能性。

![](img/356142b0a4191045de70d4e89deeb6ee_13.png)

---

## 总结 🎯

本节课中我们一起学习了MySQL MVCC的核心机制：

1.  **MVCC实现**：通过`undo log`链维护数据行的多个版本，并结合`Read View`来判断数据对事务的可见性。
2.  **隔离级别差异**：
    *   **RC级别**：每次快照读都生成新`Read View`，可能读到其他已提交事务的最新数据。
    *   **RR级别**：仅在第一次快照读时生成`Read View`，保证事务内读的一致性。
3.  **幻读问题**：MVCC本身无法解决幻读。幻读发生在**快照读**与**当前读**混合使用的场景。
4.  **幻读解决方案**：通过`SELECT ... FOR UPDATE`等语句进行当前读并加锁（尤其是间隙锁），来阻止其他事务在查询范围内插入数据，从而避免幻读。

理解这些原理，对于设计高并发应用和排查数据库并发问题至关重要。