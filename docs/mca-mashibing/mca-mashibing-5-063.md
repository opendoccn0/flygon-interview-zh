# 063：SpringMVC的扩展

![](img/56f87162e1670db1a96bda30d6937a67_0.png)

在本节课中，我们将要学习Spring Boot如何对Spring MVC进行自动配置，以及如何在不完全接管Spring MVC的情况下，进行自定义扩展。

## Spring Boot对Spring MVC的自动配置

![](img/56f87162e1670db1a96bda30d6937a67_2.png)

Spring Boot为大多数Spring MVC应用提供了开箱即用的自动配置。上一节我们介绍了Spring Boot的自动配置原理，本节中我们来看看它对Spring MVC的具体配置。

![](img/56f87162e1670db1a96bda30d6937a67_4.png)

![](img/56f87162e1670db1a96bda30d6937a67_6.png)

以下是Spring Boot自动配置的主要功能：

![](img/56f87162e1670db1a96bda30d6937a67_8.png)

![](img/56f87162e1670db1a96bda30d6937a67_10.png)

*   **视图解析器**：自动配置了`ViewResolver`，用于根据控制器方法的返回值解析视图。
*   **静态资源支持**：支持服务静态资源，并对WebJars提供支持。
*   **类型转换与格式化**：自动注册`Converter`（转换器）和`Formatter`（格式化器），用于处理请求参数到Java Bean的绑定，例如字符串到日期格式的转换。
*   **HTTP消息转换**：支持`HttpMessageConverter`，用于HTTP请求和响应的数据转换（如JSON）。
*   **错误处理**：提供了默认的错误代码生成与处理规则。
*   **首页与图标**：支持静态的`index.html`作为首页，以及自定义的`favicon.ico`图标。
*   **数据绑定**：自动使用`ConfigurableWebBindingInitializer`，将请求数据绑定到Java Bean中。

![](img/56f87162e1670db1a96bda30d6937a67_12.png)

这些配置都定义在Spring Boot的自动配置类中。例如，视图解析器的配置可以在`WebMvcAutoConfiguration`类中找到。这些配置通常带有条件注解（如`@ConditionalOnMissingBean`），意味着只有在用户没有提供自定义Bean时才会生效。

## 自定义视图解析器

上一节我们介绍了Spring Boot自动配置的视图解析器，本节中我们来看看如何自定义一个视图解析器。

通过分析Spring MVC源码可知，Spring Boot启动时会在容器中查找所有`ViewResolver`类型的Bean。因此，如果我们想添加一个自定义的视图解析器，只需将其声明为一个Bean并放入容器即可。

以下是自定义视图解析器的步骤：

![](img/56f87162e1670db1a96bda30d6937a67_14.png)

1.  创建一个实现`ViewResolver`接口的类。
2.  将该类通过`@Bean`注解声明，使其被Spring容器管理。

![](img/56f87162e1670db1a96bda30d6937a67_16.png)

![](img/56f87162e1670db1a96bda30d6937a67_18.png)

```java
@Configuration
public class MyMvcConfig {

    @Bean
    public ViewResolver myViewResolver() {
        return new MyViewResolver();
    }

    private static class MyViewResolver implements ViewResolver {
        @Override
        public View resolveViewName(String viewName, Locale locale) throws Exception {
            // 自定义视图解析逻辑
            return null;
        }
    }
}
```

![](img/56f87162e1670db1a96bda30d6937a67_20.png)

![](img/56f87162e1670db1a96bda30d6937a67_22.png)

![](img/56f87162e1670db1a96bda30d6937a67_24.png)

一般情况下，我们不需要自定义视图解析器，因为Spring MVC提供的默认解析器已能满足大部分需求。只有在默认解析器无法满足特定场景（如集成特殊的模板引擎）时，才需要考虑自定义。

![](img/56f87162e1670db1a96bda30d6937a67_26.png)

![](img/56f87162e1670db1a96bda30d6937a67_28.png)

![](img/56f87162e1670db1a96bda30d6937a67_30.png)

## 扩展MVC配置（保留默认功能）

![](img/56f87162e1670db1a96bda30d6937a67_32.png)

![](img/56f87162e1670db1a96bda30d6937a67_34.png)

![](img/56f87162e1670db1a96bda30d6937a67_36.png)

![](img/56f87162e1670db1a96bda30d6937a67_38.png)

