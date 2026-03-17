# 064：Thymeleaf模板引擎 🚀

![](img/01f79b5568324754f3b770d706b711e5_0.png)

在本节课中，我们将要学习Spring Boot中一个非常重要的模板引擎——Thymeleaf。模板引擎能够将后端的数据动态地渲染到HTML页面中，是Web开发的核心技术之一。我们将从基本概念开始，逐步学习如何在Spring Boot项目中集成和使用Thymeleaf。

## 概述

在Web开发中，除了提供RESTful API服务，我们经常需要服务动态的HTML内容。Spring MVC支持多种模板技术，包括Thymeleaf、FreeMarker和JSP。其中，Thymeleaf因其语法自然、功能强大且与现代Spring Boot应用（尤其是内嵌Servlet容器）兼容性更好，成为当前最推荐使用的模板引擎。本节课我们将重点学习Thymeleaf的核心语法和基本用法。

---

## 5.1：Thymeleaf简介与引入

上一节我们介绍了Spring Boot Web开发的基础知识。本节中，我们来看看如何引入和使用Thymeleaf模板引擎。

Spring Boot官方文档明确指出，应尽量避免使用JSP，特别是在使用内嵌Servlet容器（如Tomcat）时，JSP存在一些已知限制。Thymeleaf和FreeMarker是更好的选择。

要在Spring Boot项目中使用Thymeleaf，首先需要在`pom.xml`文件中引入对应的依赖。

![](img/01f79b5568324754f3b770d706b711e5_2.png)

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-thymeleaf</artifactId>
</dependency>
```

![](img/01f79b5568324754f3b770d706b711e5_4.png)

引入此依赖后，Spring Boot会自动进行Thymeleaf的配置。默认的模板文件位置是`src/main/resources/templates/`，文件后缀为`.html`。这些配置信息可以在`ThymeleafProperties`类中查看。

---

## 5.2：第一个Thymeleaf示例

引入依赖后，我们来创建一个简单的示例，看看Thymeleaf如何工作。

首先，我们需要一个Controller来处理请求并向模板传递数据。

![](img/01f79b5568324754f3b770d706b711e5_6.png)

```java
@Controller
public class MyController {
    @RequestMapping("/hello")
    public String hello(Model model) {
        model.addAttribute("msg", "Hello, Spring Boot with Thymeleaf!");
        return "hello"; // 返回视图名称，对应 templates/hello.html
    }
}
```

![](img/01f79b5568324754f3b770d706b711e5_8.png)

接下来，在`src/main/resources/templates/`目录下创建对应的HTML模板文件`hello.html`。为了让Thymeleaf引擎识别并处理这个文件，需要在HTML标签中引入Thymeleaf的命名空间。

![](img/01f79b5568324754f3b770d706b711e5_10.png)

```html
<!DOCTYPE html>
<html xmlns:th="http://www.thymeleaf.org">
<head>
    <title>Hello Page</title>
</head>
<body>
    <p>消息为：<span th:text="${msg}"></span></p>
</body>
</html>
```

![](img/01f79b5568324754f3b770d706b711e5_12.png)

启动应用并访问`/hello`路径，页面上将显示“消息为：Hello, Spring Boot with Thymeleaf!”。这演示了Thymeleaf最基本的数据渲染功能：使用`th:text`属性将后端`Model`中的`msg`变量值插入到HTML元素中。

![](img/01f79b5568324754f3b770d706b711e5_14.png)

---

![](img/01f79b5568324754f3b770d706b711e5_16.png)

![](img/01f79b5568324754f3b770d706b711e5_18.png)

## 5.3：Thymeleaf标准表达式语法

上一节我们看到了如何使用变量表达式`${...}`。Thymeleaf提供了丰富的表达式语法，用于处理各种场景。

![](img/01f79b5568324754f3b770d706b711e5_20.png)

以下是Thymeleaf支持的主要表达式类型：

*   **变量表达式**：`${...}`，用于获取变量值，是**最常用**的表达式。
*   **选择变量表达式**：`*{...}`，通常在选定对象（通过`th:object`绑定）后使用，用于获取该对象的属性。
*   **消息表达式**：`#{...}`，用于国际化（i18n）消息的获取。
*   **链接URL表达式**：`@{...}`，用于构建URL。
*   **片段表达式**：`~{...}`，用于引入模板片段。

![](img/01f79b5568324754f3b770d706b711e5_22.png)

除了表达式，Thymeleaf还提供了许多属性标签来增强HTML的功能。

