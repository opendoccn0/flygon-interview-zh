# MySQL调优：P47：0.7 索引的优化

在本节课中，我们将要学习索引优化中的几个核心概念，包括自然主键与代理主键的区别、前缀索引的选择性、利用索引扫描进行排序，以及一些常见的索引失效情况。通过理解这些概念，你将能够更有效地设计和优化数据库索引。

## 自然主键与代理主键 🔑

上一节我们介绍了索引的基础知识，本节中我们来看看主键设计中的两个重要概念：自然主键和代理主键。

自然主键表示与当前业务系统挂钩的列作为主键。代理主键表示与当前业务系统无关的列作为主键。

例如，我们创建一张 `person` 表。通常表上都会有一个 `ID` 列。创建 `ID` 列是为了建立一个主键，作为唯一标识。如果是为了唯一标识，设置成 `username` 不行吗？为什么需要主键？使用 `username` 可以吗？为什么要有主键？这是为了保证与业务的无关联性，保证与业务的无关联性。

![](img/248c87de1b984179368efbaa5ae998a4_1.png)

![](img/248c87de1b984179368efbaa5ae998a4_2.png)

因此，在建主键时，推荐使用代理主键，即尽量不要与其他业务性内容挂钩。所以建表时都有一个 `ID` 列。建议使用代理主键。

![](img/248c87de1b984179368efbaa5ae998a4_4.png)

例如，现在要存一个表，表叫身份证表。身份证表里要取唯一键的话，可以取一个叫 `id_card` 的列，身份证号肯定是唯一的。它可以作为主键。同时也可以再建一个 `ID` 列，`ID` 也可以成为一个主键。使用 `ID` 好还是使用 `id_card` 好？`id_card` 也可以作为主键。建议使用 `ID`。建议使用 `ID` 有特殊的意义。

![](img/248c87de1b984179368efbaa5ae998a4_6.png)

## 前缀索引 📏

![](img/248c87de1b984179368efbaa5ae998a4_8.png)

![](img/248c87de1b984179368efbaa5ae998a4_9.png)

以下是关于前缀索引的介绍。

前缀索引也非常简单。在我们刚刚的 `sakila` 数据库里，`show tables` 中有一张表叫 `city`。我们创建这个表，并导入数据。

![](img/248c87de1b984179368efbaa5ae998a4_11.png)

![](img/248c87de1b984179368efbaa5ae998a4_12.png)

```sql
-- 创建表并导入数据的语句示例
CREATE TABLE city_demo LIKE city;
INSERT INTO city_demo SELECT * FROM city;
-- 重复执行插入语句以增加数据量
INSERT INTO city_demo SELECT * FROM city_demo;
```

执行多次插入后，数据量会翻倍。尽量让数据值稍多一点，以便观察特点。数据准备好后，可以更新城市名称，随机打乱一下城市名称，避免太一致。这个过程会比较慢。

```sql
UPDATE city_demo SET city = (SELECT city FROM city ORDER BY RAND() LIMIT 1);
```

现在表里有很多行数据。查询一下：

![](img/248c87de1b984179368efbaa5ae998a4_14.png)

```sql
SELECT * FROM city_demo LIMIT 20;
```

![](img/248c87de1b984179368efbaa5ae998a4_15.png)

![](img/248c87de1b984179368efbaa5ae998a4_16.png)

![](img/248c87de1b984179368efbaa5ae998a4_17.png)

数据中有些语句非常长，有些非常短。如果现在要给 `city` 列建索引，怎么建？可以把完整字符串当成一个索引，但这样明显比较长。可以取其中一部分来作为索引。取这一部分时，很难判断应该取三个、四个、五个还是六个字符。这里有一个索引的选择性问题。

什么是索引选择性？看这个SQL语句：

```sql
SELECT COUNT(*) AS cnt, city FROM city_demo GROUP BY city ORDER BY cnt DESC LIMIT 10;
```

![](img/248c87de1b984179368efbaa5ae998a4_19.png)

这个语句统计有多少个名称相同的城市。当有了这样的值之后，会发现如果按全字符串建索引比较麻烦。可以换另一种方式，只取其中一部分来参与运算。

![](img/248c87de1b984179368efbaa5ae998a4_20.png)

![](img/248c87de1b984179368efbaa5ae998a4_21.png)

这时来看这个语句：

![](img/248c87de1b984179368efbaa5ae998a4_23.png)

![](img/248c87de1b984179368efbaa5ae998a4_24.png)

```sql
SELECT COUNT(*) AS cnt, LEFT(city,3) AS pref FROM city_demo GROUP BY pref ORDER BY cnt DESC LIMIT 10;
```

`LEFT(city,3)` 是取左边前三个字符。这时算出的数据量级也很大，重复度太高，失去了统计意义。可以再做合理测试，把3改成4。

