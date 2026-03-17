# 148：Mapping 是什么？你知道 ES 中有哪些数据类型 📚

![](img/a7282456522ec98b8beca26ff8b51fbe_1.png)

在本节课中，我们将要学习 Elasticsearch 中一个核心概念：Mapping。我们将探讨它的定义、作用，并详细介绍 Elasticsearch 支持的各种数据类型，帮助你理解它与传统关系型数据库表结构的异同。

![](img/a7282456522ec98b8beca26ff8b51fbe_3.png)

## 概述

![](img/a7282456522ec98b8beca26ff8b51fbe_4.png)

Mapping 是 Elasticsearch 中的一个核心概念。字面翻译为“映射”。为了更好地理解，我们可以将其类比为关系型数据库中的表结构。

上一节我们介绍了 Mapping 的基本概念，本节中我们来看看它与关系型数据库的具体区别。

## Mapping 与关系型数据库表结构的类比

![](img/a7282456522ec98b8beca26ff8b51fbe_6.png)

在关系型数据库（如 MySQL）中，表结构定义了字段名称、数据类型、字段长度、是否主键等属性。Elasticsearch 的 Mapping 也包含了类似的概念，用于定义索引中字段的属性。

![](img/a7282456522ec98b8beca26ff8b51fbe_8.png)

以下是 Mapping 中包含的一些关键属性：
*   **字段名称**：每个文档中存储数据的键。
*   **数据类型 (type)**：定义字段存储数据的格式，如文本、数字、日期等。
*   **其他属性**：例如是否建立倒排索引、使用何种分词器、是否存储原始值等。

![](img/a7282456522ec98b8beca26ff8b51fbe_9.png)

最大的区别在于，Elasticsearch 存储的数据结构是 JSON 格式的。此外，Elasticsearch 引入了一些关系型数据库中没有的概念，例如**分词器 (analyzer)** 和**子字段 (fields)**。

在面试时，如果被问到这个问题，可以抓住这几个要点：它的文档格式是 JSON；它包含一些特有概念如分词器；它类似于关系型数据库的表结构，但有区别。

![](img/a7282456522ec98b8beca26ff8b51fbe_11.png)

## Elasticsearch 支持的数据类型

![](img/a7282456522ec98b8beca26ff8b51fbe_12.png)

![](img/a7282456522ec98b8beca26ff8b51fbe_13.png)

![](img/a7282456522ec98b8beca26ff8b51fbe_14.png)

理解了 Mapping 的作用后，我们来看看 Elasticsearch 支持哪些数据类型。掌握这些类型是定义高效 Mapping 的基础。

![](img/a7282456522ec98b8beca26ff8b51fbe_15.png)

以下是 ES 中常见的数据类型：

![](img/a7282456522ec98b8beca26ff8b51fbe_17.png)

### 1. 核心数据类型
*   **数字类型**：与编程语言中的类型类似，用于存储数值。
    *   `long`, `integer`, `short`, `byte`
    *   `double`, `float`
    *   `half_float`, `scaled_float`
*   **关键字类型 (Keyword)**：适用于精确匹配，不进行分词。这是非常重要的类型。
    *   `keyword`：标准关键字类型。
    *   `constant_keyword`：始终包含相同值的关键字。
    *   `wildcard`：适用于通配符查询的关键字。
*   **文本类型 (Text)**：**这是 Elasticsearch 最重要的类型**。默认会被分词，用于构建倒排索引，以实现全文检索功能。
*   **日期类型 (Date)**：用于存储日期和时间。
*   **布尔类型 (Boolean)**：存储 `true` 或 `false`。
*   **二进制类型 (Binary)**：存储 Base64 编码的二进制数据。
*   **范围类型 (Range)**：存储一个范围值，如 `integer_range`, `date_range`。
*   **别名类型 (Alias)**：为现有字段定义别名。

### 2. 复杂数据类型
上一节我们介绍了核心的简单类型，本节中我们来看看用于处理复杂数据结构的类型。它们的性能依次下降。
*   **对象类型 (Object)**：用于存储单个 JSON 对象。
*   **嵌套类型 (Nested)**：用于存储对象数组，并保持数组中对象的独立性，便于独立查询。
*   **父子关联类型 (Join)**：用于在文档间建立父子关系，实现类似关系型数据库的关联查询。

![](img/a7282456522ec98b8beca26ff8b51fbe_19.png)

![](img/a7282456522ec98b8beca26ff8b51fbe_20.png)

![](img/a7282456522ec98b8beca26ff8b51fbe_21.png)

### 3. 地理位置数据类型
*   **地理点类型 (Geo-point)**：存储经度和纬度定义的单个地理坐标点。
*   **地理形状类型 (Geo-shape)**：存储复杂的多边形、线条等地理形状。

### 4. 专用数据类型
*   **IP 类型 (IP)**：存储 IPv4 或 IPv6 地址。
*   **完成建议类型 (Completion)**：用于自动补全功能。
*   **令牌计数类型 (Token count)**：统计字符串中分词后的令牌数量。
*   **附件类型 (Attachment)**：通过插件支持，用于处理如 PDF、Word 等文件附件（现已不推荐，需用 `ingest-attachment` 插件替代）。

