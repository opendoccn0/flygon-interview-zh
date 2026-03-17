# 058：Spring Boot配置文件及区别 📝

![](img/d7e4d922b9b2c8a7d6c7410370cc72e8_1.png)

![](img/d7e4d922b9b2c8a7d6c7410370cc72e8_3.png)

在本节课中，我们将要学习Spring Boot的配置文件，包括其格式、加载方式以及如何通过注解将配置属性注入到Java类中。我们还将探讨两种主要配置文件（`.properties`和`.yml`/`.yaml`）的区别。

## 项目创建方式回顾 🛠️

![](img/d7e4d922b9b2c8a7d6c7410370cc72e8_5.png)

上一节我们介绍了如何创建Spring Boot项目。本节中我们来看看在IntelliJ IDEA中更便捷的创建方式。

![](img/d7e4d922b9b2c8a7d6c7410370cc72e8_7.png)

![](img/d7e4d922b9b2c8a7d6c7410370cc72e8_9.png)

在公司开发环境中，通常不会从官网下载压缩包来创建项目。IntelliJ IDEA集成了Spring Initializr功能，可以方便地创建项目。

![](img/d7e4d922b9b2c8a7d6c7410370cc72e8_11.png)

以下是创建步骤：
1.  关闭当前项目。
2.  选择 `File` -> `New` -> `Project`。
3.  选择 `Spring Initializr`，使用默认网址，点击 `Next`。
4.  填写项目信息（如Group: `com.mashibing`， Artifact: `study`）。
5.  点击 `Next`，选择需要的依赖（如Web、Lombok、DevTools）。
6.  点击 `Next`，选择项目保存目录。
7.  点击 `Finish` 完成创建。

![](img/d7e4d922b9b2c8a7d6c7410370cc72e8_13.png)

![](img/d7e4d922b9b2c8a7d6c7410370cc72e8_15.png)

生成的目录结构与之前从官网下载解压得到的一致。

![](img/d7e4d922b9b2c8a7d6c7410370cc72e8_17.png)

![](img/d7e4d922b9b2c8a7d6c7410370cc72e8_19.png)

## 自定义启动Banner 🎨

Spring Boot应用启动时，控制台会打印默认的Banner。我们可以自定义这个Banner。

![](img/d7e4d922b9b2c8a7d6c7410370cc72e8_21.png)

自定义Banner的方法如下：
1.  在 `src/main/resources` 目录下创建一个名为 `banner.txt` 的文件。
2.  将自定义的Banner文本内容粘贴到该文件中。

![](img/d7e4d922b9b2c8a7d6c7410370cc72e8_23.png)

![](img/d7e4d922b9b2c8a7d6c7410370cc72e8_25.png)

![](img/d7e4d922b9b2c8a7d6c7410370cc72e8_27.png)

![](img/d7e4d922b9b2c8a7d6c7410370cc72e8_29.png)

可以使用在线工具生成Banner文本，例如搜索“Spring Boot Banner Generator”找到相关网站。

![](img/d7e4d922b9b2c8a7d6c7410370cc72e8_31.png)

![](img/d7e4d922b9b2c8a7d6c7410370cc72e8_33.png)

## 项目打包与运行 📦

Spring Boot项目可以打包成可执行的JAR文件，便于部署。

![](img/d7e4d922b9b2c8a7d6c7410370cc72e8_35.png)

打包和运行步骤如下：
1.  在Maven工具窗口（`View` -> `Tool Windows` -> `Maven`）中找到项目。
2.  展开 `Lifecycle`，双击 `package` 进行打包。
3.  打包完成后，在 `target` 目录下会生成 `.jar` 文件。
4.  在命令行中使用 `java -jar 文件名.jar` 命令即可运行应用。

## 配置文件详解 ⚙️

![](img/d7e4d922b9b2c8a7d6c7410370cc72e8_37.png)

Spring Boot支持两种主要的配置文件格式：`.properties` 和 `.yml`/`.yaml`。

![](img/d7e4d922b9b2c8a7d6c7410370cc72e8_39.png)

### Properties格式

`application.properties` 文件使用 `key=value` 的格式。

**示例代码：**
```properties
server.port=8081
```

![](img/d7e4d922b9b2c8a7d6c7410370cc72e8_41.png)

### YAML格式

`application.yml` 或 `application.yaml` 文件使用缩进和 `key: value` 的格式，结构更清晰，支持复杂数据类型。

**示例代码：**
```yaml
server:
  port: 8082
```

**注意：** YAML格式中，冒号 `:` 后面必须有一个空格。

当两种格式的配置文件同时存在时，Spring Boot默认优先使用 `.properties` 文件中的配置。

## 配置属性注入 🧪

我们可以将配置文件中的自定义属性注入到Java Bean中。

![](img/d7e4d922b9b2c8a7d6c7410370cc72e8_43.png)

### 定义配置属性

![](img/d7e4d922b9b2c8a7d6c7410370cc72e8_45.png)

首先，在 `application.yml` 中定义一些属性。

**示例代码：**
```yaml
person:
  name: 张三
  age: 12
  sex: 男
  list:
    - book
    - movie
    - girl
```

![](img/d7e4d922b9b2c8a7d6c7410370cc72e8_47.png)

