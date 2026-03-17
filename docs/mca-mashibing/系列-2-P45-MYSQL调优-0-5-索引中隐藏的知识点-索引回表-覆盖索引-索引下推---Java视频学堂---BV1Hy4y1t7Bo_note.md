# MySQL调优：P45：0.5 索引中隐藏的知识点：索引回表、覆盖索引、索引下推 📚

![](img/5027b1cc2077a5e8179c66d2debbe911_0.png)

在本节课中，我们将要学习索引的匹配方式、哈希索引的特点与限制，以及一些关键的索引概念，如索引回表、覆盖索引和索引下推。这些知识对于理解SQL性能优化至关重要。

上一节我们介绍了索引的基本原理和分类，本节中我们来看看索引在实际查询中是如何被匹配和使用的。

## 索引匹配方式 🔍

索引匹配方式描述了数据库在使用索引查找数据时遵循的规则。以下是几种常见的匹配方式：

以下是几种索引匹配方式及其示例：

![](img/5027b1cc2077a5e8179c66d2debbe911_2.png)

1.  **全值匹配**
    当查询条件精确匹配索引中的所有列时，称为全值匹配。例如，对于组合索引 `(name, age, pos)`，查询 `WHERE name = ‘zhangsan’ AND age = 30 AND pos = ‘dev’` 会使用整个索引。
    ```sql
    EXPLAIN SELECT * FROM staffs WHERE name = ‘zhangsan’ AND age = 30 AND pos = ‘dev’;
    ```
    执行计划中的 `key_len` 字段（例如140）表示索引使用的总字节长度，其计算方式为：各字段定义长度之和乘以字符集字节数，加上整数类型（如int占4字节）和是否为NULL的标志位等。

![](img/5027b1cc2077a5e8179c66d2debbe911_4.png)

2.  **匹配最左前缀**
    组合索引遵循最左前缀原则。查询可以只使用索引定义中的最左边连续列。例如，使用索引 `(name, age, pos)` 查询 `WHERE name = ‘zhangsan’ AND age = 30` 是有效的。
    ```sql
    EXPLAIN SELECT * FROM staffs WHERE name = ‘zhangsan’ AND age = 30;
    ```
    此时的 `key_len`（例如78）仅计算了已使用的 `name` 和 `age` 列的长度。

![](img/5027b1cc2077a5e8179c66d2debbe911_6.png)

![](img/5027b1cc2077a5e8179c66d2debbe911_8.png)

![](img/5027b1cc2077a5e8179c66d2debbe911_10.png)

3.  **匹配列前缀**
    可以匹配某一列值的开头部分。例如，`WHERE name LIKE ‘zha%’` 可以使用到 `name` 列的索引。但 `WHERE name LIKE ‘%san’` 则会导致索引失效，因为无法利用索引的有序性。
    ```sql
    EXPLAIN SELECT * FROM staffs WHERE name LIKE ‘zha%’; -- 可能使用索引
    EXPLAIN SELECT * FROM staffs WHERE name LIKE ‘%san’; -- 索引失效
    ```

![](img/5027b1cc2077a5e8179c66d2debbe911_12.png)

4.  **匹配范围值**
    索引可以用于范围查询（如 `>`, `<`, `BETWEEN`）。例如，`WHERE age > 30`。
    ```sql
    EXPLAIN SELECT * FROM staffs WHERE age > 30;
    ```
    **注意**：在组合索引中，如果某一列使用了范围查询，则其右边的列将无法再使用索引进行过滤。例如 `WHERE name = ‘zhangsan’ AND age > 30 AND pos = ‘dev’`，`pos` 列将不会在索引层面被使用。

5.  **精确匹配某一列并范围匹配另一列**
    即上述第4点中的例子，索引可以用于前几列的精确匹配和后续某一列的范围匹配。

6.  **只访问索引的查询（覆盖索引）**
    当查询的列完全包含在索引中时，数据库可以直接从索引中获取数据，无需回表读取数据行，效率极高。例如，索引是 `(name, age, pos)`，查询 `SELECT name, age FROM staffs WHERE name = ‘zhangsan’`。
    ```sql
    EXPLAIN SELECT name, age FROM staffs WHERE name = ‘zhangsan’;
    ```
    执行计划中的 `Extra` 字段会出现 `Using index`。

## 哈希索引 ⚡

![](img/5027b1cc2077a5e8179c66d2debbe911_14.png)

