# 060：SpringBoot整合Servlet 🚀

![](img/10d5b41c68fa0355b689b6ae82a88d63_0.png)

![](img/10d5b41c68fa0355b689b6ae82a88d63_2.png)

在本节课中，我们将要学习SpringBoot如何整合传统的Servlet组件。虽然现代SpringBoot应用更多地使用`@RestController`等注解，但理解如何整合Servlet、Filter和Listener对于处理遗留代码或特定场景（如集成第三方监控组件）仍然非常重要。我们将通过简单的代码示例，演示如何将这些组件注册到SpringBoot的内嵌容器中。

![](img/10d5b41c68fa0355b689b6ae82a88d63_4.png)

## 概述

SpringBoot极大地简化了Web应用程序的开发。它内嵌了Tomcat等Servlet容器，使得开发者无需部署WAR文件即可运行应用。官网明确指出，SpringBoot非常适合Web应用开发，通常只需引入`spring-boot-starter-web`模块即可。

![](img/10d5b41c68fa0355b689b6ae82a88d63_6.png)

其核心原理之一是**自动装配（Auto Configuration）**。在`spring.factories`文件中，有一系列以`AutoConfiguration`结尾的类，它们根据类路径下的依赖（即pom.xml中的配置）来决定是否进行自动装配。这通过`@Conditional`系列注解实现条件判断。因此，配置好项目依赖是启动项目的第一步。

![](img/10d5b41c68fa0355b689b6ae82a88d63_8.png)

![](img/10d5b41c68fa0355b689b6ae82a88d63_10.png)

从技术发展历程看，Web开发经历了JSP、Servlet、SSH、SSM到SpringBoot的演变。学习Servlet整合有助于理解框架的演进和底层原理。

![](img/10d5b41c68fa0355b689b6ae82a88d63_12.png)

![](img/10d5b41c68fa0355b689b6ae82a88d63_14.png)

## 整合Servlet

上一节我们介绍了SpringBoot Web开发的基本概念，本节中我们来看看如何整合一个自定义的Servlet。

![](img/10d5b41c68fa0355b689b6ae82a88d63_16.png)

### 1. 创建Servlet类

![](img/10d5b41c68fa0355b689b6ae82a88d63_18.png)

首先，我们需要创建一个继承自`HttpServlet`的类，并使用`@WebServlet`注解进行配置。

![](img/10d5b41c68fa0355b689b6ae82a88d63_20.png)

```java
@WebServlet(name = "myServlet", urlPatterns = "/srv")
public class MyServlet extends HttpServlet {
    @Override
    protected void doGet(HttpServletRequest req, HttpServletResponse resp) throws ServletException, IOException {
        System.out.println("Servlet doGet method executed.");
        resp.getWriter().write("Hello from Servlet");
    }
}
```
*   `@WebServlet`：声明该类为一个Servlet。
*   `name`：指定Servlet名称。
*   `urlPatterns`：定义该Servlet处理的请求路径。

### 2. 注册Servlet到Spring容器

![](img/10d5b41c68fa0355b689b6ae82a88d63_22.png)

仅定义Servlet还不够，我们需要将其注册为Spring Bean，SpringBoot才能管理它。在SpringBoot启动类中，通过`@ServletComponentScan`注解并配合一个`ServletRegistrationBean`来完成注册。

![](img/10d5b41c68fa0355b689b6ae82a88d63_24.png)

![](img/10d5b41c68fa0355b689b6ae82a88d63_26.png)

![](img/10d5b41c68fa0355b689b6ae82a88d63_28.png)

```java
@SpringBootApplication
@ServletComponentScan // 扫描@WebServlet等注解
public class SpringBootWebApplication {
    public static void main(String[] args) {
        SpringApplication.run(SpringBootWebApplication.class, args);
    }

    @Bean // 将Servlet注册为Bean是更推荐的方式，提供了完全的控制权
    public ServletRegistrationBean<MyServlet> getServletRegistrationBean() {
        ServletRegistrationBean<MyServlet> bean = new ServletRegistrationBean<>(new MyServlet(), "/srv");
        bean.setLoadOnStartup(1);
        return bean;
    }
}
```
*   `@ServletComponentScan`：启用对`@WebServlet`、`@WebFilter`、`@WebListener`注解的扫描。但官网更推荐使用`RegistrationBean`进行显式注册。
*   `ServletRegistrationBean`：用于将Servlet包装成Spring Bean并注册到内嵌容器。
    *   构造函数参数：Servlet实例和其映射的URL路径。
    *   `setLoadOnStartup(1)`：设置Servlet的启动加载顺序。

