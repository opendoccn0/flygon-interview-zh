# 073：静态资源放行 🚀

![](img/8ed0631d324bd214fca0feb03082f881_1.png)

在本节课中，我们将要学习SpringMVC中一个重要的配置——静态资源放行。我们将通过一个具体的例子，理解为什么需要放行静态资源，以及如何配置才能让我们的CSS、JavaScript和图片等文件被正确加载。

![](img/8ed0631d324bd214fca0feb03082f881_3.png)

![](img/8ed0631d324bd214fca0feb03082f881_5.png)

![](img/8ed0631d324bd214fca0feb03082f881_7.png)

## 静态资源放行的含义

![](img/8ed0631d324bd214fca0feb03082f881_9.png)

![](img/8ed0631d324bd214fca0feb03082f881_11.png)

![](img/8ed0631d324bd214fca0feb03082f881_13.png)

![](img/8ed0631d324bd214fca0feb03082f881_15.png)

上一节我们介绍了SpringMVC的三大核心组件。本节中我们来看看什么是静态资源放行。

![](img/8ed0631d324bd214fca0feb03082f881_17.png)

静态资源是指那些内容固定不变的文件，例如CSS样式文件、JavaScript脚本文件、图片等。在SpringMVC项目中，如果我们直接将这些资源放在`webapp`目录下，并通过前端控制器`DispatcherServlet`（其默认拦截路径为`/`）处理所有请求，那么对这些静态资源的请求也会被拦截。由于`DispatcherServlet`的设计目的是寻找并调用对应的`Controller`来处理请求，而不是直接返回文件，这就会导致静态资源无法被正确访问，从而出现404错误。

![](img/8ed0631d324bd214fca0feb03082f881_19.png)

![](img/8ed0631d324bd214fca0feb03082f881_21.png)

## 问题演示与原因分析

![](img/8ed0631d324bd214fca0feb03082f881_23.png)

![](img/8ed0631d324bd214fca0feb03082f881_25.png)

![](img/8ed0631d324bd214fca0feb03082f881_27.png)

接下来，我们通过一个具体的页面来演示这个问题。

我们在`webapp`目录下创建以下目录和文件来存放静态资源：
*   `css/` 目录：存放CSS文件。
*   `img/` 目录：存放图片文件。
*   `js/` 目录：存放JavaScript文件。

![](img/8ed0631d324bd214fca0feb03082f881_29.png)

![](img/8ed0631d324bd214fca0feb03082f881_31.png)

![](img/8ed0631d324bd214fca0feb03082f881_33.png)

同时，我们创建一个`index.jsp`页面，并在其中引入这些静态资源。

![](img/8ed0631d324bd214fca0feb03082f881_35.png)

![](img/8ed0631d324bd214fca0feb03082f881_37.png)

**index.jsp 页面代码示例：**
```jsp
<%@ page contentType="text/html;charset=UTF-8" language="java" %>
<html>
<head>
    <title>测试页面</title>
    <%-- 引入CSS文件 --%>
    <link rel="stylesheet" type="text/css" href="css/aaa.css">
    <%-- 引入JS文件 --%>
    <script src="js/bbb.js"></script>
</head>
<body>
    This is index.jsp
    <%-- 引入图片 --%>
    <img src="img/logo.png">
</body>
</html>
```

当我们访问`index.jsp`时，流程如下：
1.  浏览器首先请求`index.jsp`。由于`DispatcherServlet`的拦截路径是`/`，而`index.jsp`是一个具体的文件路径，因此这个请求**不会**被`DispatcherServlet`拦截，Tomcat会直接找到并返回这个JSP页面。
2.  浏览器解析`index.jsp`时，发现需要加载三个额外的资源：`aaa.css`、`bbb.js`和`logo.png`。
3.  浏览器会**再次发起三个HTTP请求**来获取这些资源。
4.  这三个新请求的路径（如`/项目名/css/aaa.css`）会被`DispatcherServlet`拦截。
5.  `DispatcherServlet`会在所有配置的`Controller`中寻找能处理`/css/aaa.css`这类路径的处理器，显然找不到。
6.  由于没有对应的处理器，`DispatcherServlet`会返回404错误，导致静态资源加载失败。

**核心问题**：`DispatcherServlet`试图将静态资源请求当作业务请求处理，但找不到对应的控制器。

## 解决方案：配置静态资源放行

![](img/8ed0631d324bd214fca0feb03082f881_39.png)

![](img/8ed0631d324bd214fca0feb03082f881_41.png)

为了解决上述问题，我们需要在SpringMVC的配置文件中明确告诉框架：某些特定模式的请求是静态资源，不要交给控制器处理，直接到指定的目录下去查找并返回文件。

![](img/8ed0631d324bd214fca0feb03082f881_43.png)

![](img/8ed0631d324bd214fca0feb03082f881_45.png)

这个配置动作就叫做**静态资源放行**。

以下是配置方法，在`spring-mvc.xml`配置文件中添加：

![](img/8ed0631d324bd214fca0feb03082f881_47.png)

![](img/8ed0631d324bd214fca0feb03082f881_49.png)

![](img/8ed0631d324bd214fca0feb03082f881_51.png)

![](img/8ed0631d324bd214fca0feb03082f881_53.png)

