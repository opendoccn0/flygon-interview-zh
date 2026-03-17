# 069：SpringMVC框架搭建1 🚀

在本节课中，我们将学习如何在一个已创建好的Maven Web项目中，引入并搭建SpringMVC框架。我们将了解SpringMVC如何简化Controller层的开发，并完成框架的基本配置。

---

## 为什么需要SpringMVC？🤔

上一节我们创建了一个可以正常运行的Maven Web项目。接下来，我们需要在项目中导入SpringMVC框架。

![](img/9da19e7c2faceeca8fa17895e12ee1ff_1.png)

使用SpringMVC框架后，我们就不再需要自己编写Servlet或继承HttpServlet来实现Controller层了。自己编写Servlet存在一些问题。

![](img/9da19e7c2faceeca8fa17895e12ee1ff_3.png)

![](img/9da19e7c2faceeca8fa17895e12ee1ff_5.png)

以下是主要问题：

![](img/9da19e7c2faceeca8fa17895e12ee1ff_7.png)

![](img/9da19e7c2faceeca8fa17895e12ee1ff_9.png)

1.  **路径映射繁琐**：每个Servlet都对应一个独立的映射路径。如果想在一个Servlet中处理大量不同的业务逻辑，就需要创建很多Servlet对象。
2.  **参数获取复杂**：需要通过`HttpServletRequest`对象手动获取页面参数，然后将参数封装成对象，再逐层传递给Service层和DAO层进行处理。

![](img/9da19e7c2faceeca8fa17895e12ee1ff_11.png)

SpringMVC框架的作用，正是对我们Controller层的Servlet进行封装和简化。

简单来说，SpringMVC框架可以：
*   在一个类中处理多个不同的请求路径。
*   自动获取并封装请求参数，无需手动调用`request.getParameter()`。
*   简化请求转发和重定向的写法。

既然决定使用SpringMVC替代原有的Controller层，我们就可以删除之前编写的`MyServlet`。

---

## 第一步：导入SpringMVC依赖 📦

引入SpringMVC框架的第一步是添加相关依赖。

![](img/9da19e7c2faceeca8fa17895e12ee1ff_13.png)

以下是搭建SpringMVC所需的核心依赖列表。你可以直接复制到项目的`pom.xml`文件中。

![](img/9da19e7c2faceeca8fa17895e12ee1ff_15.png)

```xml
<!-- Spring Context (核心容器，包含AOP, Beans, Core, Expression等) -->
<dependency>
    <groupId>org.springframework</groupId>
    <artifactId>spring-context</artifactId>
    <version>5.3.5</version>
</dependency>
<!-- Spring面向切面编程 -->
<dependency>
    <groupId>org.springframework</groupId>
    <artifactId>spring-aop</artifactId>
    <version>5.3.5</version>
</dependency>
<!-- 数据库连接池 -->
<dependency>
    <groupId>com.alibaba</groupId>
    <artifactId>druid</artifactId>
    <version>1.2.8</version>
</dependency>
<!-- MySQL驱动 -->
<dependency>
    <groupId>mysql</groupId>
    <artifactId>mysql-connector-java</artifactId>
    <version>8.0.25</version>
</dependency>
<!-- Spring JDBC事务支持 -->
<dependency>
    <groupId>org.springframework</groupId>
    <artifactId>spring-jdbc</artifactId>
    <version>5.3.5</version>
</dependency>
<!-- Spring事务管理 -->
<dependency>
    <groupId>org.springframework</groupId>
    <artifactId>spring-tx</artifactId>
    <version>5.3.5</version>
</dependency>
<!-- MyBatis与Spring整合包 -->
<dependency>
    <groupId>org.mybatis</groupId>
    <artifactId>mybatis-spring</artifactId>
    <version>2.0.6</version>
</dependency>
<!-- 日志门面 -->
<dependency>
    <groupId>org.slf4j</groupId>
    <artifactId>slf4j-api</artifactId>
    <version>1.7.32</version>
</dependency>
<!-- 日志实现 (Log4j2) -->
<dependency>
    <groupId>org.apache.logging.log4j</groupId>
    <artifactId>log4j-slf4j-impl</artifactId>
    <version>2.14.1</version>
</dependency>
<!-- Spring测试框架 -->
<dependency>
    <groupId>org.springframework</groupId>
    <artifactId>spring-test</artifactId>
    <version>5.3.5</version>
</dependency>
<!-- JUnit测试 -->
<dependency>
    <groupId>org.junit.jupiter</groupId>
    <artifactId>junit-jupiter</artifactId>
    <version>5.7.2</version>
    <scope>test</scope>
</dependency>
<!-- 【核心新增】Spring Web支持 -->
<dependency>
    <groupId>org.springframework</groupId>
    <artifactId>spring-web</artifactId>
    <version>5.3.5</version>
</dependency>
<!-- 【核心新增】Spring MVC框架 -->
<dependency>
    <groupId>org.springframework</groupId>
    <artifactId>spring-webmvc</artifactId>
    <version>5.3.5</version>
</dependency>
<!-- Servlet API (provided范围，打包时不包含) -->
<dependency>
    <groupId>javax.servlet</groupId>
    <artifactId>javax.servlet-api</artifactId>
    <version>4.0.1</version>
    <scope>provided</scope>
</dependency>
<!-- JSP API (provided范围，打包时不包含) -->
<dependency>
    <groupId>javax.servlet.jsp</groupId>
    <artifactId>javax.servlet.jsp-api</artifactId>
    <version>2.3.3</version>
    <scope>provided</scope>
</dependency>
```

