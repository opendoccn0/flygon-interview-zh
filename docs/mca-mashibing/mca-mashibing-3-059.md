# 059：SpringBoot配置详解 📚

![](img/8cad1de2d5f656797d3775056d83ccf1_0.png)

在本节课中，我们将系统回顾SpringBoot的核心配置知识，包括配置文件格式、属性注入、多环境配置以及相关注解的对比。内容力求简单直白，帮助初学者快速掌握。

---

## 上节课回顾

上一节我们介绍了SpringBoot的基本入门和相关配置。为了帮助大家更好地理解，这里提供了一份整理好的笔记文档。文档涵盖了SpringBoot配置的核心内容。

以下是上节课的核心知识点列表：

*   **配置文件格式**：SpringBoot支持 `properties` 和 `yaml` 两种格式的配置文件。
*   **属性注入**：可以通过 `@Value` 注解将配置文件中的值注入到Bean中。
*   **随机数配置**：在配置文件中可以直接使用 `random` 生成随机值，例如 `random.int`。
*   **多环境配置**：使用 `spring.profiles.active` 属性来切换不同环境（如dev, test, prod）的配置。

## 配置文件详解

接下来，我们深入看看这两种配置文件的具体用法和特点。

### Properties 格式

`properties` 文件是传统的键值对格式。在SpringBoot项目中，其默认配置文件为 `application.properties`。

**基本语法**：
```properties
server.port=8080
custom.name=SpringBoot
```

**属性注入示例**：
在Java代码中，可以使用 `@Value` 注解来获取配置值。
```java
@Component
public class MyComponent {
    @Value("${custom.name}")
    private String name;
    // ... getter and setter
}
```

**随机数生成**：
配置文件支持内嵌的随机值生成。
```properties
# 生成一个随机整数
my.random.number=${random.int}
# 生成一个指定范围的随机整数
my.random.range=${random.int[10, 20]}
```

### YAML 格式

YAML（YAML Ain‘t Markup Language）是一种以数据为中心、结构清晰的配置文件格式。其默认配置文件为 `application.yml`。

**基本语法**：
YAML使用缩进来表示层级关系。
```yaml
server:
  port: 8080
custom:
  name: SpringBoot
```

**多环境配置**：
可以在一个YAML文件中通过 `---` 分隔符来定义多个环境配置。
```yaml
# 公共配置
spring:
  application:
    name: myapp

---
# 开发环境
spring:
  profiles: dev
server:
  port: 8081

---
# 生产环境
spring:
  profiles: prod
server:
  port: 80
```
激活指定环境可通过启动参数或配置文件设置：`spring.profiles.active=dev`。

**松散绑定与@ConfigurationProperties**：
YAML支持更复杂的结构绑定。使用 `@ConfigurationProperties` 注解可以轻松地将配置映射到一个JavaBean上，并支持松散绑定（如配置文件中的 `first-name` 对应Java属性 `firstName`）。

配置文件示例：
```yaml
person:
  name: 张三
  age: 25
```

实体类示例：
```java
@Component
@ConfigurationProperties(prefix = "person")
public class Person {
    private String name;
    private Integer age;
    // ... getters and setters
}
```

## 核心注解对比

在属性注入方面，`@ConfigurationProperties` 和 `@Value` 是最常用的两个注解。以下是它们的主要区别。

| 特性 | @ConfigurationProperties | @Value |
| :--- | :--- | :--- |
| **功能** | **批量**注入配置文件中的属性 | **单个**属性注入 |
| **松散绑定** | **支持**（如 `first-name` -> `firstName`) | **不支持** |
| **SpEL表达式** | **不支持** | **支持** |
| **复杂类型** | **支持**（如Map, List） | **不支持** |
| **适用场景** | 注入多个相关属性，特别是自定义配置类 | 注入单个、分散的简单值 |

简单来说，如果需要将一组相关的配置属性映射到一个对象中，优先使用 `@ConfigurationProperties`；如果只是获取某个单独的配置值，使用 `@Value` 更为方便。

---

## 总结

![](img/8cad1de2d5f656797d3775056d83ccf1_2.png)

本节课我们一起系统回顾了SpringBoot的配置体系。我们学习了 `properties` 和 `yaml` 两种配置文件的写法，掌握了通过 `@Value` 和 `@ConfigurationProperties` 进行属性注入的方法，并了解了如何利用 `spring.profiles.active` 实现多环境配置切换。理解这些基础配置是熟练使用SpringBoot进行开发的关键。