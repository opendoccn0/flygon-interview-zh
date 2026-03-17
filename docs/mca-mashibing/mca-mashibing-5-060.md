# 060：SpringBoot配置详解 📚

![](img/8e4bcff154b61d130311a2c81ac90181_0.png)

在本节课中，我们将系统回顾SpringBoot的核心配置知识，包括配置文件格式、属性注入、多环境配置以及YAML语法的使用。我们将通过清晰的公式、代码示例和对比，帮助初学者理解和掌握这些基础但至关重要的概念。

## 回顾与概述

上一节我们介绍了SpringBoot的基本入门。本节中，我们来看看SpringBoot配置相关的核心知识点。

许多同学反馈希望有一份清晰的配置笔记。因此，这里整理了一份详细的文档，涵盖了从传统XML配置到SpringBoot现代化配置的转变。

## 配置文件格式

SpringBoot支持两种主流的配置文件格式，简化了传统的框架配置方式。

以下是支持的配置文件类型：

1.  **Properties文件**：采用 `key = value` 的格式进行配置。
    *   示例：`server.port = 8080`

2.  **YAML/YML文件**：采用缩进和`key: value`的格式，结构更清晰。
    *   示例：
        ```yaml
        server:
          port: 8080
        ```

## 属性注入与使用

配置好的属性需要在应用中使用。SpringBoot提供了简便的注入方式。

**1. 使用 @Value 注解**
这是最基础的注入方式，直接从配置文件中读取值注入到字段中。
```java
@Value("${person.name}")
private String name;
```

**2. 使用随机数**
SpringBoot配置文件支持直接生成随机值，无需在Java代码中编写Random逻辑。
*   配置示例（在 `.properties` 或 `.yml` 中）：
    ```
    my.random.int=${random.int}
    my.random.long=${random.long}
    ```
*   注入使用：
    ```java
    @Value("${my.random.int}")
    private int randomNumber;
    ```

**3. 使用 @ConfigurationProperties 进行批量绑定**
当需要将一组配置映射到一个Java对象时，此注解非常高效。它支持松散绑定，即配置中的`firstName`可以对应Java类中的`firstName`、`first-name`或`first_name`字段。
*   配置示例（YAML）：
    ```yaml
    person:
      name: John
      age: 30
    ```
*   实体类代码：
    ```java
    @Component
    @ConfigurationProperties(prefix = "person")
    public class Person {
        private String name;
        private Integer age;
        // Getter 和 Setter 方法
    }
    ```

## 多环境配置

在实际开发中，我们需要为开发、测试、生产等不同环境配置不同的参数。SpringBoot提供了优雅的多环境配置支持。

**1. 创建多个配置文件**
命名格式为：`application-{profile}.properties` 或 `application-{profile}.yml`。
*   `application-dev.yml` (开发环境)
*   `application-test.yml` (测试环境)
*   `application-prod.yml` (生产环境)

**2. 激活指定环境**
在主配置文件（`application.yml`）中，通过`spring.profiles.active`属性指定激活哪个环境。
```yaml
spring:
  profiles:
    active: dev
```

**3. 在单个YAML文件中配置多环境**
可以使用`---`分隔符在一个YAML文件中定义所有环境配置。
```yaml
# 公共配置
spring:
  application:
    name: myapp

---
# 开发环境配置
spring:
  profiles: dev
server:
  port: 8080

---
# 生产环境配置
spring:
  profiles: prod
server:
  port: 80
```

## YAML语法精讲

YAML以数据为中心，语法比XML更简洁。以下是其核心语法规则。

以下是YAML的基本语法规则：

*   **大小写敏感**。
*   **使用缩进表示层级关系**，不允许使用Tab键，只允许使用空格。
*   **`#` 表示注释**。
*   **键值对**使用冒号`:`加空格表示，如 `key: value`。
*   **数组/列表**使用短横线`-`加空格表示。
    ```yaml
    hobbies:
      - music
      - reading
    ```
*   **引用**：可以使用`&`定义锚点，`*`引用锚点，或使用`${}`引用已定义的属性。
    ```yaml
    default: &default
      host: localhost
      port: 3306

    development:
      database: *default

    person:
      name: John
      greeting: Hello, ${person.name} # 引用同一文件内的属性
    ```

## @ConfigurationProperties 与 @Value 对比

为了帮助大家根据场景选择合适的注入方式，这里对两者进行一个简单对比。

| 特性 | @ConfigurationProperties | @Value |
| :--- | :--- | :--- |
| **功能** | **批量**绑定外部配置到Bean | **单个**值注入 |
| **松散绑定** | **支持** (如 `firstName` -> `first-name`) | **不支持** |
| **SpEL表达式** | **不支持** | **支持** (如 `#{2 * 5}`) |
| **JSR303数据校验** | **支持** (结合 `@Validated`) | **不支持** |
| **复杂类型** | **支持** (Map, List) | **不支持** |

**选择建议**：
*   当需要注入一组相关的配置属性时，优先使用 **`@ConfigurationProperties`**。
*   当只需要注入一个单独的、或需要SpEL动态计算的值时，使用 **`@Value`**。

## 总结

![](img/8e4bcff154b61d130311a2c81ac90181_2.png)

本节课中我们一起学习了SpringBoot配置的核心内容。我们回顾了Properties和YAML两种配置文件格式，详细讲解了通过`@Value`和`@ConfigurationProperties`进行属性注入的方法，并探讨了如何利用随机数配置和多环境配置来适应不同的开发阶段。最后，我们对比了两种主要注入方式的差异，以帮助你在实际项目中做出合适的选择。掌握这些配置基础是熟练使用SpringBoot进行高效开发的关键一步。