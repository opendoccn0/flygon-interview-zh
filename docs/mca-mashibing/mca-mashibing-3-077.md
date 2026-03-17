# 077：SpringMVC_RESTFUL风格 🚀

![](img/5e7ce0de7480aca185370a8bfc5827d9_1.png)

![](img/5e7ce0de7480aca185370a8bfc5827d9_2.png)

## 概述
在本节课中，我们将要学习SpringMVC对RESTFUL风格的支持。我们将了解RESTFUL风格的基本概念，并通过实例演示如何利用HTTP协议的不同请求方式（GET、POST、PUT、DELETE）来实现表述性状态转移。

---

## RESTFUL风格简介 🔍
上一节我们介绍了`@PathVariable`注解的作用。普通的URL格式通常包含路径、文件扩展名（如.jsp）以及可能携带的参数（如`?key=value`）。而RESTFUL风格的URL则采用不同的格式。

RESTFUL风格是一种软件架构风格，由Roy Fielding在其2000年的博士论文中提出。REST（Representational State Transfer）即“表述性状态转移”，它是一组架构约束条件和原则。满足这些约束和条件的应用程序或设计就是RESTful的。

值得注意的是，REST本身**不是一种标准**，而是一组设计约束和原则。它通常基于HTTP协议实现，利用HTTP的特性来支持其风格。简单来说，它是一种设计风格，而非技术标准。

“表述性状态转移”这个概念初看可能不易理解。我们通过HTTP协议来举例说明。在HTTP协议中，可以通过不同的“表述性状态”（即请求方式）来表示不同的操作含义。

![](img/5e7ce0de7480aca185370a8bfc5827d9_4.png)

![](img/5e7ce0de7480aca185370a8bfc5827d9_6.png)

## HTTP协议中的操作方式 ⚙️
在HTTP协议中，有四个表示操作方式的动词，对应四种基本操作：
*   **GET**：通常用于**获取**资源。
*   **POST**：通常用于**新建**或**传递**资源。
*   **PUT**：通常用于**更新**资源。
*   **DELETE**：通常用于**删除**资源。

这四种状态实际上对应了HTTP协议中的四种请求方式，其中GET和POST我们已经很熟悉了。

![](img/5e7ce0de7480aca185370a8bfc5827d9_8.png)

举个例子，假设我们请求的URL同样是 `/user/1`：
*   如果用 **GET** 方式请求，含义可以理解为 **获取** ID为1的用户资源。
*   如果用 **DELETE** 方式请求，含义可以理解为 **删除** ID为1的用户资源。
*   如果用 **PUT** 方式请求，含义可以理解为 **更新** ID为1的用户资源。
*   如果用 **POST** 方式请求，含义可以理解为 **增加** 一个用户资源（ID可能由系统生成）。

我们发现，请求的URL是一致的，但随着请求方式（状态）的变化，URL所对应的操作和资源状态也发生了转移。这就是“表述性状态转移”的一个简单理解。

![](img/5e7ce0de7480aca185370a8bfc5827d9_10.png)

![](img/5e7ce0de7480aca185370a8bfc5827d9_12.png)

简而言之，就是**通过同一个URL，配合不同的HTTP请求方式，来执行不同的操作**。接下来，我们就来实现这个功能。

---

## 实现GET与POST请求映射 🛠️
我们将通过在访问同一个URL时，使用不同的HTTP请求方式，来映射到不同的控制器处理方法上。首先，我们用最简单的GET和POST请求进行测试。

![](img/5e7ce0de7480aca185370a8bfc5827d9_14.png)

![](img/5e7ce0de7480aca185370a8bfc5827d9_16.png)

我们创建一个新的控制器类来演示：

![](img/5e7ce0de7480aca185370a8bfc5827d9_18.png)

```java
@Controller
@RequestMapping("/testRest")
public class RestfulTestController {

    // 处理GET请求
    @RequestMapping(value = "/{id}", method = RequestMethod.GET)
    public String testGet(@PathVariable("id") String id) {
        System.out.println("testGet: id=" + id);
        return "success"; // 返回视图名，会跳转到 /WEB-INF/views/success.jsp
    }

    // 处理POST请求
    @RequestMapping(value = "/{id}", method = RequestMethod.POST)
    public String testPost(@PathVariable("id") String id) {
        System.out.println("testPost: id=" + id);
        return "success";
    }
}
```

在`index.jsp`或一个新的测试页面（如`testPage.jsp`）中，我们创建两个表单来分别发起GET和POST请求：

![](img/5e7ce0de7480aca185370a8bfc5827d9_20.png)

```html
<%-- GET请求表单 --%>
<form action="testRest/1" method="get">
    <input type="submit" value="GET方式提交请求"/>
</form>

<%-- POST请求表单 --%>
<form action="testRest/1" method="post">
    <input type="submit" value="POST方式提交请求"/>
</form>
```

启动项目并测试：
*   点击“GET方式提交请求”，后台会打印 `testGet: id=1`，并跳转到success页面。
*   点击“POST方式提交请求”，后台会打印 `testPost: id=1`，并跳转到success页面。

可以看到，**相同的URL（`testRest/1`），因为请求方式（GET/POST）不同，被映射到了不同的控制器方法上**，实现了状态的转移。

---

![](img/5e7ce0de7480aca185370a8bfc5827d9_22.png)

![](img/5e7ce0de7480aca185370a8bfc5827d9_24.png)

![](img/5e7ce0de7480aca185370a8bfc5827d9_26.png)

## 实现PUT与DELETE请求映射 🔧
HTTP协议不仅支持GET和POST，还支持PUT和DELETE请求。但在标准的HTML表单中，`method`属性只支持`get`和`post`两种值。

