# 074：控制请求方式 🔧

![](img/32d329d8fce328935f7217405052646e_1.png)

![](img/32d329d8fce328935f7217405052646e_3.png)

在本节课中，我们将要学习 `@RequestMapping` 注解的细节，特别是如何用它来控制允许的HTTP请求方式（如GET或POST）。我们将通过简单的例子，让你理解如何精确地定义处理请求的规则。

---

## 路径斜线的使用

![](img/32d329d8fce328935f7217405052646e_5.png)

![](img/32d329d8fce328935f7217405052646e_7.png)

上一节我们介绍了 `@RequestMapping` 注解的基本用法。本节中我们来看看注解中路径的写法细节。

![](img/32d329d8fce328935f7217405052646e_9.png)

`@RequestMapping` 注解用于在控制器类或方法上指定处理请求的映射路径。在Spring 4及以后版本中，路径前的斜线（`/`）加或不加都可以，没有功能上的差别。

例如，以下两种写法是等效的：
```java
@RequestMapping("/myPath")
@RequestMapping("myPath")
```
你可以根据自己的编码习惯来决定是否添加开头的斜线。

---

## 控制请求方式

了解了路径的基本写法后，我们来看看 `@RequestMapping` 注解更强大的功能：控制请求方式。

`@RequestMapping` 注解有一个 `method` 属性，用于指定处理单元允许的HTTP请求方式（如 `RequestMethod.GET` 或 `RequestMethod.POST`）。这是一个枚举类型的数组，意味着你可以指定多种允许的方式。

以下是 `@RequestMapping` 注解中 `method` 属性的用法示例：
```java
@RequestMapping(value = "/testRequest", method = {RequestMethod.GET, RequestMethod.POST})
```
这段代码表示，`/testRequest` 这个路径同时允许通过 **GET** 和 **POST** 方式访问。

---

## 实践：创建测试控制器

![](img/32d329d8fce328935f7217405052646e_11.png)

理论需要实践来验证。接下来，我们创建一个简单的控制器方法来测试请求方式的控制。

1.  首先，在控制器中添加一个处理单元：
    ```java
    @RequestMapping(value = "/testRequest", method = {RequestMethod.GET, RequestMethod.POST})
    public String testRequest() {
        System.out.println("测试请求");
        return "success";
    }
    ```

2.  然后，在 `index.jsp` 页面中创建一个表单来测试不同的提交方式：
    ```html
    <form action="testRequest" method="get">
        <input type="submit" value="测试提交">
    </form>
    ```
    当表单的 `method` 属性设置为 `get` 时，点击提交按钮将以GET方式请求 `/testRequest`。

---

## 测试与结果分析

![](img/32d329d8fce328935f7217405052646e_13.png)

现在，让我们部署项目并测试不同配置下的行为。

![](img/32d329d8fce328935f7217405052646e_15.png)

*   **允许GET和POST**：当控制器方法的 `method` 属性同时包含 `GET` 和 `POST` 时，无论使用GET还是POST方式提交表单，请求都能成功处理。
*   **仅允许GET**：如果将 `method` 属性修改为只包含 `RequestMethod.GET`，那么：
    *   使用GET方式提交表单，请求成功。
    *   使用POST方式提交表单，服务器会返回 **405 (Method Not Allowed)** 错误，提示不支持POST请求。

通过这个属性，你可以精确地控制每个处理单元应对何种类型的HTTP请求，从而增强应用的安全性和规范性。

![](img/32d329d8fce328935f7217405052646e_17.png)

---

![](img/32d329d8fce328935f7217405052646e_19.png)

## 总结

![](img/32d329d8fce328935f7217405052646e_21.png)

本节课中我们一起学习了 `@RequestMapping` 注解的两个重要细节：
1.  映射路径开头的斜线是可选的，不影响功能。
2.  使用 `method` 属性可以控制处理单元允许的HTTP请求方式（如GET、POST），这是实现RESTful风格API或进行请求过滤的基础。

![](img/32d329d8fce328935f7217405052646e_23.png)

![](img/32d329d8fce328935f7217405052646e_24.png)

掌握这些细节，能帮助你更精准地定义Spring MVC中的请求映射规则。