![](img/10d5b41c68fa0355b689b6ae82a88d63_30.png)

![](img/10d5b41c68fa0355b689b6ae82a88d63_32.png)

**注意**：如果通过`ServletRegistrationBean`指定了URL映射（如`"/srv2"`），那么`@WebServlet`注解中定义的`urlPatterns`将不再生效。

![](img/10d5b41c68fa0355b689b6ae82a88d63_34.png)

启动应用后，访问 `http://localhost:8080/srv` 即可看到Servlet的响应。

![](img/10d5b41c68fa0355b689b6ae82a88d63_36.png)

![](img/10d5b41c68fa0355b689b6ae82a88d63_38.png)

![](img/10d5b41c68fa0355b689b6ae82a88d63_40.png)

![](img/10d5b41c68fa0355b689b6ae82a88d63_42.png)

## 整合过滤器（Filter）

![](img/10d5b41c68fa0355b689b6ae82a88d63_44.png)

![](img/10d5b41c68fa0355b689b6ae82a88d63_46.png)

在Web应用中，过滤器常用于执行如身份验证、日志记录、编码设置等通用任务。下面我们看看如何在SpringBoot中整合Filter。

![](img/10d5b41c68fa0355b689b6ae82a88d63_48.png)

![](img/10d5b41c68fa0355b689b6ae82a88d63_50.png)

![](img/10d5b41c68fa0355b689b6ae82a88d63_52.png)

### 创建Filter类

![](img/10d5b41c68fa0355b689b6ae82a88d63_54.png)

![](img/10d5b41c68fa0355b689b6ae82a88d63_56.png)

![](img/10d5b41c68fa0355b689b6ae82a88d63_58.png)

![](img/10d5b41c68fa0355b689b6ae82a88d63_60.png)

以下是创建一个简单过滤器的步骤：

![](img/10d5b41c68fa0355b689b6ae82a88d63_62.png)

```java
@WebFilter(filterName = "myFilter", urlPatterns = "/*")
public class MyFilter implements Filter {
    @Override
    public void init(FilterConfig filterConfig) throws ServletException {
        System.out.println("Filter initialized.");
    }

    @Override
    public void doFilter(ServletRequest request, ServletResponse response, FilterChain chain) throws IOException, ServletException {
        System.out.println("Filter executing...");
        // 执行后续过滤器或Servlet
        chain.doFilter(request, response);
    }

    @Override
    public void destroy() {
        System.out.println("Filter destroyed.");
    }
}
```
*   `@WebFilter`：声明该类为一个过滤器。
*   `urlPatterns = "/*"`：表示该过滤器会拦截所有请求。
*   `FilterChain`：过滤器链，调用`chain.doFilter()`方法将请求传递给链中的下一个过滤器或最终的Servlet。

![](img/10d5b41c68fa0355b689b6ae82a88d63_64.png)

与Servlet类似，也需要在启动类使用`@ServletComponentScan`或通过`FilterRegistrationBean`进行注册。使用`FilterRegistrationBean`可以更灵活地控制多个过滤器的执行顺序（通过`setOrder`方法）。

![](img/10d5b41c68fa0355b689b6ae82a88d63_66.png)

## 整合监听器（Listener）

监听器用于监听ServletContext、HttpSession等对象的创建、销毁及属性变更事件。常用于统计在线人数、初始化应用信息等场景。

![](img/10d5b41c68fa0355b689b6ae82a88d63_68.png)

![](img/10d5b41c68fa0355b689b6ae82a88d63_70.png)

![](img/10d5b41c68fa0355b689b6ae82a88d63_72.png)

### 创建监听器类

以下是一个统计在线人数的Session监听器示例：

![](img/10d5b41c68fa0355b689b6ae82a88d63_74.png)

![](img/10d5b41c68fa0355b689b6ae82a88d63_76.png)

