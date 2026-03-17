# 078：SpringMVC参数注入引入 🚀

![](img/bc36593f94c5e7a3871d81e6507f3896_1.png)

在本节课中，我们将要学习SpringMVC中一个非常核心的知识点：如何获取请求参数，也称为参数注入。SpringMVC对获取请求参数的方式进行了极好的封装，可以极大地简化我们的开发工作。我们将从传统的“紧耦合”方式入手，然后重点介绍并掌握SpringMVC推荐的“解耦合”参数注入方式。

![](img/bc36593f94c5e7a3871d81e6507f3896_3.png)

## 参数注入的两种方式

在SpringMVC中，获取请求参数主要有两种思路。

上一节我们介绍了课程概述，本节中我们来看看具体的实现方式。

### 紧耦合方式：使用HttpServletRequest对象

这种方式与我们之前在Servlet中获取参数的方式相同，即通过`HttpServletRequest`对象的`getParameter`方法来获取参数。之所以称之为“紧耦合”，是因为我们的代码直接依赖于`javax.servlet`包中的`HttpServletRequest`类。这意味着SpringMVC项目在编码时仍然需要导入或依赖Servlet相关的JAR包，耦合度较高。

以下是使用紧耦合方式获取参数的代码示例：

```java
@RestController
@RequestMapping("/test")
public class TestDataController {

    @RequestMapping("/getParamByRequest")
    public String getParamByRequest(HttpServletRequest req) {
        String username = req.getParameter("username");
        String password = req.getParameter("password");
        System.out.println("username: " + username + ", password: " + password);
        return "getParamByRequest success";
    }
}
```

对应的表单页面（`dataPage.jsp`）可以这样编写：

```html
<form action="getParamByRequest" method="post">
    <input type="text" name="username" value="张三">
    <input type="text" name="password" value="123456">
    <input type="submit" value="by request">
</form>
```

### 解耦合方式：SpringMVC自动参数注入

解耦合方式则不再直接使用`HttpServletRequest`对象。SpringMVC框架的处理器适配器会自动根据控制器方法中的参数名，从请求中匹配并注入对应的参数值。这种方式在编码时完全看不到`HttpServletRequest`对象，因此与Servlet API的耦合度很低，同时写法也更加简洁。

以下是使用解耦合方式获取参数的代码示例：

```java
@RequestMapping("/getParamByArgName")
public String getParamByArgName(String username, String password) {
    System.out.println("username: " + username + ", password: " + password);
    return "getParamByArgName success";
}
```

对应的表单部分：

```html
<form action="getParamByArgName" method="post">
    <input type="text" name="username" value="张三">
    <input type="text" name="password" value="123456">
    <input type="submit" value="no request">
</form>
```

## 解耦合方式的核心规则与注解

![](img/bc36593f94c5e7a3871d81e6507f3896_5.png)

使用解耦合方式注入参数时，有一个核心规则必须遵守。

![](img/bc36593f94c5e7a3871d81e6507f3896_7.png)

上一节我们对比了两种参数注入方式，本节中我们来看看解耦合方式的具体使用细节。

### 参数名必须一致

**规则**：控制器方法参数列表中的参数名，必须与HTTP请求中的参数名（即`name`属性）完全一致。如果不一致，该参数将无法成功注入，其值将为`null`。

例如，如果请求参数名为`pwd`，而方法参数名为`password`，则`password`变量将接收不到值。

### @RequestParam注解

当请求参数名与方法参数名不一致时，我们可以使用`@RequestParam`注解来建立映射关系。

以下是`@RequestParam`注解的使用示例：

![](img/bc36593f94c5e7a3871d81e6507f3896_9.png)

```java
@RequestMapping("/getParamByArgName")
public String getParamByArgName(String username, @RequestParam("pwd") String password) {
    // 此时，请求中名为“pwd”的参数值会被注入到password变量中
    System.out.println("username: " + username + ", password: " + password);
    return "getParamByArgName success";
}
```

![](img/bc36593f94c5e7a3871d81e6507f3896_11.png)

![](img/bc36593f94c5e7a3871d81e6507f3896_13.png)

## 自动类型转换

SpringMVC的解耦合参数注入还有一个强大的功能：简单的自动类型转换。

![](img/bc36593f94c5e7a3871d81e6507f3896_15.png)

上一节我们了解了参数名映射的规则，本节中我们来看看框架提供的便利功能。

处理器适配器在注入参数时，会尝试将请求中的字符串参数值转换为方法参数声明的类型。例如，如果方法参数是`int`类型，而请求传来的是`"123"`，框架会自动将其转换为整数`123`。

![](img/bc36593f94c5e7a3871d81e6507f3896_17.png)

以下是支持自动类型转换的示例：

```java
@RequestMapping("/getParamByArgName")
public String getParamByArgName(String username, int password) {
    // 如果请求中password=123，这里password变量将是int类型的123
    System.out.println("username: " + username + ", password: " + password);
    return "getParamByArgName success";
}
```

**注意**：如果转换失败（例如，尝试将`"abc"`转换为`int`），框架会抛出`NumberFormatException`异常。对于日期等复杂类型的转换，需要额外的配置，我们将在后续课程中讲解。

![](img/bc36593f94c5e7a3871d81e6507f3896_19.png)

## 总结

本节课中我们一起学习了SpringMVC参数注入的核心知识。

![](img/bc36593f94c5e7a3871d81e6507f3896_21.png)

我们首先介绍了两种获取请求参数的方式：传统的**紧耦合方式**（使用`HttpServletRequest`）和SpringMVC推荐的**解耦合方式**（由框架自动注入）。解耦合方式大大简化了代码，降低了与Servlet API的耦合。

接着，我们深入探讨了解耦合方式的使用规则：**方法参数名必须与请求参数名一致**。当名称不一致时，可以使用 **`@RequestParam`注解** 来指定映射关系。

最后，我们了解了SpringMVC提供的**基本数据类型自动转换**功能，这为处理数字、布尔值等类型提供了便利。

![](img/bc36593f94c5e7a3871d81e6507f3896_23.png)

![](img/bc36593f94c5e7a3871d81e6507f3896_25.png)

![](img/bc36593f94c5e7a3871d81e6507f3896_26.png)

从下节课开始，我们将深入讲解解耦合方式下，各种复杂参数（如POJO对象、数组、集合等）的注入方法。