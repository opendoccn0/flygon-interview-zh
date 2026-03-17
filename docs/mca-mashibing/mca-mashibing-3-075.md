SpringMVC系列课程：P75：控制请求参数和请求头 🎯

![](img/1fe471415565264128a4bc26d541961d_1.png)

![](img/1fe471415565264128a4bc26d541961d_3.png)

![](img/1fe471415565264128a4bc26d541961d_5.png)

## 概述
在本节课中，我们将学习如何在SpringMVC中使用`@RequestMapping`注解来精确控制请求参数和请求头。通过`params`和`headers`属性，我们可以定义处理器方法匹配请求的额外条件。

![](img/1fe471415565264128a4bc26d541961d_7.png)

---

![](img/1fe471415565264128a4bc26d541961d_9.png)

## 请求参数控制

![](img/1fe471415565264128a4bc26d541961d_11.png)

![](img/1fe471415565264128a4bc26d541961d_13.png)

![](img/1fe471415565264128a4bc26d541961d_15.png)

上一节我们介绍了通过`method`属性控制请求方式，本节中我们来看看如何使用`params`属性控制请求参数。

![](img/1fe471415565264128a4bc26d541961d_17.png)

![](img/1fe471415565264128a4bc26d541961d_19.png)

`@RequestMapping`注解的`params`属性可以指定请求中必须包含或不包含某些参数，以及参数的值必须等于或不等于某个特定值。

![](img/1fe471415565264128a4bc26d541961d_21.png)

以下是`params`属性的几种语法规则：
*   `参数名`：要求请求中必须包含该参数。
*   `!参数名`：要求请求中不能包含该参数。
*   `参数名=值`：要求请求中必须包含该参数，且其值必须等于指定值。
*   `参数名!=值`：要求请求中必须包含该参数，但其值不能等于指定值。

![](img/1fe471415565264128a4bc26d541961d_23.png)

![](img/1fe471415565264128a4bc26d541961d_25.png)

![](img/1fe471415565264128a4bc26d541961d_27.png)

接下来我们通过代码进行测试。

![](img/1fe471415565264128a4bc26d541961d_29.png)

![](img/1fe471415565264128a4bc26d541961d_31.png)

![](img/1fe471415565264128a4bc26d541961d_33.png)

![](img/1fe471415565264128a4bc26d541961d_35.png)

```java
// 示例1：要求请求必须包含名为“userName”的参数
@RequestMapping(value = "/testRequest2", params = {"userName"})
public String testRequest2() {
    return "success";
}
```
如果前端表单没有提交`userName`参数，访问该路径将返回HTTP 400错误。

![](img/1fe471415565264128a4bc26d541961d_37.png)

![](img/1fe471415565264128a4bc26d541961d_39.png)

![](img/1fe471415565264128a4bc26d541961d_41.png)

```java
// 示例2：要求请求包含“userName”参数，且其值不能为“root”
@RequestMapping(value = "/testRequest2", params = {"userName", "userName!=root"})
public String testRequest2() {
    return "success";
}
```
此时，如果提交`userName=root`，请求将不被允许。

![](img/1fe471415565264128a4bc26d541961d_43.png)

![](img/1fe471415565264128a4bc26d541961d_45.png)

```java
// 示例3：要求请求必须同时包含“userName”和“password”参数
@RequestMapping(value = "/testRequest2", params = {"userName", "password"})
public String testRequest2() {
    return "success";
}
```
缺少任何一个参数，请求都无法匹配到该方法。

![](img/1fe471415565264128a4bc26d541961d_47.png)

---

![](img/1fe471415565264128a4bc26d541961d_49.png)

![](img/1fe471415565264128a4bc26d541961d_51.png)

![](img/1fe471415565264128a4bc26d541961d_53.png)

## 请求头控制

![](img/1fe471415565264128a4bc26d541961d_55.png)

![](img/1fe471415565264128a4bc26d541961d_57.png)

除了控制请求参数，`@RequestMapping`注解还可以通过`headers`属性来控制请求头。其语法规则与`params`属性完全一致。

![](img/1fe471415565264128a4bc26d541961d_59.png)

![](img/1fe471415565264128a4bc26d541961d_61.png)

![](img/1fe471415565264128a4bc26d541961d_63.png)

我们知道，HTTP请求分为请求行、请求头和请求体。请求头包含了例如`Host`、`User-Agent`、`Accept-Encoding`等许多信息。我们可以要求匹配的请求必须包含特定的请求头或具有特定的值。

![](img/1fe471415565264128a4bc26d541961d_65.png)

![](img/1fe471415565264128a4bc26d541961d_67.png)

![](img/1fe471415565264128a4bc26d541961d_69.png)

![](img/1fe471415565264128a4bc26d541961d_71.png)

以下是控制请求头的代码示例：
```java
// 示例：要求请求头“Accept-Encoding”的值必须包含“gzip, deflate”
@RequestMapping(value = "/testRequest3", headers = {"Accept-Encoding=gzip, deflate"})
public String testRequest3() {
    return "success";
}
```
如果浏览器发起的请求中，`Accept-Encoding`头的值与设置不符，则该请求无法访问到此处理器方法。

![](img/1fe471415565264128a4bc26d541961d_73.png)

![](img/1fe471415565264128a4bc26d541961d_75.png)

![](img/1fe471415565264128a4bc26d541961d_77.png)

![](img/1fe471415565264128a4bc26d541961d_79.png)

---

![](img/1fe471415565264128a4bc26d541961d_81.png)

![](img/1fe471415565264128a4bc26d541961d_83.png)

![](img/1fe471415565264128a4bc26d541961d_85.png)

![](img/1fe471415565264128a4bc26d541961d_86.png)

## 总结
本节课中我们一起学习了SpringMVC中`@RequestMapping`注解的两个重要属性：`params`和`headers`。
*   **`params`** 属性用于对请求携带的参数进行条件过滤。
*   **`headers`** 属性用于对请求的头部信息进行条件过滤。
它们的语法类似，都能精确控制哪些请求可以映射到指定的处理器方法，是构建严谨Web应用的重要工具。