> **依赖说明**：
> 1.  如果只想使用SpringMVC，**必须导入**的是 `spring-web` 和 `spring-webmvc` 这两个依赖。
> 2.  SpringMVC基于Spring核心框架，因此 `spring-context` 及其相关依赖也是必要的。
> 3.  其他依赖（如Druid、MyBatis、JUnit等）是为了后续SSM整合提前准备，当前阶段非必需。
> 4.  `servlet-api` 和 `jsp-api` 的 `scope` 为 `provided`，意味着它们由服务器（如Tomcat）提供，不会打包进项目。由于使用SpringMVC后不再直接编写Servlet和JSP，这两个依赖可以不加，但加上也无妨。

![](img/9da19e7c2faceeca8fa17895e12ee1ff_17.png)

![](img/9da19e7c2faceeca8fa17895e12ee1ff_19.png)

导入依赖后，下一步就是开始SpringMVC的编码配置。

![](img/9da19e7c2faceeca8fa17895e12ee1ff_21.png)

---

![](img/9da19e7c2faceeca8fa17895e12ee1ff_23.png)

## 第二步：配置SpringMVC框架 ⚙️

![](img/9da19e7c2faceeca8fa17895e12ee1ff_25.png)

![](img/9da19e7c2faceeca8fa17895e12ee1ff_27.png)

上一节我们导入了依赖，本节我们来看看如何配置SpringMVC。框架的使用通常遵循“导入依赖 -> 配置文件 -> 运行测试”的步骤。

使用SpringMVC需要配置几个核心组件。

### 1. 配置前端控制器 (DispatcherServlet)

SpringMVC对Controller层进行了封装。我们编写的Controller（如 `Controller1`, `Controller2`）不再是Servlet，而是普通的Java类。

![](img/9da19e7c2faceeca8fa17895e12ee1ff_29.png)

当浏览器发起请求（如 `/project/con1`）时，需要有一个机制能找到对应的Controller并调用它。这个机制的核心就是 **前端控制器** —— `DispatcherServlet`。

![](img/9da19e7c2faceeca8fa17895e12ee1ff_31.png)

**工作原理**：
1.  所有请求（除JSP外）首先被 `DispatcherServlet` 拦截。
2.  `DispatcherServlet` 根据请求的URL路径，分析出应该调用哪个Controller。
3.  找到对应的Controller并执行其方法，最后处理响应。

`DispatcherServlet` 本身是一个Servlet，需要在 `web.xml` 中进行配置。

![](img/9da19e7c2faceeca8fa17895e12ee1ff_33.png)

以下是 `web.xml` 中的配置示例：