![](img/01f79b5568324754f3b770d706b711e5_24.png)

以下是Thymeleaf中一些常用的属性标签：

![](img/01f79b5568324754f3b770d706b711e5_26.png)

*   `th:text`：设置标签的文本内容。
*   `th:value`：设置表单元素的值。
*   `th:each`：进行循环迭代。
*   `th:if` / `th:unless`：进行条件判断。
*   `th:insert` / `th:replace`：插入或替换代码片段。
*   `th:object`：声明一个表单绑定对象。
*   `th:attr`：动态设置一个或多个属性。

---

![](img/01f79b5568324754f3b770d706b711e5_28.png)

## 5.4：Thymeleaf进阶使用示例

![](img/01f79b5568324754f3b770d706b711e5_30.png)

![](img/01f79b5568324754f3b770d706b711e5_32.png)

了解了核心语法后，我们通过一个更复杂的例子来演示循环、条件判断和对象属性的访问。

![](img/01f79b5568324754f3b770d706b711e5_34.png)

首先，定义一个简单的`Person`类。

![](img/01f79b5568324754f3b770d706b711e5_36.png)

```java
public class Person {
    private String name;
    private int age;
    // 构造器、getter/setter、toString方法省略
}
```

![](img/01f79b5568324754f3b770d706b711e5_38.png)

![](img/01f79b5568324754f3b770d706b711e5_39.png)

在Controller中，我们向模板传递一个对象和一个列表。

![](img/01f79b5568324754f3b770d706b711e5_41.png)

```java
@Controller
public class DemoController {
    @RequestMapping("/demo")
    public String demo(Model model, HttpSession session) {
        // 传递一个对象
        Person person = new Person("张三", 25);
        model.addAttribute("person", person);

        // 传递一个列表
        List<Person> people = Arrays.asList(
            new Person("李四", 30),
            new Person("王五", 28)
        );
        model.addAttribute("people", people);

        // 向session中存值
        session.setAttribute("site", "example.com");
        return "demo";
    }
}
```

![](img/01f79b5568324754f3b770d706b711e5_43.png)

对应的`demo.html`模板文件可以这样编写：

```html
<!DOCTYPE html>
<html xmlns:th="http://www.thymeleaf.org">
<body>
    <!-- 访问对象属性 -->
    <p>姓名：<span th:text="${person.name}"></span></p>
    <p>年龄：<span th:text="${person.age}"></span></p>

    <!-- 使用 th:object 和 *{} 表达式 -->
    <div th:object="${person}">
        <p>姓名（使用*{}）：<span th:text="*{name}"></span></p>
    </div>

    <!-- 循环遍历列表 -->
    <ul>
        <li th:each="p : ${people}" th:text="${p.name + ' - ' + p.age}"></li>
    </ul>

    <!-- 条件判断 -->
    <p th:if="${not #lists.isEmpty(people)}">人员列表不为空。</p>

    <!-- 访问session中的属性 -->
    <p>站点：<span th:text="${session.site}"></span></p>

    <!-- 使用内置工具方法（如#strings） -->
    <p th:text="${#strings.toUpperCase(person.name)}"></p>
</body>
</html>
```

这个示例展示了：
1.  如何使用`${}`访问对象属性和集合。
2.  如何使用`th:object`和`*{}`简化对象属性访问。
3.  如何使用`th:each`进行循环迭代。
4.  如何使用`th:if`进行条件判断。
5.  如何访问`session`等内置对象中的属性。
6.  如何使用Thymeleaf内置的工具对象（如`#strings`, `#lists`）进行常见操作。

---

## 总结

本节课中我们一起学习了Spring Boot中Thymeleaf模板引擎的核心知识。我们从引入Thymeleaf依赖开始，创建了第一个简单的数据渲染示例。然后，我们深入探讨了Thymeleaf的标准表达式语法和常用属性标签，最后通过一个综合示例演示了对象访问、循环、条件判断等高级用法。

![](img/01f79b5568324754f3b770d706b711e5_45.png)

Thymeleaf的语法直观且强大，能够很好地与HTML结合，使得前后端协作更加顺畅。掌握Thymeleaf是进行Spring Boot传统Web应用开发的关键一步。建议课后根据提供的示例代码进行练习，并查阅[Thymeleaf官方文档](https://www.thymeleaf.org/doc/tutorials/3.0/usingthymeleaf.html)或相关中文教程以深入了解其全部功能。