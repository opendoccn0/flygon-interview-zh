# 066：Spring MVC的扩展 🚀

![](img/9d812f5d27c30643b68ca7a64efebe3d_0.png)

在本节课中，我们将要学习Spring Boot对Spring MVC的自动配置以及如何进行自定义扩展。我们将了解Spring Boot自动集成了哪些MVC组件，并学习如何在不完全接管配置的情况下，添加自己的视图解析器、视图控制器等。

## 概述

![](img/9d812f5d27c30643b68ca7a64efebe3d_2.png)

Spring Boot为Spring MVC应用提供了开箱即用的自动配置，涵盖了视图解析、静态资源处理、数据绑定等常见功能。然而，有时我们需要在保留这些便利功能的同时，进行一些自定义配置。本节将介绍如何实现这种扩展。

![](img/9d812f5d27c30643b68ca7a64efebe3d_4.png)

![](img/9d812f5d27c30643b68ca7a64efebe3d_6.png)

![](img/9d812f5d27c30643b68ca7a64efebe3d_8.png)

## Spring Boot MVC的自动配置

![](img/9d812f5d27c30643b68ca7a64efebe3d_10.png)

上一节我们介绍了Web场景的自动配置，本节中我们来看看Spring Boot为MVC具体集成了哪些功能。

![](img/9d812f5d27c30643b68ca7a64efebe3d_12.png)

Spring Boot的自动配置类 `WebMvcAutoConfiguration` 为大多数Spring MVC应用提供了默认配置。它自动配置了以下核心组件：

以下是Spring Boot自动配置的主要MVC功能列表：

*   **视图解析器**：自动配置了 `InternalResourceViewResolver` 等视图解析器Bean。
*   **静态资源支持**：支持对静态资源（如CSS、JavaScript、图片）的访问，并提供了WebJars支持。
*   **转换器与格式化器**：自动注册 `Converter`（转换器）和 `Formatter`（格式化器）。`Converter` 用于将前端字符串参数转换为后端实体对象；`Formatter` 则用于处理特定格式的数据，如日期。
    *   **示例公式**：`String (前端) -> Converter -> Object (后端实体)`
*   **HTTP消息转换**：支持 `HttpMessageConverter`，用于转换HTTP请求和响应。
*   **错误处理**：自动配置了默认的错误页面生成规则。
*   **数据绑定**：自动将请求参数绑定到控制器方法的JavaBean参数中。

这些配置生效的前提是满足 `@ConditionalOnBean`、`@ConditionalOnMissingBean` 等条件注解的要求。这意味着，只有当容器中不存在用户自定义的同类Bean时，Spring Boot的默认配置才会生效。

## 自定义视图解析器

![](img/9d812f5d27c30643b68ca7a64efebe3d_14.png)

上一节我们介绍了Spring Boot自动配置的视图解析器，本节中我们来看看如何自定义一个视图解析器。

![](img/9d812f5d27c30643b68ca7a64efebe3d_16.png)

![](img/9d812f5d27c30643b68ca7a64efebe3d_18.png)

Spring MVC处理视图时，会从容器中查找所有 `ViewResolver` 类型的Bean。因此，我们可以通过向容器中添加自定义的视图解析器Bean来实现扩展。

![](img/9d812f5d27c30643b68ca7a64efebe3d_20.png)

![](img/9d812f5d27c30643b68ca7a64efebe3d_22.png)

![](img/9d812f5d27c30643b68ca7a64efebe3d_24.png)

![](img/9d812f5d27c30643b68ca7a64efebe3d_26.png)

以下是自定义视图解析器的步骤：

![](img/9d812f5d27c30643b68ca7a64efebe3d_28.png)

![](img/9d812f5d27c30643b68ca7a64efebe3d_30.png)

![](img/9d812f5d27c30643b68ca7a64efebe3d_32.png)

![](img/9d812f5d27c30643b68ca7a64efebe3d_34.png)

1.  创建一个实现 `ViewResolver` 接口的类。
2.  将该类通过 `@Bean` 注解声明，并注册到Spring容器中。

![](img/9d812f5d27c30643b68ca7a64efebe3d_36.png)

![](img/9d812f5d27c30643b68ca7a64efebe3d_38.png)

![](img/9d812f5d27c30643b68ca7a64efebe3d_40.png)

![](img/9d812f5d27c30643b68ca7a64efebe3d_42.png)

**示例代码**：
```java
@Configuration
public class MyMvcConfig {

    @Bean
    public ViewResolver myViewResolver() {
        return new MyViewResolver();
    }

    // 自定义视图解析器实现
    private static class MyViewResolver implements ViewResolver {
        @Override
        public View resolveViewName(String viewName, Locale locale) throws Exception {
            // 自定义视图解析逻辑
            return null;
        }
    }
}
```
当Spring Boot检测到容器中存在用户自定义的 `ViewResolver` Bean时，它会将其与其他视图解析器组合起来工作。通常情况下，我们不需要自定义视图解析器，除非默认实现无法满足特定需求。

