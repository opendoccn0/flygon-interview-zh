# 061：课间答疑

在本节课中，我们将学习如何查找和理解 Spring Boot 的配置项，并初步了解阅读框架源码的正确方法与思路。这对于掌握框架工作原理至关重要。

## 查找配置项

上一节我们介绍了 Spring Boot 的自动配置概念，本节中我们来看看如何具体找到这些配置。

Spring Boot 自身的配置通常定义在两个关键的属性类中。以下是这两个核心类：

*   `WebMvcProperties`
*   `ResourceProperties`

通过查看这两个类的源码，可以了解 Spring Boot 在 Web MVC 和静态资源处理方面的默认配置。但更重要的是，你需要知道如何找到并进入这些配置类的入口。

## 阅读源码的正确方法

![](img/5da158800bbf6ca016fc9029ebdeaa86_1.png)

有很多同学反映不会阅读源码，主要原因是不知从何入手。一旦你找到了对应的配置项，就能顺藤摸瓜地进入源码。

阅读框架源码时，切忌一行一行地抠代码细节。我们的目标不是重写一个 Spring Boot，而是理解其完成自动装配的核心流程和思路。你需要梳理出大致的执行脉络。

## 善用官方文档

![](img/5da158800bbf6ca016fc9029ebdeaa86_3.png)

实际上，很多问题的答案在官方文档中已有明确指引。例如，关于静态资源的处理，官方文档明确指出：

![](img/5da158800bbf6ca016fc9029ebdeaa86_5.png)

> 你可以使用 `WebMvcConfigurer` 并重写 `addResourceHandlers` 方法来添加自定义的静态资源映射。

这与我们在 `WebMvcProperties` 和 `WebMvcConfigurer` 适配器中找到的 `addResourceHandlers` 方法完全对应。官方文档是最高效、最准确的信息来源，但很多同学常常忽略它。

## 前后端分离实践

关于 Spring Boot 前后端分离的开发方式，最佳架构通常是 Spring Boot 配合 Vue 或 React 等前端框架。

在这种架构下，后端仅需提供 RESTful API 接口返回数据。前端应用打包后，可以放入 Spring Boot 的 `static` 或 `templates` 目录中，通过模板引擎（如 Thymeleaf）或直接访问静态文件来加载。同时，利用 `WebMvcConfigurer` 可以方便地配置前端资源的访问路径。

学习时，善于搜索并参考经过验证的案例非常重要。但需注意辨别网络信息的质量，最好以官方文档和可靠的教程为准。

## 总结

本节课中我们一起学习了：
1.  **定位配置**：Spring Boot 的核心配置位于 `WebMvcProperties` 和 `ResourceProperties` 等类中。
2.  **源码阅读**：阅读源码应关注主流程而非细节，目标是理解装配逻辑。
3.  **利用文档**：官方文档是解决问题和深入理解框架的权威指南。
4.  **实践方向**：Spring Boot 实现前后端分离，核心是后端提供 API，前端独立开发并集成。

![](img/5da158800bbf6ca016fc9029ebdeaa86_7.png)

掌握这些方法，将帮助你更有效地学习和使用 Spring Boot 框架。