### 创建实体类并注入属性

创建一个Java类，并使用 `@ConfigurationProperties` 注解批量注入配置。

**示例代码：**
```java
package com.mashibing.entity;

import org.springframework.boot.context.properties.ConfigurationProperties;
import org.springframework.stereotype.Component;

import java.util.List;

![](img/d7e4d922b9b2c8a7d6c7410370cc72e8_49.png)

@Component
@ConfigurationProperties(prefix = "person")
public class Person {
    private String name;
    private Integer age;
    private String sex;
    private List<String> list;

    // 生成 Getter, Setter, toString 方法
    // ...
}
```

### 测试属性注入

Spring Boot提供了测试支持，可以编写测试类来验证属性是否注入成功。

**示例代码：**
```java
package com.mashibing;

import com.mashibing.entity.Person;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.context.SpringBootTest;

@SpringBootTest
class ApplicationTests {

    @Autowired
    Person person;

    @Test
    void contextLoads() {
        System.out.println(person);
    }
}
```

运行测试，控制台将打印出注入的属性值。

## 注解 `@ConfigurationProperties` 与 `@Value` 对比 🔍

上一节我们介绍了如何使用 `@ConfigurationProperties` 注入属性。本节中我们来看看它与 `@Value` 注解的区别。

以下是两种注解的主要区别：

*   **批量注入 vs. 单个注入**：`@ConfigurationProperties` 用于批量注入配置文件中的属性；`@Value` 用于逐个注入特定属性。
*   **松散绑定支持**：`@ConfigurationProperties` 支持松散绑定（例如，配置文件中 `last-name` 对应Java属性 `lastName`）；`@Value` 不支持。
*   **SpEL表达式**：`@Value` 支持SpEL表达式；`@ConfigurationProperties` 不支持。
*   **JSR303数据校验**：`@ConfigurationProperties` 支持使用 `@Validated` 和 `@Email` 等注解进行数据校验；`@Value` 不支持。
*   **复杂类型封装**：`@ConfigurationProperties` 可以注入Map、List等复杂类型；`@Value` 注入复杂类型较麻烦。

![](img/d7e4d922b9b2c8a7d6c7410370cc72e8_51.png)

**`@Value` 使用示例：**
```java
@Component
public class Person {
    @Value("${person.name}")
    private String name;
    @Value("${person.age}")
    private Integer age;
    // ... 其他属性和方法
}
```

![](img/d7e4d922b9b2c8a7d6c7410370cc72e8_53.png)

## 自定义注解基础 📚

`@ConfigurationProperties` 和 `@Value` 都是注解。理解注解有助于更好地使用它们。

Java注解本质上是代码的特殊标记，可以通过反射机制在运行时读取和处理。

![](img/d7e4d922b9b2c8a7d6c7410370cc72e8_55.png)

![](img/d7e4d922b9b2c8a7d6c7410370cc72e8_57.png)

### 元注解

定义注解时，会用到以下几个元注解：

*   **`@Target`**：指定注解可以应用的目标（如类、方法、字段）。
    *   **示例代码：** `@Target({ElementType.TYPE, ElementType.METHOD})`
*   **`@Retention`**：指定注解的保留策略（源码级、类文件级、运行时级）。
    *   **示例代码：** `@Retention(RetentionPolicy.RUNTIME)`
*   **`@Documented`**：指示注解信息包含在Javadoc中。
*   **`@Inherited`**：指示子类可以继承父类的该注解。

![](img/d7e4d922b9b2c8a7d6c7410370cc72e8_59.png)

![](img/d7e4d922b9b2c8a7d6c7410370cc72e8_61.png)

### 自定义注解示例

以下是一个简单的自定义注解示例：

![](img/d7e4d922b9b2c8a7d6c7410370cc72e8_63.png)

**示例代码：**
```java
import java.lang.annotation.*;

![](img/d7e4d922b9b2c8a7d6c7410370cc72e8_65.png)

@Target({ElementType.FIELD, ElementType.METHOD}) // 可用于字段和方法
@Retention(RetentionPolicy.RUNTIME) // 运行时保留
@Documented
public @interface MyAnnotation {
    String name() default "张三"; // 定义一个属性，默认值为"张三"
}
```

![](img/d7e4d922b9b2c8a7d6c7410370cc72e8_67.png)

**使用自定义注解：**
```java
public class Test {
    @MyAnnotation(name = "李四")
    private String field;

    @MyAnnotation
    public void method() {
        // ...
    }
}
```

![](img/d7e4d922b9b2c8a7d6c7410370cc72e8_69.png)

注解的解析通常依赖于反射机制。Spring框架在启动时会扫描这些注解，并执行相应的逻辑（如注入属性）。

---

![](img/d7e4d922b9b2c8a7d6c7410370cc72e8_71.png)

![](img/d7e4d922b9b2c8a7d6c7410370cc72e8_73.png)

本节课中我们一起学习了Spring Boot的配置文件格式（`.properties`和`.yml`）、如何将配置属性注入到Bean中，以及 `@ConfigurationProperties` 与 `@Value` 注解的区别。我们还简要回顾了Java自定义注解的基础知识，这些是理解Spring Boot许多自动配置和便捷特性的关键。