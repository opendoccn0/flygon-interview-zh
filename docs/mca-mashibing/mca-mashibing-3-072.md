# 072：SpringMVC执行流程与三大组件 🚀

![](img/c8b2eb7157db5c7b0895be7fe2b82246_1.png)

在本节课中，我们将学习Spring MVC框架的核心执行流程、其三大核心组件的作用，以及如何正确配置它们。通过理解这些概念，你将能更好地掌握Spring MVC的工作原理。

![](img/c8b2eb7157db5c7b0895be7fe2b82246_3.png)

![](img/c8b2eb7157db5c7b0895be7fe2b82246_5.png)

## 项目启动与初始化 🏁

![](img/c8b2eb7157db5c7b0895be7fe2b82246_7.png)

![](img/c8b2eb7157db5c7b0895be7fe2b82246_9.png)

上一节我们介绍了Spring MVC的基本使用，本节中我们来看看一个请求从发起到响应的完整过程。首先，当Tomcat服务器启动时，会读取`web.xml`文件。

![](img/c8b2eb7157db5c7b0895be7fe2b82246_11.png)

以下是Tomcat启动时发生的关键步骤：
1.  Tomcat加载`web.xml`文件。
2.  实例化并初始化文件中定义的Servlet，特别是`DispatcherServlet`。
3.  `DispatcherServlet`被初始化后，会读取Spring MVC的配置文件（如`springmvc.xml`）来创建Spring容器。
4.  Spring容器根据注解扫描并初始化Controller层的对象。

![](img/c8b2eb7157db5c7b0895be7fe2b82246_13.png)

![](img/c8b2eb7157db5c7b0895be7fe2b82246_15.png)

这些步骤在用户发起任何请求之前就已经完成，为后续的请求处理做好了准备。

![](img/c8b2eb7157db5c7b0895be7fe2b82246_17.png)

![](img/c8b2eb7157db5c7b0895be7fe2b82246_19.png)

![](img/c8b2eb7157db5c7b0895be7fe2b82246_21.png)

## 请求处理时序图 📊

当用户通过浏览器发起一个请求（例如访问 `/myCon.do`）时，整个处理流程如下：

以下是请求处理的时序步骤：
1.  请求首先到达Tomcat服务器。
2.  Tomcat根据请求路径，将其转发给配置了`/`路径的`DispatcherServlet`（前端控制器）。
3.  `DispatcherServlet`解析请求的URL。
4.  根据URL匹配到对应的`MyController`及其方法（如`test1`）。
5.  执行`test1`方法，该方法返回一个视图名（如`"success"`）。
6.  `DispatcherServlet`根据视图名找到对应的JSP页面（`/WEB-INF/view/success.jsp`）。
7.  将渲染后的JSP页面作为响应返回给用户的浏览器。

![](img/c8b2eb7157db5c7b0895be7fe2b82246_23.png)

![](img/c8b2eb7157db5c7b0895be7fe2b82246_25.png)

这个过程清晰地展示了从请求到响应的数据流向。

![](img/c8b2eb7157db5c7b0895be7fe2b82246_27.png)

![](img/c8b2eb7157db5c7b0895be7fe2b82246_29.png)

![](img/c8b2eb7157db5c7b0895be7fe2b82246_31.png)

## Spring MVC 执行原理与三大组件 ⚙️

上一节我们通过时序图了解了宏观流程，本节中我们深入看看`DispatcherServlet`是如何协调内部组件完成工作的。下图展示了Spring MVC的核心执行原理（逻辑图，非时序图）。

![](img/c8b2eb7157db5c7b0895be7fe2b82246_33.png)

![](img/c8b2eb7157db5c7b0895be7fe2b82246_35.png)

**核心流程公式化描述：**
```
1. 用户请求 -> DispatcherServlet
2. DispatcherServlet -> HandlerMapping (查找Handler)
3. HandlerMapping -> 返回找到的Handler (我们的Controller方法)
4. DispatcherServlet -> HandlerAdapter (调用Handler)
5. HandlerAdapter -> 执行Handler方法，处理参数，返回ModelAndView
6. DispatcherServlet -> ViewResolver (解析视图名)
7. ViewResolver -> 返回具体的View对象
8. DispatcherServlet -> 将Model数据传递给View进行渲染
9. View -> 渲染完成，生成最终响应内容
10. DispatcherServlet -> 将响应返回给用户
```