![](img/5e7ce0de7480aca185370a8bfc5827d9_28.png)

为了在表单中提交PUT或DELETE请求，我们需要使用一个技巧：**在POST请求中携带一个特殊的参数**。

以下是提交PUT和DELETE请求的表单写法：

```html
<%-- 提交PUT请求的表单 --%>
<form action="testRest/1" method="post">
    <input type="hidden" name="_method" value="PUT"/>
    <input type="submit" value="PUT方式提交请求"/>
</form>

<%-- 提交DELETE请求的表单 --%>
<form action="testRest/1" method="post">
    <input type="hidden" name="_method" value="DELETE"/>
    <input type="submit" value="DELETE方式提交请求"/>
</form>
```

关键点在于添加了一个隐藏域`<input type="hidden" name="_method" value="PUT/DELETE"/>`。表单的`method`属性仍然是`post`，但通过`_method`参数指明了真实的请求意图。

![](img/5e7ce0de7480aca185370a8bfc5827d9_30.png)

接下来，在控制器中添加对应的方法：

```java
// 处理PUT请求
@RequestMapping(value = "/{id}", method = RequestMethod.PUT)
public String testPut(@PathVariable("id") String id) {
    System.out.println("testPut: id=" + id);
    return "success";
}

![](img/5e7ce0de7480aca185370a8bfc5827d9_32.png)

// 处理DELETE请求
@RequestMapping(value = "/{id}", method = RequestMethod.DELETE)
public String testDelete(@PathVariable("id") String id) {
    System.out.println("testDelete: id=" + id);
    return "success";
}
```

![](img/5e7ce0de7480aca185370a8bfc5827d9_34.png)

![](img/5e7ce0de7480aca185370a8bfc5827d9_36.png)

然而，仅仅这样还不够。SpringMVC需要一个过滤器来识别`_method`参数，并将POST请求“转换”为PUT或DELETE请求。

---

![](img/5e7ce0de7480aca185370a8bfc5827d9_38.png)

## 配置HiddenHttpMethodFilter过滤器 ⚙️
我们需要在`web.xml`中配置一个名为`HiddenHttpMethodFilter`的过滤器。

![](img/5e7ce0de7480aca185370a8bfc5827d9_40.png)

```xml
<!-- 配置HiddenHttpMethodFilter， 将POST请求转换为PUT/DELETE请求 -->
<filter>
    <filter-name>hiddenHttpMethodFilter</filter-name>
    <filter-class>org.springframework.web.filter.HiddenHttpMethodFilter</filter-class>
</filter>
<filter-mapping>
    <filter-name>hiddenHttpMethodFilter</filter-name>
    <url-pattern>/*</url-pattern>
</filter-mapping>
```

![](img/5e7ce0de7480aca185370a8bfc5827d9_42.png)

这个过滤器的工作原理是：
1.  拦截所有请求。
2.  判断当前请求是否为POST请求。
3.  如果是POST请求，则获取请求参数中名为`_method`的值。
4.  如果`_method`值为`PUT`，则将请求内部标记为PUT请求。
5.  如果`_method`值为`DELETE`，则将请求内部标记为DELETE请求。
6.  如果`_method`值为空或不是PUT/DELETE，则保持为POST请求。

![](img/5e7ce0de7480aca185370a8bfc5827d9_44.png)

**注意**：为了使PUT和DELETE请求测试更顺畅，避免可能的视图解析问题，建议将控制器注解`@Controller`改为`@RestController`，或者在处理方法的`@RequestMapping`注解中添加`produces = "text/plain;charset=UTF-8"`。这样方法返回的字符串会直接作为响应体内容返回给浏览器，而不是作为视图名称进行跳转。本例中为了演示清晰，采用了直接返回字符串信息的方式。

配置好过滤器并修改控制器后，再次测试：
*   点击“PUT方式提交请求”，后台会打印 `testPut: id=1`。
*   点击“DELETE方式提交请求”，后台会打印 `testDelete: id=1`。

![](img/5e7ce0de7480aca185370a8bfc5827d9_46.png)

至此，我们成功演示了**通过同一个URL `/testRest/1`，使用GET、POST、PUT、DELETE四种不同的HTTP请求方式，映射到四个不同的控制器处理方法**，完整展现了RESTFUL风格中“表述性状态转移”的效果。

---

## 总结 📚
本节课我们一起学习了SpringMVC对RESTFUL风格的支持。

1.  **理解了RESTFUL风格**：它是一种架构风格，核心思想是通过URL定位资源，通过HTTP动词（GET, POST, PUT, DELETE）描述操作，实现表述性状态转移。
2.  **实现了请求映射**：我们创建了控制器，利用`@RequestMapping`的`method`属性，将同一个URL路径的不同HTTP请求方式映射到不同的处理方法上。
3.  **处理了PUT/DELETE请求**：我们学习了在HTML表单中通过隐藏域`_method`参数来模拟PUT和DELETE请求，并在`web.xml`中配置了`HiddenHttpMethodFilter`过滤器来支持这种转换。

![](img/5e7ce0de7480aca185370a8bfc5827d9_48.png)

在实际开发中，这种风格的URL常用于简化API设计，使接口意图更加清晰。需要注意的是，对于传递大量数据的场景，GET请求（参数在URL中）可能不够安全或便捷，通常会选择POST、PUT等请求体携带数据的方式。

![](img/5e7ce0de7480aca185370a8bfc5827d9_50.png)

本节内容作为对RESTFUL风格在SpringMVC中应用的初步了解，重点在于掌握如何通过配置和注解来支持这种风格。