![](img/a7282456522ec98b8beca26ff8b51fbe_23.png)

![](img/a7282456522ec98b8beca26ff8b51fbe_24.png)

![](img/a7282456522ec98b8beca26ff8b51fbe_25.png)

## 动态映射 vs. 显式映射

![](img/a7282456522ec98b8beca26ff8b51fbe_27.png)

与关系型数据库必须在插入数据前严格定义表结构不同，Elasticsearch 的 Mapping 创建非常灵活。这引出了两种映射方式。

以下是两种主要的映射创建方式：

![](img/a7282456522ec98b8beca26ff8b51fbe_29.png)

### 动态映射 (Dynamic Mapping)
当向一个不存在的索引写入文档时，Elasticsearch 会自动根据文档字段的值推断其类型，并创建对应的 Mapping。例如，写入字符串 `"hello"` 会映射为 `text` 类型并附带一个 `keyword` 子字段；写入数字 `123` 会映射为 `long` 类型。
```json
PUT /my_index/_doc/1
{
  "message": "hello world",
  "count": 123
}
```
执行后，Elasticsearch 会自动为 `my_index` 索引创建包含 `message` (text) 和 `count` (long) 字段的 Mapping。

### 显式映射 (Explicit Mapping)
在生产环境中，**通常推荐使用显式映射**。在创建索引时或之后，手动定义字段的 Mapping。这样可以精确控制每个字段的数据类型和属性（如分词器、是否索引），避免动态映射可能导致的类型不准确或性能问题。
```json
PUT /my_index
{
  "mappings": {
    "properties": {
      "user_name": {
        "type": "keyword"
      },
      "content": {
        "type": "text",
        "analyzer": "ik_max_word"
      },
      "age": {
        "type": "integer"
      }
    }
  }
}
```

## 常用 Mapping 参数

![](img/a7282456522ec98b8beca26ff8b51fbe_31.png)

![](img/a7282456522ec98b8beca26ff8b51fbe_32.png)

在定义显式映射时，我们可以使用各种参数来精细控制字段的行为。了解这些参数有助于进行索引调优。

![](img/a7282456522ec98b8beca26ff8b51fbe_34.png)

以下是一些常用的 Mapping 参数：
*   **`type`**：字段的数据类型。
*   **`index`**：控制字段是否被索引。设置为 `false` 的字段不可被搜索，但可被聚合或返回。例如：`"index": false`。
*   **`analyzer`**：指定文本字段在索引时和搜索时使用的分词器。
*   **`search_analyzer`**：指定搜索时使用的分词器（可与 `analyzer` 不同）。
*   **`fields`**：多字段特性。允许同一个字段值以不同的方式索引。例如，一个 `text` 类型的主字段用于全文搜索，同时定义一个 `keyword` 子字段用于排序和聚合。
    ```json
    "city": {
      "type": "text",
      "fields": {
        "raw": {
          "type": "keyword"
        }
      }
    }
    ```
*   **`store`**：决定字段值是否单独存储到磁盘（与 `_source` 分开）。通常使用默认值 `false`，因为 `_source` 已包含原始文档。
*   **`doc_values`**：为了排序和聚合，将字段值以列式存储。默认开启，对非文本字段和 `keyword` 字段非常重要。
*   **`boost`**：设置字段的权重，影响相关性评分。现已不推荐在 Mapping 中设置，建议在查询时指定。
*   **`null_value`**：为 `null` 值指定一个替代值，以便该文档可被索引和搜索。
*   **`copy_to`**：将多个字段的值复制到一个组字段中，方便进行跨字段搜索。
    ```json
    "first_name": { "type": "text", "copy_to": "full_name" },
    "last_name": { "type": "text", "copy_to": "full_name" },
    "full_name": { "type": "text" }
    ```

## 总结

![](img/a7282456522ec98b8beca26ff8b51fbe_36.png)

![](img/a7282456522ec98b8beca26ff8b51fbe_37.png)

本节课中我们一起学习了 Elasticsearch 的核心概念 Mapping。
*   **Mapping 的定义与作用**：它类似于关系型数据库的表结构，定义了索引中字段的名称、数据类型及其各种属性，是数据存储和检索的蓝图。
*   **数据类型**：我们详细了解了 ES 丰富的数据类型，包括核心类型（如 `text`, `keyword`, 数字类型）、复杂类型（`object`, `nested`, `join`）以及地理位置等专用类型。其中，`text` 类型对于全文检索至关重要。
*   **映射创建方式**：理解了**动态映射**的便利性和**显式映射**在生产环境中的必要性。显式映射能提供更好的性能和可控性。
*   **Mapping 参数**：认识了如 `index`, `analyzer`, `fields`, `doc_values` 等关键参数，它们用于优化字段的存储、索引和搜索行为。

![](img/a7282456522ec98b8beca26ff8b51fbe_38.png)

![](img/a7282456522ec98b8beca26ff8b51fbe_39.png)

![](img/a7282456522ec98b8beca26ff8b51fbe_40.png)

掌握 Mapping 是高效使用 Elasticsearch 的基础，它直接影响到搜索的准确性、性能和资源的利用率。在后续的索引设计与调优中，这些知识将发挥重要作用。