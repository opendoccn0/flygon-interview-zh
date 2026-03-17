# 082：Thymeleaf模板引擎 🚀

![](img/b994f334aa092f5cd8f9d4fa8d844c8f_0.png)

在本节课中，我们将学习Spring Boot中一个非常重要的组件——Thymeleaf模板引擎。模板引擎能够将后端数据动态渲染到HTML页面中，是实现前后端数据交互的关键技术。我们将从基本概念入手，逐步学习其配置和使用方法。

## 概述

模板引擎在Web开发中扮演着至关重要的角色。它允许我们在HTML页面中嵌入动态数据，从而实现页面的动态渲染。Spring Boot官方推荐使用Thymeleaf或FreeMarker等模板引擎，并建议避免使用传统的JSP技术。

## 为什么选择Thymeleaf？🤔

在早期的Web开发中，我们使用静态HTML页面。随着技术发展，引入了JSP（Java Server Pages）技术，它允许在页面中嵌入Java代码，实现数据的动态显示。然而，JSP在使用嵌入式Servlet容器（如Tomcat）时存在一些限制，并且目前在企业开发中已较少使用。

Spring Boot官方提供了多种模板引擎的支持，包括Thymeleaf、FreeMarker和Groovy Templates。目前，Thymeleaf是使用最为广泛的一种。它允许直接在HTML页面中嵌入表达式，后端查询到的数据可以自动替换这些表达式，从而动态生成页面内容。

其核心工作原理可以概括为：**模板 + 数据 = 输出页面**。例如，一个包含表达式 `${user.name}` 的模板，在接收到数据 `{user: {name: “张三”}}` 后，会渲染输出“张三”。

## 开始使用Thymeleaf

上一节我们介绍了Thymeleaf的基本概念和优势，本节中我们来看看如何在Spring Boot项目中集成和使用它。

### 第一步：引入依赖

要在Spring Boot项目中使用Thymeleaf，首先需要在项目的 `pom.xml` 文件中添加对应的起步依赖。

![](img/b994f334aa092f5cd8f9d4fa8d844c8f_2.png)

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-thymeleaf</artifactId>
</dependency>
```

![](img/b994f334aa092f5cd8f9d4fa8d844c8f_4.png)

引入此依赖后，Spring Boot会自动进行Thymeleaf的配置。默认的模板文件位置是 `classpath:/templates/`，文件后缀为 `.html`。

### 第二步：编写控制器（Controller）

数据通常由后端的控制器准备并传递给前端页面。以下是一个简单的控制器示例：

```java
@Controller
public class MyController {
    @RequestMapping("/hello")
    public String hello(Model model) {
        // 向模型中添加数据，键为"msg"，值为"Hello, Boot"
        model.addAttribute("msg", "Hello, Boot");
        // 返回视图名称，对应 templates/hello.html
        return "hello";
    }
}
```

### 第三步：创建Thymeleaf模板页面

在 `resources/templates` 目录下创建 `hello.html` 文件。要让HTML页面支持Thymeleaf语法，需要在 `<html>` 标签中引入Thymeleaf的命名空间。

![](img/b994f334aa092f5cd8f9d4fa8d844c8f_6.png)

```html
<!DOCTYPE html>
<html lang="en" xmlns:th="http://www.thymeleaf.org">
<head>
    <meta charset="UTF-8">
    <title>Thymeleaf Demo</title>
</head>
<body>
    <!-- 使用 th:text 属性将模型中的 "msg" 值渲染到p标签内 -->
    <p th:text="${msg}">这里会被替换</p>
</body>
</html>
```

启动应用并访问 `/hello` 路径，页面上将显示“Hello, Boot”。这完成了数据从后端到前端页面的最基本传递。

![](img/b994f334aa092f5cd8f9d4fa8d844c8f_8.png)

## Thymeleaf标准语法与常用属性 🛠️

![](img/b994f334aa092f5cd8f9d4fa8d844c8f_10.png)

掌握了基本使用后，本节我们来深入学习Thymeleaf的核心语法和常用标签属性。Thymeleaf的表达式功能强大，可以处理变量、消息、链接等。

![](img/b994f334aa092f5cd8f9d4fa8d844c8f_12.png)

### 标准表达式语法

![](img/b994f334aa092f5cd8f9d4fa8d844c8f_14.png)

Thymeleaf提供了多种表达式类型，用于在模板中访问和操作数据：

![](img/b994f334aa092f5cd8f9d4fa8d844c8f_16.png)

*   **变量表达式**：`${...}`，用于访问模型中的属性。
*   **选择变量表达式**：`*{...}`，通常在选定对象后使用，简化其属性的访问。
*   **消息表达式**：`#{...}`，用于国际化（i18n）消息。
*   **链接URL表达式**：`@{...}`，用于构建URL。
*   **片段表达式**：`~{...}`，用于包含模板片段。

![](img/b994f334aa092f5cd8f9d4fa8d844c8f_18.png)

### 常用Thymeleaf属性

![](img/b994f334aa092f5cd8f9d4fa8d844c8f_20.png)

以下是Thymeleaf中一些最常用的属性，它们都以 `th:` 为前缀：

*   `th:text`：设置标签的文本内容。
*   `th:value`：设置表单元素的value值。
*   `th:each`：循环遍历集合或数组。
*   `th:if` / `th:unless`：条件判断。
*   `th:object`：声明一个表单绑定对象。
*   `th:insert` / `th:replace`：插入或替换代码片段。
*   `th:href`：设置链接地址。

### 综合示例：展示列表与条件判断

![](img/b994f334aa092f5cd8f9d4fa8d844c8f_22.png)