```sql
SELECT COUNT(*) AS cnt, LEFT(city,4) AS pref FROM city_demo GROUP BY pref ORDER BY cnt DESC LIMIT 10;
```

![](img/248c87de1b984179368efbaa5ae998a4_26.png)

值变少了。改成5。

![](img/248c87de1b984179368efbaa5ae998a4_27.png)

```sql
SELECT COUNT(*) AS cnt, LEFT(city,5) AS pref FROM city_demo GROUP BY pref ORDER BY cnt DESC LIMIT 10;
```

![](img/248c87de1b984179368efbaa5ae998a4_29.png)

![](img/248c87de1b984179368efbaa5ae998a4_31.png)

值又少了。改成6。

```sql
SELECT COUNT(*) AS cnt, LEFT(city,6) AS pref FROM city_demo GROUP BY pref ORDER BY cnt DESC LIMIT 10;
```

值少了。改成7。

```sql
SELECT COUNT(*) AS cnt, LEFT(city,7) AS pref FROM city_demo GROUP BY pref ORDER BY cnt DESC LIMIT 10;
```

![](img/248c87de1b984179368efbaa5ae998a4_33.png)

当依次往上增长时，会发现截取到某个长度时，这个数量级和第一次查询时的数量级已经差不多了。差异不大之后，可能不是最优的。如果把长度再调高一点，改成8个，就更匹配了。

```sql
SELECT COUNT(*) AS cnt, LEFT(city,8) AS pref FROM city_demo GROUP BY pref ORDER BY cnt DESC LIMIT 10;
```

调完8之后，发现8和7的效果差不多。再改成9，效果也是一样的。这时发现，其实7就是最合适的一个值。可以把字符串的前7个长度作为索引。这前7个肯定比最开始的完整数据要少很多。这叫做索引的选择性。也就是说，可以选择其中一部分来参与整体的数据计算。

还有一种方式可以通过这个方式来计算：

```sql
SELECT COUNT(DISTINCT LEFT(city,3))/COUNT(*) AS sel3,
COUNT(DISTINCT LEFT(city,4))/COUNT(*) AS sel4,
COUNT(DISTINCT LEFT(city,5))/COUNT(*) AS sel5,
COUNT(DISTINCT LEFT(city,6))/COUNT(*) AS sel6,
COUNT(DISTINCT LEFT(city,7))/COUNT(*) AS sel7,
COUNT(DISTINCT LEFT(city,8))/COUNT(*) AS sel8
FROM city_demo;
```

计算出来一个比率。当这个比率一直在往上走，到7的时候，后面也是这个值，所以7也可以做这样一个判断。7就是一个最合适的值。

![](img/248c87de1b984179368efbaa5ae998a4_35.png)

![](img/248c87de1b984179368efbaa5ae998a4_36.png)

这样做有意义。数据值再怎么变化，跟现在建索引有关系吗？没关系。可以再做一次统计。例如一张表插入数据，每次到一个时间节点时，可以再重建当前索引。总体上，在公司里，查询操作比插入操作多。插入并不是特别多，很少会出现持续不断海量增加数据的情况。这样做是有意义的，会减少整体的IO量。这时索引速度一定是比较快的。如果觉得不适用，可以不用。但要知道MySQL里提供了这样一种方式，可以用来进行使用。

![](img/248c87de1b984179368efbaa5ae998a4_38.png)

## 使用索引扫描来排序 🔄

排序在数据库里是比较耗时的操作。结合索引的数据结构，索引本身是有序的，所以可以利用索引来进行排序。如果看执行计划比较多，经常能看到一个描述叫 `Using filesort`。这个 `Using filesort` 表示要使用文件来进行排序了。如果不出现它，意味着使用索引来进行排序。在进行合理选择时，要尽量保证查询不出现 `Using filesort`。

来看一个例子。查看表 `rental` 的索引。

```sql
SHOW INDEX FROM rental;
```

![](img/248c87de1b984179368efbaa5ae998a4_40.png)

表里有多个索引。写一个SQL语句：

```sql
EXPLAIN SELECT rental_id, staff_id FROM rental WHERE rental_date = '2005-05-25' ORDER BY inventory_id, customer_id;
```

`rental_date`, `inventory_id`, `customer_id` 这三个列能够匹配上存在的组合索引。查看执行计划，有出现 `Using filesort` 吗？没有。意味着可以使用当前索引进行排序。

改一下，删掉 `inventory_id` 条件。

```sql
EXPLAIN SELECT rental_id, staff_id FROM rental WHERE rental_date = '2005-05-25' ORDER BY customer_id;
```

这还符合组合索引的最左匹配原则吗？不符合了。查看效果，后面出现了 `Using filesort`。意味着下面这种方式用到了文件排序，而上面这种方式没有用，用的是索引排序。实际查询时，哪个比较好？区别在于执行计划。上面没有 `Using filesort`，表示利用索引排序。下面有 `Using filesort`，表示利用文件排序。

