# 183：SpringBoot如何解决跨域问题 🚀

在本节课中，我们将学习SpringBoot如何解决跨域问题。这是一个在面试中，特别是针对中高级Java开发工程师（薪资范围15-25K）时经常被考察的经典问题。我们将从跨域的概念入手，分析几种常见的解决方案，并重点讲解在SpringBoot项目中的最佳实践。

## 什么是跨域问题？🔍

跨域问题源于浏览器的同源策略，该策略限制了来自不同源（协议、域名、端口任一不同）的脚本进行交互。这在构建前后端分离或微服务架构的应用时是一个常见挑战。

上一节我们介绍了跨域问题的来源，本节中我们来看看具体的解决方案。

## 常见的跨域解决方案

解决跨域问题主要有三种手段，各有其适用场景和限制。

### 1. 前端解决方案：JSONP

JSONP是一种利用`<script>`标签没有跨域限制的特性来实现的前端解决方案。
*   **原理**：通过动态创建`<script>`标签，其`src`属性指向目标地址并附带一个回调函数名作为参数。服务器返回的数据会被包裹在这个回调函数的调用中。
*   **局限性**：JSONP只能发送**GET**请求，无法支持POST、PUT等其他类型的HTTP方法。这在构建RESTful风格的微服务时显得不够灵活。

![](img/b03e25d210ee869dc5965ff633a07b45_1.png)

### 2. 后端解决方案：CORS

CORS（Cross-Origin Resource Sharing，跨域资源共享）是W3C标准，属于后端解决方案。它通过服务器端设置一系列HTTP响应头来告诉浏览器允许来自特定源的请求访问资源。
*   **优势**：支持所有类型的HTTP方法（GET, POST, PUT, DELETE等），是当前最主流、最规范的解决方案。
*   **实现**：在Spring框架中，无论是传统的SSM项目还是SpringBoot项目，都可以通过配置CORS规则来解决跨域。

### 3. 网关层解决方案

在微服务架构中，如果使用了API网关（如Spring Cloud Gateway），可以在网关层统一配置CORS规则。这样，所有进入后端服务的请求都先由网关处理跨域，后端微服务本身则无需再关心此问题，实现了配置的统一和简化。

## 在SpringBoot中配置CORS 🛠️

在传统的Spring MVC项目中，我们可能在`web.xml`中配置过滤器来处理CORS。而在SpringBoot中，过程更加简化。我们可以通过实现`WebMvcConfigurer`接口并重写其`addCorsMappings`方法来全局配置CORS规则。

以下是配置CORS的一个标准示例代码：

```java
import org.springframework.context.annotation.Configuration;
import org.springframework.web.servlet.config.annotation.CorsRegistry;
import org.springframework.web.servlet.config.annotation.WebMvcConfigurer;

@Configuration
public class CorsConfig implements WebMvcConfigurer {

    @Override
    public void addCorsMappings(CorsRegistry registry) {
        registry.addMapping("/**") // 匹配所有路径
                .allowedOrigins("http://localhost:8080") // 允许的源，可以配置多个
                .allowedMethods("GET", "POST", "PUT", "DELETE", "OPTIONS") // 允许的HTTP方法
                .allowedHeaders("*") // 允许的请求头
                .allowCredentials(true) // 是否允许发送Cookie
                .maxAge(3600); // 预检请求的缓存时间（秒）
    }
}
```

![](img/b03e25d210ee869dc5965ff633a07b45_3.png)

**代码解析**：
*   `addMapping(“/**”)`: 表示对项目中所有接口路径生效。
*   `allowedOrigins(“http://localhost:8080”)`: 允许来自`http://localhost:8080`这个源的请求。可以设置为`“*”`来允许所有源，但在生产环境中建议指定具体域名。
*   `allowedMethods(…)`: 明确允许的请求方法，涵盖了RESTful API常用的方法。
*   `allowedHeaders(“*”)`: 允许所有的请求头。
*   `allowCredentials(true)`: 允许跨域请求携带认证信息（如Cookie）。
*   `maxAge(3600)`: 浏览器对预检请求（OPTIONS）结果的缓存时间，单位为秒。

将这段配置代码加入到你的SpringBoot项目中，即可解决绝大部分的跨域访问问题。

![](img/b03e25d210ee869dc5965ff633a07b45_5.png)

## 总结 📚

本节课中我们一起学习了SpringBoot如何解决跨域问题。我们首先了解了跨域问题的成因，然后对比了JSONP、CORS和网关层三种解决方案的优缺点。最后，我们重点掌握了在SpringBoot项目中，通过实现`WebMvcConfigurer`接口并配置`CorsRegistry`来启用CORS的标准方法。记住，对于现代Web应用，使用CORS是解决跨域问题最推荐、最规范的方式。