![](img/c8b2eb7157db5c7b0895be7fe2b82246_37.png)

在这个过程中，`DispatcherServlet`作为“调度中心”，自己不处理具体业务，而是依赖三大组件：

![](img/c8b2eb7157db5c7b0895be7fe2b82246_39.png)

以下是Spring MVC的三大核心组件及其作用：
*   **处理器映射器 (HandlerMapping)**：它的职责是分析请求URL，找到处理该请求的对应控制器（Controller）和方法。可以理解为“路由查找器”。
*   **处理器适配器 (HandlerAdapter)**：它的职责是实际调用找到的处理器方法。因为Controller方法的参数和返回值类型多样，适配器负责进行参数绑定、数据转换等适配工作，让`DispatcherServlet`能够以统一的方式调用不同的处理器。可以理解为“方法调用器”。
*   **视图解析器 (ViewResolver)**：它的职责是将Controller方法返回的逻辑视图名（如`"success"`），解析为具体的视图对象（如JSP、Thymeleaf模板等），并可能添加统一的前缀和后缀。可以理解为“视图翻译器”。

![](img/c8b2eb7157db5c7b0895be7fe2b82246_41.png)

**重要提示**：我们自己编写的Controller方法被称为**处理器 (Handler)**，它不属于Spring MVC内置的三大组件，而是我们的业务代码。

![](img/c8b2eb7157db5c7b0895be7fe2b82246_43.png)

## 三大组件的配置 🔧

在之前的测试中，我们只显式配置了视图解析器。虽然Spring MVC提供了默认的映射器和适配器，但为了启用更强大的功能（如JSON处理、参数验证等），建议进行显式配置。

以下是配置三大组件的两种方式：

**方式一：分别配置Bean**
在Spring MVC配置文件中，可以分别定义三个组件：
```xml
<!-- 1. 配置处理器映射器 -->
<bean class="org.springframework.web.servlet.mvc.method.annotation.RequestMappingHandlerMapping"/>

![](img/c8b2eb7157db5c7b0895be7fe2b82246_45.png)

![](img/c8b2eb7157db5c7b0895be7fe2b82246_47.png)

![](img/c8b2eb7157db5c7b0895be7fe2b82246_49.png)

<!-- 2. 配置处理器适配器 -->
<bean class="org.springframework.web.servlet.mvc.method.annotation.RequestMappingHandlerAdapter"/>

![](img/c8b2eb7157db5c7b0895be7fe2b82246_51.png)

![](img/c8b2eb7157db5c7b0895be7fe2b82246_53.png)

![](img/c8b2eb7157db5c7b0895be7fe2b82246_55.png)

<!-- 3. 配置视图解析器 (已配置) -->
<bean class="org.springframework.web.servlet.view.InternalResourceViewResolver">
    <property name="prefix" value="/WEB-INF/view/"/>
    <property name="suffix" value=".jsp"/>
</bean>
```

![](img/c8b2eb7157db5c7b0895be7fe2b82246_57.png)

![](img/c8b2eb7157db5c7b0895be7fe2b82246_59.png)

![](img/c8b2eb7157db5c7b0895be7fe2b82246_61.png)

**方式二：使用注解驱动（推荐）**
分别配置较为繁琐。Spring提供了一个简化配置的标签，它能自动注册上述两个最常用的映射器和适配器。

![](img/c8b2eb7157db5c7b0895be7fe2b82246_63.png)

![](img/c8b2eb7157db5c7b0895be7fe2b82246_65.png)

首先，确保在配置文件的头部引入了`mvc`的名称空间：
```xml
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xmlns:context="http://www.springframework.org/schema/context"
       xmlns:mvc="http://www.springframework.org/schema/mvc"
       xsi:schemaLocation="
        http://www.springframework.org/schema/beans
        https://www.springframework.org/schema/beans/spring-beans.xsd
        http://www.springframework.org/schema/context
        https://www.springframework.org/schema/context/spring-context.xsd
        http://www.springframework.org/schema/mvc
        https://www.springframework.org/schema/mvc/spring-mvc.xsd">
```
然后，使用一行配置即可：
```xml
<!-- 开启MVC注解驱动，会自动配置RequestMappingHandlerMapping和RequestMappingHandlerAdapter -->
<mvc:annotation-driven/>
```
配置了`<mvc:annotation-driven/>`后，就相当于配置了功能更强大的处理器映射器和适配器，这是开发中最常用的方式。

