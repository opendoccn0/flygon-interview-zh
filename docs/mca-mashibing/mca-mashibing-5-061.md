# 061：SpringBoot整合Servlet

![](img/affb86dce8665c6fb0a92b546807cf9b_0.png)

![](img/affb86dce8665c6fb0a92b546807cf9b_2.png)

在本节课中，我们将学习如何在Spring Boot项目中整合Servlet、Filter和Listener。这些是Java Web开发中的基础组件，了解它们的整合方式有助于我们理解Spring Boot的自动装配原理，并为后续集成如Druid监控等功能打下基础。

## 概述

![](img/affb86dce8665c6fb0a92b546807cf9b_4.png)

Spring Boot极大地简化了Web应用程序的开发。它内嵌了Tomcat等Servlet容器，使得我们可以直接运行一个JAR包来启动Web服务。本节课，我们将探讨Spring Boot如何通过自动装配机制整合传统的Servlet组件。

## Spring Boot的自动装配原理

![](img/affb86dce8665c6fb0a92b546807cf9b_6.png)

上一节我们提到了Spring Boot的便利性，本节中我们来看看其核心机制——自动装配。

![](img/affb86dce8665c6fb0a92b546807cf9b_8.png)

Spring Boot的核心特性之一是自动装配。其原理基于`spring.factories`文件中的配置，特别是`EnableAutoConfiguration`项下的一系列以`AutoConfiguration`结尾的类。这些类负责在满足特定条件时，自动将所需的组件配置到Spring容器中。

![](img/affb86dce8665c6fb0a92b546807cf9b_10.png)

![](img/affb86dce8665c6fb0a92b546807cf9b_12.png)

**核心概念**：
*   **自动装配类**：例如 `WebMvcAutoConfiguration`。
*   **条件注解**：例如 `@ConditionalOnClass`， `@ConditionalOnMissingBean`。它们决定了某个自动配置类是否生效。

![](img/affb86dce8665c6fb0a92b546807cf9b_14.png)

```java
// 示例：条件注解控制配置生效
@Configuration
@ConditionalOnClass({ Servlet.class, DispatcherServlet.class })
@ConditionalOnWebApplication(type = Type.SERVLET)
public class WebMvcAutoConfiguration {
    // 自动配置逻辑
}
```

![](img/affb86dce8665c6fb0a92b546807cf9b_16.png)

这意味着，只有当我们引入了相关的依赖（例如`spring-boot-starter-web`），对应的自动配置才会被加载。这就是为什么在开始项目前，正确配置`pom.xml`文件如此重要。

## 整合Servlet

![](img/affb86dce8665c6fb0a92b546807cf9b_18.png)

了解了自动装配的原理后，本节我们来看看如何在Spring Boot中手动注册一个自定义的Servlet。

虽然Spring MVC的`@RestController`和`@RequestMapping`注解已成为主流，但Spring Boot仍然支持以Bean的形式注册原生的Servlet，这在集成某些特定库（如Druid监控）时非常有用。

![](img/affb86dce8665c6fb0a92b546807cf9b_20.png)

以下是整合Servlet的步骤：

**1. 创建自定义Servlet类**
首先，创建一个继承自`HttpServlet`的类，并使用`@WebServlet`注解标注。

![](img/affb86dce8665c6fb0a92b546807cf9b_22.png)

![](img/affb86dce8665c6fb0a92b546807cf9b_24.png)

```java
@WebServlet(name = "myServlet", urlPatterns = "/myservlet")
public class MyServlet extends HttpServlet {
    @Override
    protected void doGet(HttpServletRequest req, HttpServletResponse resp) throws ServletException, IOException {
        System.out.println("MyServlet doGet executed.");
        resp.getWriter().write("Hello from MyServlet");
    }
}
```

![](img/affb86dce8665c6fb0a92b546807cf9b_26.png)

![](img/affb86dce8665c6fb0a92b546807cf9b_28.png)

**2. 在启动类中注册Servlet Bean**
仅定义Servlet类还不够，需要将其注册为Spring容器中的一个Bean，Spring Boot才会管理它。

![](img/affb86dce8665c6fb0a92b546807cf9b_30.png)

```java
@SpringBootApplication
// 关键：启用Servlet组件扫描（也可通过注册Bean方式替代）
@ServletComponentScan
public class Application {
    public static void main(String[] args) {
        SpringApplication.run(Application.class, args);
    }

    // 方式二：通过RegistrationBean显式注册（官网推荐，更灵活）
    @Bean
    public ServletRegistrationBean<MyServlet> myServletRegistration() {
        ServletRegistrationBean<MyServlet> registration = new ServletRegistrationBean<>(new MyServlet());
        registration.addUrlMappings("/s2"); // 此处设置的URL映射会覆盖@WebServlet中的配置
        registration.setLoadOnStartup(1);
        return registration;
    }
}
```

