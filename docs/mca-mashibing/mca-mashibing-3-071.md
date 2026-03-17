# 071：SpringMVC框架搭建细节详解 🛠️

![](img/ac5f3995d51bc20ff178b8decf258471_1.png)

![](img/ac5f3995d51bc20ff178b8decf258471_3.png)

![](img/ac5f3995d51bc20ff178b8decf258471_5.png)

在本节课中，我们将学习SpringMVC项目搭建过程中的几个关键配置细节。这些细节包括前端控制器的配置文件读取方式、`@RequestMapping`注解的使用规则以及视图解析器的配置与作用。掌握这些内容将帮助你更灵活地搭建和配置SpringMVC项目。

---

## 前端控制器的配置文件读取方式 📁

上一节我们介绍了SpringMVC的基本搭建，本节中我们来看看前端控制器`DispatcherServlet`读取配置文件的具体方式。

![](img/ac5f3995d51bc20ff178b8decf258471_7.png)

![](img/ac5f3995d51bc20ff178b8decf258471_9.png)

`DispatcherServlet`默认通过初始化参数`contextConfigLocation`来读取SpringMVC的配置文件（如`springmvc.xml`）。如果不通过此参数配置，`DispatcherServlet`会默认到指定路径下寻找配置文件。

以下是两种配置方式的说明：

1.  **使用初始化参数指定路径（推荐）**
    在`web.xml`中配置`DispatcherServlet`时，通过`<init-param>`明确指定配置文件的路径。这是最常用且推荐的方式。

    ```xml
    <servlet>
        <servlet-name>dispatcherServlet</servlet-name>
        <servlet-class>org.springframework.web.servlet.DispatcherServlet</servlet-class>
        <init-param>
            <param-name>contextConfigLocation</param-name>
            <param-value>classpath:springmvc.xml</param-value>
        </init-param>
    </servlet>
    ```

2.  **使用默认路径读取（了解即可）**
    如果不配置`contextConfigLocation`，`DispatcherServlet`会自动到`/WEB-INF/`目录下寻找一个特定名称的配置文件。该配置文件的命名规则为：`{servlet-name}-servlet.xml`。
    例如，若`<servlet-name>`为`dispatcherServlet`，则默认读取的配置文件为`/WEB-INF/dispatcherServlet-servlet.xml`。

    这种方式不推荐使用，因为它不够灵活，且命名规则容易混淆。

![](img/ac5f3995d51bc20ff178b8decf258471_11.png)

---

## @RequestMapping注解的使用规则 🧭

![](img/ac5f3995d51bc20ff178b8decf258471_13.png)

![](img/ac5f3995d51bc20ff178b8decf258471_15.png)

![](img/ac5f3995d51bc20ff178b8decf258471_17.png)

了解了配置文件的读取方式后，我们来看看控制器中`@RequestMapping`注解的使用细节。

![](img/ac5f3995d51bc20ff178b8decf258471_19.png)

`@RequestMapping`注解用于指定控制器或其方法的请求映射路径。它与`@WebServlet`不同，可以同时应用在类级别和方法级别。

![](img/ac5f3995d51bc20ff178b8decf258471_21.png)

以下是`@RequestMapping`的使用规则：

*   **可放置位置**：`@RequestMapping`既可以放在类上，也可以放在方法上。
*   **路径组合规则**：当类和方法上都标注了`@RequestMapping`时，最终的访问路径是**类级别路径 + 方法级别路径**。
    *   例如，类上标注 `@RequestMapping(“/msb”)`，方法上标注 `@RequestMapping(“/firstController”)`，则访问该方法的完整路径为：`/msb/firstController`。
*   **与@WebServlet的区别**：`@WebServlet`注解只能放在类上，如果放在方法上则会报错。

---

![](img/ac5f3995d51bc20ff178b8decf258471_23.png)

## 视图解析器的配置与作用 🔍

![](img/ac5f3995d51bc20ff178b8decf258471_25.png)

在控制器方法中返回视图名称时，我们经常需要编写完整的路径，这很繁琐。为了解决这个问题，SpringMVC提供了视图解析器。

视图解析器（View Resolver）是SpringMVC执行流程中的一个组件。当控制器方法返回一个表示视图的字符串（如`”first”`）后，视图解析器会介入，对这个字符串进行解析，并拼接成完整的资源路径，最终完成页面的跳转。

![](img/ac5f3995d51bc20ff178b8decf258471_27.png)

![](img/ac5f3995d51bc20ff178b8decf258471_29.png)

![](img/ac5f3995d51bc20ff178b8decf258471_31.png)

核心流程可以概括为：
**控制器返回视图名 -> 视图解析器拼接前缀和后缀 -> 转发到完整路径的页面**

![](img/ac5f3995d51bc20ff178b8decf258471_33.png)

![](img/ac5f3995d51bc20ff178b8decf258471_34.png)

![](img/ac5f3995d51bc20ff178b8decf258471_36.png)

最常用的视图解析器是`InternalResourceViewResolver`。我们可以通过配置它为所有返回的视图名称自动添加统一的前缀和后缀。

![](img/ac5f3995d51bc20ff178b8decf258471_38.png)

以下是配置视图解析器的步骤：

![](img/ac5f3995d51bc20ff178b8decf258471_40.png)

![](img/ac5f3995d51bc20ff178b8decf258471_42.png)

1.  在SpringMVC的配置文件（如`springmvc.xml`）中，定义一个`InternalResourceViewResolver`的Bean。
2.  通过其属性`prefix`设置视图路径的**前缀**（通常是目录路径）。
3.  通过其属性`suffix`设置视图路径的**后缀**（通常是文件扩展名）。

![](img/ac5f3995d51bc20ff178b8decf258471_44.png)

![](img/ac5f3995d51bc20ff178b8decf258471_46.png)

示例配置如下：

![](img/ac5f3995d51bc20ff178b8decf258471_48.png)

```xml
<bean class="org.springframework.web.servlet.view.InternalResourceViewResolver">
    <!-- 配置前缀：所有视图文件所在的目录 -->
    <property name="prefix" value="/WEB-INF/view/"/>
    <!-- 配置后缀：视图文件的扩展名 -->
    <property name="suffix" value=".jsp"/>
</bean>
```

配置完成后，控制器方法只需返回逻辑视图名即可。例如，返回`”first”`，视图解析器会自动将其解析为`/WEB-INF/view/first.jsp`。

---

## 总结 📝

![](img/ac5f3995d51bc20ff178b8decf258471_50.png)

本节课中我们一起学习了SpringMVC框架搭建中的三个重要配置细节：

![](img/ac5f3995d51bc20ff178b8decf258471_52.png)

![](img/ac5f3995d51bc20ff178b8decf258471_54.png)

![](img/ac5f3995d51bc20ff178b8decf258471_56.png)

1.  **`DispatcherServlet`的配置文件读取**：推荐使用`contextConfigLocation`初始化参数明确指定路径，避免使用默认的命名规则。
2.  **`@RequestMapping`注解**：它可以在类和方法上使用，两者组合形成最终的访问路径，这提供了更灵活的URL映射管理。
3.  **视图解析器**：通过配置`InternalResourceViewResolver`并设置`prefix`和`suffix`属性，可以简化控制器中视图路径的返回，提高开发效率并使配置更加集中。

![](img/ac5f3995d51bc20ff178b8decf258471_58.png)

![](img/ac5f3995d51bc20ff178b8decf258471_60.png)

理解这些细节能够帮助你更好地掌控SpringMVC项目的结构，为后续更复杂的功能开发打下坚实基础。