# 076：@PathVariable注解与REST风格支持

在本节课中，我们将要学习Spring MVC中的`@PathVariable`注解，并了解REST风格的URL设计。我们将探讨如何从URL路径中提取数据，以及这种设计风格与传统参数传递方式的区别。

## 概述

![](img/0d76588a192dd6140f3a4c3ba77a1c08_1.png)

![](img/0d76588a192dd6140f3a4c3ba77a1c08_3.png)

传统上，我们通过URL后附加`?key=value`形式的查询参数来传递数据。然而，REST风格提倡将参数作为URL路径的一部分，例如`/user/10/root`。Spring MVC的`@PathVariable`注解正是用于处理这种风格的URL，它能将URL路径中的特定段映射到控制器方法的参数上。

![](img/0d76588a192dd6140f3a4c3ba77a1c08_5.png)

![](img/0d76588a192dd6140f3a4c3ba77a1c08_7.png)

![](img/0d76588a192dd6140f3a4c3ba77a1c08_9.png)

上一节我们介绍了基本的请求映射，本节中我们来看看如何通过URL路径本身来传递参数。

![](img/0d76588a192dd6140f3a4c3ba77a1c08_11.png)

![](img/0d76588a192dd6140f3a4c3ba77a1c08_13.png)

![](img/0d76588a192dd6140f3a4c3ba77a1c08_15.png)

## @PathVariable注解的作用

![](img/0d76588a192dd6140f3a4c3ba77a1c08_17.png)

![](img/0d76588a192dd6140f3a4c3ba77a1c08_19.png)

`@PathVariable`注解用于将URL模板中的变量绑定到控制器处理方法的参数上。其核心作用是实现RESTful风格的参数传递。

![](img/0d76588a192dd6140f3a4c3ba77a1c08_21.png)

![](img/0d76588a192dd6140f3a4c3ba77a1c08_23.png)

**核心公式**：
```
URL 模板: /资源/{参数1}/{参数2}
处理方法: public String method(@PathVariable("参数1") Type var1, @PathVariable("参数2") Type var2)
```

## 实践：创建控制器与方法

![](img/0d76588a192dd6140f3a4c3ba77a1c08_25.png)

我们来创建一个新的控制器，演示`@PathVariable`的用法。

![](img/0d76588a192dd6140f3a4c3ba77a1c08_27.png)

**代码示例**：
```java
@Controller
public class PathController {

    @RequestMapping("/testPathVariable/{id}/{username}")
    public String testPathVariable(@PathVariable("id") String id,
                                   @PathVariable("username") String username) {
        System.out.println("id:" + id);
        System.out.println("username:" + username);
        return "success";
    }
}
```

![](img/0d76588a192dd6140f3a4c3ba77a1c08_29.png)

以下是代码关键点的解释：
*   `@RequestMapping("/testPathVariable/{id}/{username}")`：定义了一个URL模板，其中`{id}`和`{username}`是占位符。
*   `@PathVariable("id") String id`：将URL中`{id}`位置的值绑定到参数`id`上。
*   方法体内打印接收到的参数值。

## 测试与验证

![](img/0d76588a192dd6140f3a4c3ba77a1c08_31.png)

部署项目后，在浏览器中访问URL：`http://localhost:8080/你的项目名/testPathVariable/10/root`。

![](img/0d76588a192dd6140f3a4c3ba77a1c08_33.png)

观察控制台输出，可以看到成功打印出：
```
id:10
username:root
```
这证明`@PathVariable`注解成功地从URL路径中提取了数据并赋值给了方法参数。

![](img/0d76588a192dd6140f3a4c3ba77a1c08_35.png)

![](img/0d76588a192dd6140f3a4c3ba77a1c08_37.png)

## 进阶特性：类型转换

`@PathVariable`注解支持自动类型转换。例如，如果ID是数字，我们可以直接使用`Integer`或`int`类型来接收。

**代码示例**：
```java
@RequestMapping("/testPathVariable/{id}/{username}")
public String testPathVariable(@PathVariable("id") Integer id, // 使用Integer类型
                               @PathVariable("username") String username) {
    // ... 方法体
}
```
即使URL路径中的`10`是字符串形式，Spring MVC也会自动将其转换为`Integer`类型。这是一个非常方便的特性。

![](img/0d76588a192dd6140f3a4c3ba77a1c08_39.png)

## 理解REST风格

![](img/0d76588a192dd6140f3a4c3ba77a1c08_41.png)

REST（Representational State Transfer）是一种软件架构风格，它强调利用HTTP协议的特性来设计Web服务接口。

以下是REST风格的核心原则：
*   **资源导向**：URL应该指向资源（名词），而不是操作（动词）。例如，`/users`代表用户资源集合。
*   **统一接口**：使用标准的HTTP方法（GET, POST, PUT, DELETE）来对资源进行操作。
*   **无状态**：每次请求都应包含处理该请求所需的全部信息。
*   **可缓存**：响应应明确标识是否可缓存。
*   **分层系统**：客户端无需了解是否直接连接到最终服务器。

## HTTP方法与REST操作对照

在RESTful设计中，通常使用以下HTTP方法来对应资源的增删改查（CRUD）操作：

*   **GET**：用于**获取**资源。例如，`GET /users/10` 获取ID为10的用户信息。
*   **POST**：用于**创建**新资源。例如，`POST /users` 创建一个新用户。
*   **PUT**：用于**更新**整个资源。例如，`PUT /users/10` 更新ID为10的用户的所有信息。
*   **DELETE**：用于**删除**资源。例如，`DELETE /users/10` 删除ID为10的用户。
*   **PATCH**：用于**部分更新**资源。

这种设计使得API意图清晰，仅通过观察URL和HTTP方法就能理解其功能。

## 总结

本节课中我们一起学习了Spring MVC中`@PathVariable`注解的用法以及REST风格的基础知识。

我们掌握了：
1.  **`@PathVariable`注解**：用于绑定URL路径中的变量到方法参数，是实现RESTful参数传递的关键。
2.  **REST风格URL**：提倡将参数作为路径的一部分（如`/user/10`），而非查询字符串（如`/user?id=10`），使URL更具可读性和资源导向性。
3.  **自动类型转换**：`@PathVariable`能够自动将路径中的字符串值转换为方法参数定义的类型（如`String`转`Integer`）。
4.  **RESTful设计原则**：了解了资源导向、统一接口（HTTP方法）等核心概念。

![](img/0d76588a192dd6140f3a4c3ba77a1c08_43.png)

![](img/0d76588a192dd6140f3a4c3ba77a1c08_45.png)

通过`@PathVariable`，我们可以构建出更符合现代Web开发规范的、清晰易懂的API接口。