![](img/affb86dce8665c6fb0a92b546807cf9b_32.png)

**启动应用并访问**：
启动应用后，访问 `http://localhost:8080/s2`，将在控制台看到输出，并在浏览器收到响应。

![](img/affb86dce8665c6fb0a92b546807cf9b_34.png)

![](img/affb86dce8665c6fb0a92b546807cf9b_36.png)

![](img/affb86dce8665c6fb0a92b546807cf9b_38.png)

> **注意**：通过`ServletRegistrationBean`设置的URL映射 (`/s2`) 会覆盖`@WebServlet`注解中定义的映射 (`/myservlet`)。

![](img/affb86dce8665c6fb0a92b546807cf9b_40.png)

![](img/affb86dce8665c6fb0a92b546807cf9b_42.png)

![](img/affb86dce8665c6fb0a92b546807cf9b_44.png)

## 整合Filter

![](img/affb86dce8665c6fb0a92b546807cf9b_46.png)

![](img/affb86dce8665c6fb0a92b546807cf9b_48.png)

![](img/affb86dce8665c6fb0a92b546807cf9b_50.png)

在Web应用中，过滤器（Filter）常用于执行如身份验证、日志记录、编码设置等通用任务。接下来，我们学习如何整合Filter。

![](img/affb86dce8665c6fb0a92b546807cf9b_52.png)

![](img/affb86dce8665c6fb0a92b546807cf9b_54.png)

Spring Boot整合Filter的方式与Servlet类似，同样支持注解和Bean注册两种方式。

![](img/affb86dce8665c6fb0a92b546807cf9b_56.png)

![](img/affb86dce8665c6fb0a92b546807cf9b_58.png)

![](img/affb86dce8665c6fb0a92b546807cf9b_60.png)

**1. 创建自定义Filter类**
创建一个实现`Filter`接口的类，并使用`@WebFilter`注解。

![](img/affb86dce8665c6fb0a92b546807cf9b_62.png)

```java
@WebFilter(filterName = "myFilter", urlPatterns = "/*")
public class MyFilter implements Filter {
    @Override
    public void init(FilterConfig filterConfig) throws ServletException {
        System.out.println("MyFilter initialized.");
    }

    @Override
    public void doFilter(ServletRequest request, ServletResponse response, FilterChain chain) throws IOException, ServletException {
        System.out.println("MyFilter doFilter executed.");
        // 必须调用chain.doFilter()将请求传递给下一个过滤器或Servlet
        chain.doFilter(request, response);
    }

    @Override
    public void destroy() {
        System.out.println("MyFilter destroyed.");
    }
}
```

![](img/affb86dce8665c6fb0a92b546807cf9b_64.png)

**2. 启用组件扫描或注册Filter Bean**
确保启动类上有`@ServletComponentScan`注解，或者通过`FilterRegistrationBean`注册。

![](img/affb86dce8665c6fb0a92b546807cf9b_66.png)

```java
@Bean
public FilterRegistrationBean<MyFilter> myFilterRegistration() {
    FilterRegistrationBean<MyFilter> registration = new FilterRegistrationBean<>();
    registration.setFilter(new MyFilter());
    registration.addUrlPatterns("/*");
    registration.setOrder(1); // 设置过滤器执行顺序，值越小优先级越高
    return registration;
}
```

**访问测试**：
启动应用后，访问任何路径（如`http://localhost:8080/hello`），在控制台都会看到过滤器的初始化、执行和销毁（正常关闭时）日志。

![](img/affb86dce8665c6fb0a92b546807cf9b_68.png)

> **提示**：过滤器链（Filter Chain）按注册顺序执行。`chain.doFilter()`是推动请求向下传递的关键。

![](img/affb86dce8665c6fb0a92b546807cf9b_70.png)

![](img/affb86dce8665c6fb0a92b546807cf9b_72.png)

## 整合Listener

监听器（Listener）用于监听ServletContext、HttpSession等域对象的创建、销毁及属性变更事件。常用于实现在线人数统计、应用初始化加载等功能。

![](img/affb86dce8665c6fb0a92b546807cf9b_74.png)

![](img/affb86dce8665c6fb0a92b546807cf9b_76.png)

下面我们以实现一个简单的在线人数统计为例。

![](img/affb86dce8665c6fb0a92b546807cf9b_78.png)

![](img/affb86dce8665c6fb0a92b546807cf9b_80.png)

![](img/affb86dce8665c6fb0a92b546807cf9b_82.png)

![](img/affb86dce8665c6fb0a92b546807cf9b_84.png)

**1. 创建自定义Listener类**
创建一个实现`HttpSessionListener`接口的类。

![](img/affb86dce8665c6fb0a92b546807cf9b_86.png)

![](img/affb86dce8665c6fb0a92b546807cf9b_88.png)