![](img/5027b1cc2077a5e8179c66d2debbe911_16.png)

哈希索引基于哈希表实现，只有精确匹配索引所有列的查询才有效。在MySQL中，只有Memory存储引擎显式支持哈希索引，而InnoDB引擎则支持“自适应哈希索引”。

以下是哈希索引的主要特点与限制：

*   **结构紧凑，查询快**：只存储哈希值和行指针，不存储字段值。
*   **无法排序**：数据不是按索引值顺序存储的。
*   **必须全值匹配**：不支持部分列匹配查找，必须使用索引所有列计算哈希值。
*   **仅支持等值查询**：不支持范围查询（如 `>`，`<`，`BETWEEN`）。
*   **存在哈希冲突**：需要好的哈希函数来减少冲突。
*   **维护成本高**：哈希冲突多时，维护代价较高。

![](img/5027b1cc2077a5e8179c66d2debbe911_18.png)

![](img/5027b1cc2077a5e8179c66d2debbe911_20.png)

**应用场景示例**：存储长URL时，可以新增一个存储URL哈希值（如CRC32）的列，并在此列上建立索引。查询时先通过哈希值快速定位，再精确比较URL内容，以减小索引大小。
```sql
SELECT id FROM url_table WHERE url_hash = CRC32(‘http://example.com’) AND url = ‘http://example.com’;
```

![](img/5027b1cc2077a5e8179c66d2debbe911_22.png)

![](img/5027b1cc2077a5e8179c66d2debbe911_24.png)

## 核心概念详解 🎯

![](img/5027b1cc2077a5e8179c66d2debbe911_26.png)

![](img/5027b1cc2077a5e8179c66d2debbe911_28.png)

上一节我们了解了索引的匹配方式，本节中我们来深入理解几个影响查询性能的核心概念。

### 索引回表

![](img/5027b1cc2077a5e8179c66d2debbe911_30.png)

![](img/5027b1cc2077a5e8179c66d2debbe911_32.png)

当查询的字段没有完全包含在所使用的索引中时，数据库需要通过索引中存储的主键值（或行指针）回到主键索引（聚簇索引）的数据页中去查找完整的行记录，这个过程称为“回表”。回表会增加额外的磁盘I/O，降低查询速度。
**示例**：表有主键id，索引 `(name)`。执行 `SELECT * FROM table WHERE name = ‘Alice’`，会先通过 `name` 索引找到对应的 `id`，再用 `id` 回表查询所有字段。

![](img/5027b1cc2077a5e8179c66d2debbe911_34.png)

![](img/5027b1cc2077a5e8179c66d2debbe911_36.png)

### 覆盖索引

![](img/5027b1cc2077a5e8179c66d2debbe911_38.png)

覆盖索引是指一个索引包含了查询语句需要返回的所有字段。使用覆盖索引的查询可以直接从索引中获取数据，避免了回表操作，能显著提升查询性能。
**示例**：索引 `(name, age)`。执行 `SELECT name, age FROM table WHERE name = ‘Alice’`，所需数据 `name` 和 `age` 都在索引中，无需回表。执行计划显示 `Using index`。

### 索引下推

索引下推是MySQL 5.6引入的优化技术。在没有ICP之前，存储引擎通过索引检索到数据后，会将所有满足索引条件的数据行返回给Server层，再由Server层根据其他WHERE条件进行过滤。有了ICP之后，如果WHERE条件中的某些列也属于索引的一部分，存储引擎会在索引遍历过程中就对这些条件进行过滤，从而减少回表次数和返回给Server层的数据量。
**示例**：表有联合索引 `(name, age)`。查询 `SELECT * FROM table WHERE name LIKE ‘张%’ AND age = 10`。
*   **无ICP**：存储引擎找到所有 `name` 以‘张’开头的记录，回表取出完整行，再交给Server层判断 `age=10`。
*   **有ICP**：存储引擎在索引内部判断 `name LIKE ‘张%’` 的同时，也会判断 `age=10`。只有同时满足两个条件的索引记录才会回表取数据。执行计划显示 `Using index condition`。

![](img/5027b1cc2077a5e8179c66d2debbe911_40.png)

本节课中我们一起学习了索引的多种匹配方式，理解了哈希索引的原理与局限，并深入掌握了索引回表、覆盖索引和索引下推这三个关键概念。合理利用覆盖索引和索引下推是避免回表、提升查询效率的重要手段。