![](img/9da19e7c2faceeca8fa17895e12ee1ff_35.png)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<web-app ...>
    <!-- 1. 配置SpringMVC的前端控制器：DispatcherServlet -->
    <servlet>
        <servlet-name>dispatcherServlet</servlet-name>
        <servlet-class>org.springframework.web.servlet.DispatcherServlet</servlet-class>
        <!-- 初始化参数：指定SpringMVC配置文件的位置 -->
        <init-param>
            <param-name>contextConfigLocation</param-name>
            <param-value>classpath:spring-mvc.xml</param-value>
        </init-param>
        <!-- 设置服务器启动时立即初始化此Servlet -->
        <load-on-startup>1</load-on-startup>
    </servlet>

    <!-- 2. 配置Servlet映射 -->
    <servlet-mapping>
        <servlet-name>dispatcherServlet</servlet-name>
        <!--
            URL映射模式：
            /   : 拦截所有请求（不包括 .jsp 文件）
            /*  : 拦截所有请求（包括 .jsp 文件）
            这里使用 /，不拦截JSP
        -->
        <url-pattern>/</url-pattern>
    </servlet-mapping>
</web-app>
```

> **配置解析**：
> *   `<servlet-class>`：指定SpringMVC提供的核心Servlet类。
> *   `<init-param>`：通过 `contextConfigLocation` 参数告诉 `DispatcherServlet` 去哪里读取SpringMVC的详细配置（即 `spring-mvc.xml`）。
> *   `<load-on-startup>`：设置为1，让服务器启动时就初始化这个Servlet。
> *   `<url-pattern>`：设置为 `/`，表示拦截所有非JSP的请求。

### 2. 创建SpringMVC核心配置文件

`DispatcherServlet` 需要读取一个SpringMVC的配置文件来知道我们的Controller在哪里。这个文件通常命名为 `spring-mvc.xml`，放在 `src/main/resources` 目录下。

因为SpringMVC扩展自Spring，所以配置文件的格式与Spring相同。

`spring-mvc.xml` 的基本内容如下：

![](img/9da19e7c2faceeca8fa17895e12ee1ff_37.png)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xmlns:context="http://www.springframework.org/schema/context"
       xsi:schemaLocation="
        http://www.springframework.org/schema/beans
        http://www.springframework.org/schema/beans/spring-beans.xsd
        http://www.springframework.org/schema/context
        http://www.springframework.org/schema/context/spring-context.xsd">

    <!-- 开启注解扫描，指定Controller所在的包 -->
    <context:component-scan base-package="com.msb.controller"/>
    
    <!-- 视图解析器配置暂时省略，后续讲解 -->

![](img/9da19e7c2faceeca8fa17895e12ee1ff_39.png)

![](img/9da19e7c2faceeca8fa17895e12ee1ff_41.png)

</beans>
```

> **配置解析**：
> *   文件头是标准的Spring约束。
> *   `<context:component-scan>`：开启注解扫描，`base-package` 属性指定了你的Controller类所在的包路径（例如 `com.msb.controller`）。Spring会自动扫描该包下的所有类，将带有 `@Controller` 注解的类实例化为Bean。

### 3. (可选) 配置日志

SpringMVC使用Spring的日志系统。我们可以配置 `log4j2.xml` 文件来控制日志输出级别，将其放在 `src/main/resources` 目录下。

一个简单的 `log4j2.xml` 配置示例：
```xml
<?xml version="1.0" encoding="UTF-8"?>
<Configuration>
    <Appenders>
        <Console name="Console" target="SYSTEM_OUT">
            <PatternLayout pattern="%d{HH:mm:ss.SSS} [%t] %-5level %logger{36} - %msg%n"/>
        </Console>
    </Appenders>
    <Loggers>
        <!-- 将日志级别设置为INFO，减少调试细节输出 -->
        <Root level="info">
            <AppenderRef ref="Console"/>
        </Root>
    </Loggers>
</Configuration>
```

---

## 第三步：编写第一个Controller 🖋️

配置好前端控制器和核心文件后，现在我们可以开始编写Controller了。

在使用SpringMVC框架时，Controller不再需要继承 `HttpServlet`，只是一个普通的Java类。

![](img/9da19e7c2faceeca8fa17895e12ee1ff_43.png)

例如，我们创建一个 `MyController` 类：

![](img/9da19e7c2faceeca8fa17895e12ee1ff_45.png)

```java
package com.msb.controller;

![](img/9da19e7c2faceeca8fa17895e12ee1ff_47.png)

![](img/9da19e7c2faceeca8fa17895e12ee1ff_49.png)

// 暂时不需要继承任何类或实现接口
public class MyController {
    // 具体的请求处理方法将在后续课程中添加
}
```

![](img/9da19e7c2faceeca8fa17895e12ee1ff_51.png)

这个类目前是空的，在接下来的课程中，我们将为其添加处理请求的方法。

---

![](img/9da19e7c2faceeca8fa17895e12ee1ff_53.png)

![](img/9da19e7c2faceeca8fa17895e12ee1ff_55.png)

## 本节总结 📚

本节课中，我们一起学习了SpringMVC框架的初步搭建：

![](img/9da19e7c2faceeca8fa17895e12ee1ff_57.png)

1.  **明确了SpringMVC的作用**：封装和简化Controller层开发，解决原生Servlet在路径映射和参数获取上的不便。
2.  **完成了依赖导入**：核心是 `spring-web` 和 `spring-webmvc`，并理解了其他依赖的作用。
3.  **掌握了核心配置**：
    *   在 `web.xml` 中配置了**前端控制器** `DispatcherServlet`，使其拦截所有请求。
    *   创建了 `spring-mvc.xml` 配置文件，用于**扫描Controller所在的包**。
4.  **了解了Controller的新形式**：Controller现在是一个普通的Java类，不再继承Servlet。

![](img/9da19e7c2faceeca8fa17895e12ee1ff_59.png)

![](img/9da19e7c2faceeca8fa17895e12ee1ff_61.png)

至此，SpringMVC框架的基础环境已经搭建完成。在下一节课中，我们将学习如何在Controller中编写具体的请求处理方法，并让整个流程跑起来。