![](img/c8b2eb7157db5c7b0895be7fe2b82246_67.png)

![](img/c8b2eb7157db5c7b0895be7fe2b82246_69.png)

![](img/c8b2eb7157db5c7b0895be7fe2b82246_71.png)

## 静态资源处理与放行 📁

![](img/c8b2eb7157db5c7b0895be7fe2b82246_73.png)

`DispatcherServlet`的URL模式通常配置为`/`，它会拦截所有请求（除了JSP）。这会导致一个常见问题：对静态资源（如`.css`, `.js`, `.jpg`文件）的请求也会被拦截，从而找不到资源。

![](img/c8b2eb7157db5c7b0895be7fe2b82246_75.png)

![](img/c8b2eb7157db5c7b0895be7fe2b82246_77.png)

![](img/c8b2eb7157db5c7b0895be7fe2b82246_79.png)

![](img/c8b2eb7157db5c7b0895be7fe2b82246_81.png)

解决这个问题需要“放行”静态资源。Spring MVC提供了`<mvc:resources>`标签来处理。

![](img/c8b2eb7157db5c7b0895be7fe2b82246_83.png)

![](img/c8b2eb7157db5c7b0895be7fe2b82246_85.png)

![](img/c8b2eb7157db5c7b0895be7fe2b82246_87.png)

以下是配置静态资源放行的步骤：
1.  在Spring MVC配置文件中，确保已添加`mvc`名称空间（同上一步）。
2.  使用`<mvc:resources>`标签进行配置：
```xml
<!--  mapping: 访问静态资源的URL路径前缀
      location: 静态资源在项目中的实际目录位置 -->
<mvc:resources mapping="/css/**" location="/css/"/>
<mvc:resources mapping="/js/**" location="/js/"/>
<mvc:resources mapping="/images/**" location="/images/"/>
```
例如，配置`<mvc:resources mapping="/resources/**" location="/public-resources/"/>`后，浏览器请求`/resources/style.css`，Spring MVC会直接到项目的`/public-resources/`目录下查找`style.css`文件，而不会交给Controller处理。

**更简洁的配置**：可以使用一个配置项放行所有位于特定目录下的资源：
```xml
<mvc:resources mapping="/static/**" location="/static/"/>
```

![](img/c8b2eb7157db5c7b0895be7fe2b82246_89.png)

![](img/c8b2eb7157db5c7b0895be7fe2b82246_91.png)

![](img/c8b2eb7157db5c7b0895be7fe2b82246_93.png)

## 总结 🎯

![](img/c8b2eb7157db5c7b0895be7fe2b82246_95.png)

![](img/c8b2eb7157db5c7b0895be7fe2b82246_97.png)

本节课中我们一起学习了Spring MVC的核心机制。
1.  我们分析了从项目启动到请求响应的完整**时序流程**。
2.  我们深入理解了以`DispatcherServlet`为核心的**执行原理**，以及它如何协调**三大组件（HandlerMapping, HandlerAdapter, ViewResolver）** 完成工作。
3.  我们掌握了通过**`<mvc:annotation-driven/>`** 简化配置三大组件的方法。
4.  我们学会了如何使用**`<mvc:resources>`** 标签来放行静态资源，避免被前端控制器拦截。

![](img/c8b2eb7157db5c7b0895be7fe2b82246_99.png)

![](img/c8b2eb7157db5c7b0895be7fe2b82246_101.png)

![](img/c8b2eb7157db5c7b0895be7fe2b82246_103.png)

![](img/c8b2eb7157db5c7b0895be7fe2b82246_105.png)

理解执行流程和组件分工是掌握Spring MVC框架的基础，对于后续学习参数绑定、数据返回、拦截器等高级功能至关重要。