让我们通过一个更复杂的例子来巩固所学。假设我们要展示一个人员列表，并做简单判断。

**1. 准备数据（Controller）**

![](img/b994f334aa092f5cd8f9d4fa8d844c8f_24.png)

```java
@Controller
public class PersonController {
    @RequestMapping("/list")
    public String list(Model model) {
        List<Person> personList = new ArrayList<>();
        personList.add(new Person("张三", 25));
        personList.add(new Person("李四", 30));
        model.addAttribute("persons", personList);
        model.addAttribute("admin", true);
        return "list";
    }
}
// 简单的Person类
class Person {
    private String name;
    private int age;
    // 构造方法、getter、setter省略...
}
```

![](img/b994f334aa092f5cd8f9d4fa8d844c8f_26.png)

**2. 编写模板页面（list.html）**

```html
<!DOCTYPE html>
<html lang="en" xmlns:th="http://www.thymeleaf.org">
<body>
    <!-- 条件判断：如果是管理员则显示提示 -->
    <div th:if="${admin}">
        <p>您拥有管理员权限。</p>
    </div>
    <!-- 循环遍历人员列表 -->
    <ul>
        <li th:each="person : ${persons}">
            <!-- 使用选择表达式 *{}，其作用域为当前循环对象 person -->
            <div th:object="${person}">
                姓名：<span th:text="*{name}"></span>,
                年龄：<span th:text="*{age}"></span>
            </div>
        </li>
    </ul>
</body>
</html>
```

访问 `/list` 路径，页面会根据 `admin` 的值决定是否显示管理员提示，并循环输出所有人员的信息。`th:object` 和 `*{}` 的配合使用，使得在循环体内访问对象属性更加简洁。

![](img/b994f334aa092f5cd8f9d4fa8d844c8f_28.png)

![](img/b994f334aa092f5cd8f9d4fa8d844c8f_30.png)

## 访问内置对象与工具方法 🔧

![](img/b994f334aa092f5cd8f9d4fa8d844c8f_32.png)

Thymeleaf不仅可以访问我们手动放入模型的数据，还能直接访问Web应用中的内置对象，并提供了许多实用的工具类方法。

![](img/b994f334aa092f5cd8f9d4fa8d844c8f_34.png)

### 访问内置对象

在表达式里，可以直接使用Web上下文中的一些内置对象，例如：

![](img/b994f334aa092f5cd8f9d4fa8d844c8f_36.png)

![](img/b994f334aa092f5cd8f9d4fa8d844c8f_38.png)

![](img/b994f334aa092f5cd8f9d4fa8d844c8f_40.png)

*   `#session`：访问HttpSession属性。
*   `#request`：访问HttpServletRequest属性。
*   `#servletContext`：访问ServletContext属性。

**示例：在Controller中设置Session**
```java
@RequestMapping("/demo")
public String demo(HttpSession session) {
    session.setAttribute("user", "张三");
    return "demo";
}
```
**在模板中获取Session值**
```html
<p th:text="${#session.getAttribute('user')}">用户</p>
<!-- 或使用简写 -->
<p th:text="${session.user}">用户</p>
```

![](img/b994f334aa092f5cd8f9d4fa8d844c8f_42.png)

### 使用工具类方法

![](img/b994f334aa092f5cd8f9d4fa8d844c8f_44.png)

Thymeleaf内置了一系列工具类，可以方便地在模板中进行字符串处理、日期格式化、集合操作等。

以下是部分常用工具类：

*   `#strings`：字符串工具类（如 `#strings.toUpperCase(str)`）。
*   `#dates`：日期工具类（如 `#dates.format(date, ‘yyyy-MM-dd’)`）。
*   `#lists`：List集合工具类（如 `#lists.isEmpty(list)`）。
*   `#maps`：Map集合工具类。

**示例：使用工具类**
```html
<!-- 判断列表是否为空 -->
<div th:if="${not #lists.isEmpty(persons)}">
    列表不为空。
</div>
<!-- 格式化日期 -->
<p th:text="${#dates.format(now, ‘yyyy年MM月dd日’)}"></p>
```

## 总结与练习建议 📚

本节课中，我们一起学习了Spring Boot中Thymeleaf模板引擎的核心知识：

1.  **Thymeleaf的作用与优势**：它是一款强大的Java模板引擎，用于动态渲染HTML，是替代JSP的现代选择。
2.  **基本集成与使用**：通过添加 `spring-boot-starter-thymeleaf` 依赖，并编写Controller和Thymeleaf语法的HTML页面，即可实现数据传递与渲染。
3.  **核心语法与属性**：重点掌握了 `${}` 变量表达式、`*{}` 选择表达式、以及 `th:text`、`th:each`、`th:if` 等常用属性。
4.  **高级特性**：了解了如何访问Session等内置对象，以及使用内置工具类进行常见操作。

**给初学者的练习建议**：
*   务必动手实践，将课程中的代码示例在自己的项目中运行一遍。
*   尝试修改数据，观察页面变化，理解数据绑定的过程。
*   查阅 [Thymeleaf官方文档](https://www.thymeleaf.org/doc/tutorials/3.0/usingthymeleaf.html) 或其中文翻译版本（如GitBook上的资源），深入学习更多表达式和用法。
*   可以下载并运行Thymeleaf官网提供的“虚拟杂货店”示例项目，它是一个非常好的综合学习案例。

![](img/b994f334aa092f5cd8f9d4fa8d844c8f_46.png)

Thymeleaf的语法直观且易于学习，结合Spring Boot的自动配置，能够极大地提升Web页面开发的效率。掌握它是进行Spring Boot Web开发的重要一步。