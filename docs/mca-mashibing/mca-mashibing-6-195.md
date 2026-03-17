# 195：如何连接外部数据库？ 🗄️

在本节课中，我们将学习如何在 Spring Boot 项目中连接像 MySQL 或 Oracle 这样的外部数据库。这是一个考察应用操作能力的常见面试题，我们将通过清晰的步骤来掌握它。

## 概述

连接外部数据库的核心流程可以归纳为三个通用步骤：添加依赖、进行配置、使用注解。所有第三方组件的集成基本都遵循这个模式。下面，我们以 MySQL 为例，详细拆解每一步。

## 第一步：添加数据库驱动依赖

首先，我们需要在项目的构建管理文件（如 `pom.xml`）中添加对应数据库的连接器依赖。

以下是添加 MySQL 驱动依赖的示例代码：

```xml
<dependency>
    <groupId>mysql</groupId>
    <artifactId>mysql-connector-java</artifactId>
</dependency>
```

## 第二步：处理内置数据库依赖

![](img/c9580d3f3ac152dc871793ddd73de82b_1.png)

在添加外部数据库驱动前，通常需要处理 Spring Boot 默认集成的内存数据库（如 H2）。为了避免冲突，我们需要将其依赖范围设置为仅在测试时使用。

![](img/c9580d3f3ac152dc871793ddd73de82b_2.png)

以下是将 H2 依赖设置为测试范围的示例：

![](img/c9580d3f3ac152dc871793ddd73de82b_3.png)

```xml
<dependency>
    <groupId>com.h2database</groupId>
    <artifactId>h2</artifactId>
    <scope>test</scope>
</dependency>
```

## 第三步：安装并准备数据库

在代码配置之前，请确保你已经在本地或远程服务器上安装并运行了目标数据库（例如 MySQL），并且创建了相应的数据库和用户。

## 第四步：配置数据库连接

配置数据库连接信息是连接的关键。在 Spring Boot 中，我们通常在 `application.properties` 或 `application.yml` 配置文件中进行设置。

以下是在 `application.properties` 中配置 MySQL 连接的示例：

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/your_database_name
spring.datasource.username=your_username
spring.datasource.password=your_password
spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver
```

![](img/c9580d3f3ac152dc871793ddd73de82b_5.png)

## 第五步：使用注解操作数据

![](img/c9580d3f3ac152dc871793ddd73de82b_6.png)

完成依赖和配置后，就可以在代码中使用 Spring Data JPA 或 MyBatis 等框架的注解来定义实体、创建仓库接口，从而进行数据库操作。

![](img/c9580d3f3ac152dc871793ddd73de82b_7.png)

例如，使用 JPA 定义一个实体类：

![](img/c9580d3f3ac152dc871793ddd73de82b_8.png)

```java
import javax.persistence.*;

![](img/c9580d3f3ac152dc871793ddd73de82b_9.png)

@Entity
@Table(name = "user")
public class User {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String name;
    // 省略 getter 和 setter
}
```

![](img/c9580d3f3ac152dc871793ddd73de82b_11.png)

## 总结

本节课我们一起学习了在 Spring Boot 中连接外部数据库的完整流程。我们首先介绍了通用的三步法：**添加依赖**、**进行配置**、**使用注解**。然后，我们以 MySQL 为例，具体演示了如何添加驱动、排除冲突的 H2 依赖、安装数据库、在配置文件中设置连接信息，并最终通过注解来操作数据。掌握这个流程，你就能轻松应对各种外部数据库的连接需求。