在使用组合索引时，要注意。下面的查询不会利用索引：

```sql
-- 范围查询导致后面索引列失效
EXPLAIN SELECT rental_id, staff_id FROM rental WHERE rental_date > '2005-05-25' ORDER BY inventory_id, customer_id;
```

![](img/248c87de1b984179368efbaa5ae998a4_42.png)

![](img/248c87de1b984179368efbaa5ae998a4_43.png)

如果查询条件里没有带任何条件，只是 `ORDER BY`，并且 `ORDER BY` 包含了组合索引，会不会走索引？也不会。

```sql
EXPLAIN SELECT rental_id, staff_id FROM rental ORDER BY rental_date, inventory_id, customer_id;
```

这也不会走索引。关键是索引的选择。

![](img/248c87de1b984179368efbaa5ae998a4_45.png)

![](img/248c87de1b984179368efbaa5ae998a4_47.png)

还有失效情况。看这个语句：

```sql
EXPLAIN SELECT rental_id, staff_id FROM rental WHERE rental_date = '2005-05-25' ORDER BY inventory_id DESC, customer_id ASC;
```

在进行排序时，必须全部是升序或全部是降序，不能一个升序一个降序。因为组合索引的数据组织形式是先匹配第一列，再匹配第二列，不能智能地混合排序顺序。

推荐使用索引扫描来进行排序。但是否能走，还要看具体的实际情况。

![](img/248c87de1b984179368efbaa5ae998a4_49.png)

## 索引失效情况 🚫

以下是关于 `OR`、`IN`、`UNION ALL` 等操作是否使用索引的介绍。

![](img/248c87de1b984179368efbaa5ae998a4_51.png)

`UNION ALL` 能够使用索引。`OR` 是否走索引？这需要根据情况判断。

看这个语句，使用了 `UNION ALL`，会走对应的索引。

![](img/248c87de1b984179368efbaa5ae998a4_53.png)

![](img/248c87de1b984179368efbaa5ae998a4_54.png)

```sql
EXPLAIN SELECT * FROM actor WHERE actor_id = 1 UNION ALL SELECT * FROM actor WHERE actor_id = 2;
```

`actor_id` 是主键索引。`IN` 也会走索引。

```sql
EXPLAIN SELECT * FROM actor WHERE actor_id IN (1,2);
```

`OR` 也会走索引。

```sql
EXPLAIN SELECT * FROM actor WHERE actor_id = 1 OR actor_id = 2;
```

三种情况都会走对应的索引。这时做什么样的选择？要根据具体的SQL语句以及创建索引的方式来做具体判断，是否执行索引。不要笼统地说是否走索引。

如果是一个单列索引，`OR` 会使用索引。如果是组合索引，`OR` 不会使用索引。这要分情况：
1.  如果全部的列都是组合索引，那么会使用全部列对应的索引。
2.  如果部分列是组合索引，那么不会走索引。

范围列可以用到索引。但要注意，在组合索引使用时，如果中间添加了范围条件查询，后面的列是不会再做索引的。例如，组合索引 `(A, B, C)`，查询 `A=1 AND B>2 AND C=3`，`C` 不会使用索引。正常情况下，如果只有一个列，范围查询是可以的。必须遵循从左到右的顺序。

![](img/248c87de1b984179368efbaa5ae998a4_56.png)

强制类型转换会触发全表扫描。在做类型匹配时，一定要把全部的类型完整匹配上。

例如，有一个 `user` 表，`phone` 列是 `varchar` 类型，并且有索引。

```sql
CREATE TABLE user (
    id INT PRIMARY KEY,
    phone VARCHAR(20),
    INDEX idx_phone (phone)
);
```

![](img/248c87de1b984179368efbaa5ae998a4_58.png)

查询时：

![](img/248c87de1b984179368efbaa5ae998a4_60.png)

```sql
-- 不走索引，因为发生了类型转换
EXPLAIN SELECT * FROM user WHERE phone = 13800138000;
-- 走索引，类型匹配
EXPLAIN SELECT * FROM user WHERE phone = '13800138000';
```

![](img/248c87de1b984179368efbaa5ae998a4_62.png)

当 `phone` 列是字符串类型，而查询条件使用数字时，MySQL会进行隐式类型转换，导致索引失效，触发全表扫描。

![](img/248c87de1b984179368efbaa5ae998a4_64.png)

本节课中我们一起学习了自然主键与代理主键的选择、前缀索引的选取方法、如何利用索引优化排序，以及识别 `OR`、范围查询、类型转换等导致索引失效的常见情况。掌握这些知识，有助于你设计出更高效的数据库索引，提升查询性能。