![](img/9d812f5d27c30643b68ca7a64efebe3d_44.png)

![](img/9d812f5d27c30643b68ca7a64efebe3d_46.png)

![](img/9d812f5d27c30643b68ca7a64efebe3d_48.png)

![](img/9d812f5d27c30643b68ca7a64efebe3d_50.png)

![](img/9d812f5d27c30643b68ca7a64efebe3d_52.png)

![](img/9d812f5d27c30643b68ca7a64efebe3d_53.png)

## 全面接管MVC配置（谨慎使用）

![](img/9d812f5d27c30643b68ca7a64efebe3d_55.png)

![](img/9d812f5d27c30643b68ca7a64efebe3d_57.png)

![](img/9d812f5d27c30643b68ca7a64efebe3d_59.png)

![](img/9d812f5d27c30643b68ca7a64efebe3d_61.png)

如果你想在保留Spring Boot MVC所有功能的基础上，额外添加一些MVC配置（如拦截器、格式化器、视图控制器），你可以添加自己的配置类。

![](img/9d812f5d27c30643b68ca7a64efebe3d_63.png)

![](img/9d812f5d27c30643b68ca7a64efebe3d_65.png)

![](img/9d812f5d27c30643b68ca7a64efebe3d_66.png)

![](img/9d812f5d27c30643b68ca7a64efebe3d_68.png)

![](img/9d812f5d27c30643b68ca7a64efebe3d_70.png)

**重要原则**：你的配置类需要实现 `WebMvcConfigurer` 接口，并且**不能**使用 `@EnableWebMvc` 注解。如果使用了 `@EnableWebMvc` 注解，意味着你将完全接管MVC配置，Spring Boot的所有默认配置都会失效。

![](img/9d812f5d27c30643b68ca7a64efebe3d_72.png)

![](img/9d812f5d27c30643b68ca7a64efebe3d_74.png)

![](img/9d812f5d27c30643b68ca7a64efebe3d_76.png)

![](img/9d812f5d27c30643b68ca7a64efebe3d_78.png)

![](img/9d812f5d27c30643b68ca7a64efebe3d_80.png)

以下是添加视图控制器的示例：

![](img/9d812f5d27c30643b68ca7a64efebe3d_81.png)

![](img/9d812f5d27c30643b68ca7a64efebe3d_83.png)

![](img/9d812f5d27c30643b68ca7a64efebe3d_85.png)

**示例代码**：
```java
@Configuration // 标记为配置类
public class MyMvcConfig implements WebMvcConfigurer {

    @Override
    public void addViewControllers(ViewControllerRegistry registry) {
        // 当访问 “/msb” 路径时，直接跳转到名为 “hello” 的视图
        registry.addViewController(“/msb”).setViewName(“hello”);
    }
}
```
**注意事项**：为了使视图名称（如 `“hello”`）能够正确映射到模板文件（如 `hello.html`），你的项目需要引入对应的模板引擎依赖（例如Thymeleaf、FreeMarker）。

![](img/9d812f5d27c30643b68ca7a64efebe3d_87.png)

![](img/9d812f5d27c30643b68ca7a64efebe3d_88.png)

![](img/9d812f5d27c30643b68ca7a64efebe3d_90.png)

![](img/9d812f5d27c30643b68ca7a64efebe3d_92.png)

## 总结

![](img/9d812f5d27c30643b68ca7a64efebe3d_94.png)

![](img/9d812f5d27c30643b68ca7a64efebe3d_96.png)

![](img/9d812f5d27c30643b68ca7a64efebe3d_98.png)

本节课中我们一起学习了Spring Boot对Spring MVC的扩展支持。我们了解到：

![](img/9d812f5d27c30643b68ca7a64efebe3d_100.png)

![](img/9d812f5d27c30643b68ca7a64efebe3d_102.png)

![](img/9d812f5d27c30643b68ca7a64efebe3d_104.png)

1.  Spring Boot通过 `WebMvcAutoConfiguration` 自动配置了视图解析、静态资源处理、数据绑定等MVC核心功能。
2.  我们可以通过向容器中添加自定义Bean（如 `ViewResolver`）来扩展特定功能。
3.  通过实现 `WebMvcConfigurer` 接口并避免使用 `@EnableWebMvc` 注解，我们可以在保留Spring Boot默认配置的前提下，添加自定义的MVC组件（如视图控制器、拦截器等）。

![](img/9d812f5d27c30643b68ca7a64efebe3d_106.png)

![](img/9d812f5d27c30643b68ca7a64efebe3d_108.png)

![](img/9d812f5d27c30643b68ca7a64efebe3d_110.png)

掌握这些扩展方法，能够让你在享受Spring Boot便利的同时，灵活地定制MVC行为以满足项目需求。