```java
public class MySessionListener implements HttpSessionListener {
    private static int onlineCount = 0;

    @Override
    public void sessionCreated(HttpSessionEvent se) {
        onlineCount++;
        System.out.println("Session created. Online: " + onlineCount);
        se.getSession().getServletContext().setAttribute("onlineCount", onlineCount);
    }

    @Override
    public void sessionDestroyed(HttpSessionEvent se) {
        onlineCount--;
        System.out.println("Session destroyed. Online: " + onlineCount);
        se.getSession().getServletContext().setAttribute("onlineCount", onlineCount);
    }
}
```

![](img/affb86dce8665c6fb0a92b546807cf9b_90.png)

![](img/affb86dce8665c6fb0a92b546807cf9b_92.png)

**2. 注册Listener Bean**
在配置类或启动类中，将监听器注册为Bean。

```java
@Bean
public ServletListenerRegistrationBean<MySessionListener> myListenerRegistration() {
    ServletListenerRegistrationBean<MySessionListener> registration = new ServletListenerRegistrationBean<>();
    registration.setListener(new MySessionListener());
    return registration;
}
```

![](img/affb86dce8665c6fb0a92b546807cf9b_94.png)

**3. 在Controller中获取在线人数**
创建一个Controller来展示在线人数。

![](img/affb86dce8665c6fb0a92b546807cf9b_96.png)

![](img/affb86dce8665c6fb0a92b546807cf9b_98.png)

![](img/affb86dce8665c6fb0a92b546807cf9b_100.png)

```java
@RestController
public class StatusController {
    @GetMapping("/online")
    public String onlineCount(HttpServletRequest request) {
        Integer count = (Integer) request.getServletContext().getAttribute("onlineCount");
        return "Current online users: " + (count != null ? count : 0);
    }

    @GetMapping("/login")
    public String login(HttpSession session) {
        // 创建Session，触发Listener的sessionCreated方法
        session.setAttribute("user", "testUser");
        return "Login success.";
    }
}
```

![](img/affb86dce8665c6fb0a92b546807cf9b_102.png)

**访问测试**：
1.  访问 `http://localhost:8080/login` 模拟登录（创建Session）。
2.  访问 `http://localhost:8080/online` 查看当前在线人数。
3.  打开新的浏览器窗口（或隐私窗口）再次访问`/login`，观察在线人数增加。
4.  等待Session超时或手动使Session失效，观察在线人数减少。

![](img/affb86dce8665c6fb0a92b546807cf9b_104.png)

## 静态资源映射

![](img/affb86dce8665c6fb0a92b546807cf9b_106.png)

![](img/affb86dce8665c6fb0a92b546807cf9b_108.png)

在整合了基本的Servlet组件后，我们还需要了解Spring Boot如何处理静态资源（如HTML、CSS、JS、图片）。

![](img/affb86dce8665c6fb0a92b546807cf9b_110.png)

![](img/affb86dce8665c6fb0a92b546807cf9b_112.png)

默认情况下，Spring Boot会自动从Classpath下的以下目录中提供静态资源：
*   `/static`
*   `/public`
*   `/resources`
*   `/META-INF/resources`

![](img/affb86dce8665c6fb0a92b546807cf9b_114.png)

![](img/affb86dce8665c6fb0a92b546807cf9b_116.png)

其原理在`WebMvcAutoConfiguration`类中通过`addResourceHandlers`方法配置。当我们访问一个URL，如果DispatcherServlet没有找到对应的处理器，就会转向这些静态资源目录查找。

![](img/affb86dce8665c6fb0a92b546807cf9b_118.png)

![](img/affb86dce8665c6fb0a92b546807cf9b_120.png)

你可以在`src/main/resources/`下创建上述任意目录，并将静态文件放入其中。例如，将`index.html`放入`src/main/resources/static/`，即可通过`http://localhost:8080/index.html`访问。

![](img/affb86dce8665c6fb0a92b546807cf9b_122.png)

## 总结

![](img/affb86dce8665c6fb0a92b546807cf9b_124.png)

本节课我们一起学习了Spring Boot与传统Java Web组件的整合。
1.  **回顾了自动装配原理**，理解了条件装配是Spring Boot智能配置的基础。
2.  **实践了Servlet的整合**，掌握了通过`@ServletComponentScan`和`ServletRegistrationBean`两种方式注册自定义Servlet。
3.  **实践了Filter的整合**，了解了过滤器链的概念及其在请求处理流程中的作用。
4.  **实践了Listener的整合**，通过会话监听器实现了简单的在线人数统计功能。
5.  **了解了静态资源映射**，知道了Spring Boot默认的静态文件存放位置。

![](img/affb86dce8665c6fb0a92b546807cf9b_126.png)

这些知识虽然看似基础，但对于深入理解Spring Boot的Web支持以及后续集成第三方库至关重要。