![](img/56f87162e1670db1a96bda30d6937a67_40.png)

如果你想保留Spring Boot提供的所有MVC功能，同时需要添加一些额外的配置（如拦截器、格式化器、视图控制器），应该怎么做呢？

![](img/56f87162e1670db1a96bda30d6937a67_42.png)

![](img/56f87162e1670db1a96bda30d6937a67_44.png)

![](img/56f87162e1670db1a96bda30d6937a67_46.png)

![](img/56f87162e1670db1a96bda30d6937a67_48.png)

![](img/56f87162e1670db1a96bda30d6937a67_50.png)

**关键点**：你可以添加自己的配置类，并实现`WebMvcConfigurer`接口。**注意，不要使用`@EnableWebMvc`注解**，因为该注解会全面接管Spring MVC配置，导致Spring Boot的默认配置失效。

![](img/56f87162e1670db1a96bda30d6937a67_52.png)

![](img/56f87162e1670db1a96bda30d6937a67_54.png)

![](img/56f87162e1670db1a96bda30d6937a67_56.png)

以下是添加一个视图控制器的示例：

![](img/56f87162e1670db1a96bda30d6937a67_58.png)

![](img/56f87162e1670db1a96bda30d6937a67_60.png)

![](img/56f87162e1670db1a96bda30d6937a67_61.png)

![](img/56f87162e1670db1a96bda30d6937a67_63.png)

![](img/56f87162e1670db1a96bda30d6937a67_65.png)

1.  创建一个配置类，实现`WebMvcConfigurer`接口。
2.  使用`@Configuration`注解标记该类。
3.  重写`addViewControllers`方法，添加视图映射规则。

![](img/56f87162e1670db1a96bda30d6937a67_67.png)

![](img/56f87162e1670db1a96bda30d6937a67_69.png)

![](img/56f87162e1670db1a96bda30d6937a67_71.png)

![](img/56f87162e1670db1a96bda30d6937a67_73.png)

```java
@Configuration
public class MyWebConfig implements WebMvcConfigurer {

    @Override
    public void addViewControllers(ViewControllerRegistry registry) {
        // 将 "/msb" 请求映射到名为 "hello" 的视图
        registry.addViewController("/msb").setViewName("hello");
    }
}
```

![](img/56f87162e1670db1a96bda30d6937a67_75.png)

![](img/56f87162e1670db1a96bda30d6937a67_76.png)

![](img/56f87162e1670db1a96bda30d6937a67_78.png)

![](img/56f87162e1670db1a96bda30d6937a67_80.png)

同时，你需要确保项目包含了模板引擎依赖（如Thymeleaf），并创建对应的视图文件（例如`src/main/resources/templates/hello.html`）。这样，访问`/msb`路径时，就会渲染`hello.html`页面。

![](img/56f87162e1670db1a96bda30d6937a67_82.png)

![](img/56f87162e1670db1a96bda30d6937a67_83.png)

![](img/56f87162e1670db1a96bda30d6937a67_85.png)

## 总结

![](img/56f87162e1670db1a96bda30d6937a67_87.png)

![](img/56f87162e1670db1a96bda30d6937a67_89.png)

![](img/56f87162e1670db1a96bda30d6937a67_91.png)

![](img/56f87162e1670db1a96bda30d6937a67_93.png)

本节课中我们一起学习了Spring Boot对Spring MVC的扩展支持。

![](img/56f87162e1670db1a96bda30d6937a67_95.png)

![](img/56f87162e1670db1a96bda30d6937a67_97.png)

![](img/56f87162e1670db1a96bda30d6937a67_99.png)

*   我们首先了解了Spring Boot为MVC提供的默认自动配置，包括视图解析、静态资源处理等功能。
*   接着，我们学习了如何通过向容器添加Bean的方式，来自定义视图解析器。
*   最后，我们掌握了**在不禁用默认配置的前提下**，通过实现`WebMvcConfigurer`接口来扩展MVC功能（如添加视图控制器）的正确方法，并特别强调了避免使用`@EnableWebMvc`注解的重要性。

![](img/56f87162e1670db1a96bda30d6937a67_101.png)

![](img/56f87162e1670db1a96bda30d6937a67_103.png)

![](img/56f87162e1670db1a96bda30d6937a67_105.png)

通过本课的学习，你应该能够在充分利用Spring Boot便利性的同时，灵活地对Spring MVC进行定制化扩展。