```xml
<!-- 配置静态资源放行 -->
<mvc:resources mapping="/css/**" location="/css/"/>
<mvc:resources mapping="/js/**" location="/js/"/>
<mvc:resources mapping="/img/**" location="/img/"/>
```

![](img/8ed0631d324bd214fca0feb03082f881_55.png)

![](img/8ed0631d324bd214fca0feb03082f881_57.png)

**配置解析：**
*   **`<mvc:resources>`**：SpringMVC提供的用于处理静态资源的标签。
*   **`mapping` 属性**：定义URL的匹配规则。例如`/css/**`表示匹配以`/css/`开头的所有请求路径。
    *   `**`是通配符，表示匹配任意层级的子路径。
*   **`location` 属性**：指定当请求路径匹配`mapping`规则时，应该到项目中的哪个物理目录下去寻找资源。例如`/css/`表示项目根目录下的`css`文件夹。

![](img/8ed0631d324bd214fca0feb03082f881_59.png)

![](img/8ed0631d324bd214fca0feb03082f881_61.png)

**配置生效后的流程：**
当浏览器再次请求`/css/aaa.css`时：
1.  请求被`DispatcherServlet`拦截。
2.  `DispatcherServlet`检查配置，发现该请求路径匹配`/css/**`规则。
3.  根据规则，直接到`/css/`目录下查找`aaa.css`文件。
4.  找到文件并返回给浏览器，而不再尝试寻找`Controller`。

![](img/8ed0631d324bd214fca0feb03082f881_63.png)

![](img/8ed0631d324bd214fca0feb03082f881_65.png)

## 优化配置：统一静态资源目录

![](img/8ed0631d324bd214fca0feb03082f881_67.png)

![](img/8ed0631d324bd214fca0feb03082f881_69.png)

如果项目中的静态资源类型很多，为每一种资源都配置一条放行规则会显得繁琐。一个更好的实践是将所有静态资源统一放在一个父目录下，例如`static`。

![](img/8ed0631d324bd214fca0feb03082f881_71.png)

调整后的项目结构如下：
```
webapp
└── static
    ├── css
    ├── img
    └── js
```

![](img/8ed0631d324bd214fca0feb03082f881_73.png)

相应地，JSP页面中引入资源的路径需要加上`static`目录前缀：
```jsp
<link rel="stylesheet" type="text/css" href="static/css/aaa.css">
<script src="static/js/bbb.js"></script>
<img src="static/img/logo.png">
```

![](img/8ed0631d324bd214fca0feb03082f881_75.png)

![](img/8ed0631d324bd214fca0feb03082f881_77.png)

![](img/8ed0631d324bd214fca0feb03082f881_79.png)

此时，在SpringMVC配置文件中，只需要一条配置即可放行所有`static`目录下的资源：

![](img/8ed0631d324bd214fca0feb03082f881_81.png)

```xml
<!-- 使用一条规则放行所有static目录下的静态资源 -->
<mvc:resources mapping="/static/**" location="/static/"/>
```

![](img/8ed0631d324bd214fca0feb03082f881_83.png)

这种配置方式更加简洁，也是后续学习Spring Boot时的标准做法。

![](img/8ed0631d324bd214fca0feb03082f881_85.png)

## 可能遇到的问题与解决

在配置过程中，你可能会遇到修改了静态资源文件或目录，但访问时依然报404的情况。这通常是因为IDE或Maven没有及时将资源文件同步到最终的部署目录（如`target`目录）。

以下是解决方法：
1.  **手动更新**：在IDE中，尝试使用`Build -> Rebuild Project`或`Build -> Build Project`功能。
2.  **使用Maven命令**：在Maven工具窗口中，依次执行`clean`和`compile`（或`package`）命令。
3.  **重启应用/IDE**：重启Tomcat服务器或整个IDE，触发完整的重新编译和部署。
4.  **手动复制**：作为最后的手段，可以手动将资源文件复制到项目的输出目录（如`target/项目名/`）下对应的位置。

![](img/8ed0631d324bd214fca0feb03082f881_87.png)

## 总结

![](img/8ed0631d324bd214fca0feb03082f881_89.png)

![](img/8ed0631d324bd214fca0feb03082f881_91.png)

![](img/8ed0631d324bd214fca0feb03082f881_93.png)

本节课中我们一起学习了SpringMVC的静态资源放行。

![](img/8ed0631d324bd214fca0feb03082f881_95.png)

*   **问题根源**：`DispatcherServlet`拦截所有请求，导致对CSS、JS、图片等静态资源的请求被误当作业务请求处理，从而引发404错误。
*   **解决方案**：在`spring-mvc.xml`中使用`<mvc:resources>`标签配置放行规则。
*   **配置核心**：通过`mapping`属性定义URL匹配模式，通过`location`属性指定对应的物理资源目录。
*   **最佳实践**：建议将静态资源统一放置在如`static`这样的公共目录下，并使用一条统一的放行规则（如`/static/**`）进行管理，使项目结构更清晰，配置更简洁。

![](img/8ed0631d324bd214fca0feb03082f881_97.png)

![](img/8ed0631d324bd214fca0feb03082f881_99.png)

![](img/8ed0631d324bd214fca0feb03082f881_101.png)

通过正确配置静态资源放行，我们的Web页面就能顺利加载样式、脚本和图片，为用户提供完整的视觉和交互体验。