```java
public class MyListener implements HttpSessionListener {
    private int onlineCount = 0;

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

![](img/10d5b41c68fa0355b689b6ae82a88d63_78.png)

![](img/10d5b41c68fa0355b689b6ae82a88d63_80.png)

![](img/10d5b41c68fa0355b689b6ae82a88d63_82.png)

![](img/10d5b41c68fa0355b689b6ae82a88d63_84.png)

![](img/10d5b41c68fa0355b689b6ae82a88d63_86.png)

### 注册监听器

![](img/10d5b41c68fa0355b689b6ae82a88d63_88.png)

同样，需要在配置类中将其注册为Bean：

![](img/10d5b41c68fa0355b689b6ae82a88d63_90.png)

![](img/10d5b41c68fa0355b689b6ae82a88d63_92.png)

```java
@Bean
public ServletListenerRegistrationBean<MyListener> getServletListenerRegistrationBean() {
    ServletListenerRegistrationBean<MyListener> bean = new ServletListenerRegistrationBean<>();
    bean.setListener(new MyListener());
    return bean;
}
```

![](img/10d5b41c68fa0355b689b6ae82a88d63_94.png)

为了测试效果，可以在一个Controller中创建Session并读取在线人数：

![](img/10d5b41c68fa0355b689b6ae82a88d63_96.png)

![](img/10d5b41c68fa0355b689b6ae82a88d63_98.png)

```java
@RestController
public class TestController {
    @RequestMapping("/hello")
    public String hello(HttpSession session) {
        session.setAttribute("user", "testUser"); // 创建Session
        Integer count = (Integer) session.getServletContext().getAttribute("onlineCount");
        return "Online users: " + count;
    }
}
```
访问 `http://localhost:8080/hello`，监听器便会工作。

![](img/10d5b41c68fa0355b689b6ae82a88d63_100.png)

![](img/10d5b41c68fa0355b689b6ae82a88d63_102.png)

![](img/10d5b41c68fa0355b689b6ae82a88d63_104.png)

## 静态资源映射 🔧

![](img/10d5b41c68fa0355b689b6ae82a88d63_106.png)

![](img/10d5b41c68fa0355b689b6ae82a88d63_108.png)

在传统的Web项目中，静态资源（如HTML、CSS、JS、图片）通常放在`WEB-INF`或`webapp`目录下。SpringBoot没有这个目录结构，那么静态资源该放在哪里呢？

![](img/10d5b41c68fa0355b689b6ae82a88d63_110.png)

![](img/10d5b41c68fa0355b689b6ae82a88d63_112.png)

SpringBoot默认会在以下classpath路径中查找静态资源：
*   `/static`
*   `/public`
*   `/resources`
*   `/META-INF/resources`

![](img/10d5b41c68fa0355b689b6ae82a88d63_114.png)

![](img/10d5b41c68fa0355b689b6ae82a88d63_116.png)

当创建SpringBoot项目时，`src/main/resources`目录下会自动生成`/static`目录。你可以直接将静态文件放入上述任何一个目录中。例如，在`/static`目录下放置一个`index.html`文件，启动应用后即可通过 `http://localhost:8080/index.html` 访问。

![](img/10d5b41c68fa0355b689b6ae82a88d63_118.png)

![](img/10d5b41c68fa0355b689b6ae82a88d63_120.png)

![](img/10d5b41c68fa0355b689b6ae82a88d63_122.png)

其背后的原理是`WebMvcAutoConfiguration`类中的自动配置，它添加了一个`ResourceHttpRequestHandler`来处理对这些路径的静态资源请求。

![](img/10d5b41c68fa0355b689b6ae82a88d63_124.png)

![](img/10d5b41c68fa0355b689b6ae82a88d63_126.png)

## 总结

![](img/10d5b41c68fa0355b689b6ae82a88d63_128.png)

本节课中我们一起学习了SpringBoot整合传统Servlet组件的方法。
1.  **整合Servlet**：通过继承`HttpServlet`并使用`@WebServlet`注解，或更推荐地使用`ServletRegistrationBean`进行Bean注册。
2.  **整合过滤器（Filter）**：实现`Filter`接口，使用`@WebFilter`注解或`FilterRegistrationBean`注册，用于在请求处理前后执行通用逻辑。
3.  **整合监听器（Listener）**：实现相应的监听器接口（如`HttpSessionListener`），使用`ServletListenerRegistrationBean`注册，用于监听Web应用中的各种事件。
4.  **静态资源处理**：SpringBoot提供了默认的静态资源映射路径（`/static`, `/public`等），简化了前端资源的部署。

![](img/10d5b41c68fa0355b689b6ae82a88d63_130.png)

虽然在实际的SpringBoot开发中直接使用Servlet的情况变少，但掌握这些整合方式对于深入理解Web请求处理流程、维护旧项目或实现某些特定功能（如集成Druid监控）非常有帮助。