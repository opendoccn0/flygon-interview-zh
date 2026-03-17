# 062：SpringBoot静态资源配置与首页加载机制

![](img/f8bdd66bdce2cbbc5fc4f5c04ce42adc_1.png)

在本节课中，我们将深入SpringBoot源码，分析静态资源（如CSS、JS文件）的加载路径、优先级以及欢迎页面（index.html）的自动配置机制。通过源码解读，你将清晰地理解这些默认行为背后的原理。

## 静态资源配置源码分析

上一节我们提到了在SpringBoot中如何配置静态资源。本节中，我们来看看SpringBoot是如何在源码层面实现这一机制的。

![](img/f8bdd66bdce2cbbc5fc4f5c04ce42adc_3.png)

核心配置位于 `WebMvcAutoConfiguration` 类中的 `WebMvcAutoConfigurationAdapter` 内部类。其中有一个关键方法 `addResourceHandlers`，它负责注册资源处理器。

![](img/f8bdd66bdce2cbbc5fc4f5c04ce42adc_5.png)

![](img/f8bdd66bdce2cbbc5fc4f5c04ce42adc_7.png)

```java
// 伪代码，展示核心逻辑
public void addResourceHandlers(ResourceHandlerRegistry registry) {
    // 1. 判断用户是否自定义了资源映射
    if (!this.resourceProperties.isAddMappings()) {
        return;
    }
    // 2. 处理 webjars 资源（如jQuery）
    if (!registry.hasMappingForPattern("/webjars/**")) {
        // 添加webjars资源映射
    }
    // 3. 处理静态路径模式（如 /static, /public）
    String staticPathPattern = this.mvcProperties.getStaticPathPattern();
    if (!registry.hasMappingForPattern(staticPathPattern)) {
        // 添加静态资源映射
    }
}
```

以下是 `addResourceHandlers` 方法中三个核心逻辑判断的详细说明：

![](img/f8bdd66bdce2cbbc5fc4f5c04ce42adc_9.png)

1.  **判断用户自定义**：首先检查 `this.resourceProperties.isAddMappings()`。如果用户在配置文件中通过 `spring.resources.add-mappings=false` 禁用了默认映射，则SpringBoot不会添加任何默认的静态资源处理器。
2.  **配置Webjars资源**：Webjars是将前端库（如jQuery、Bootstrap）打包成Jar文件的标准。SpringBoot默认会映射 `/webjars/**` 请求到 `classpath:/META-INF/resources/webjars/` 目录下。这意味着你只需在 `pom.xml` 中添加Webjars依赖，即可直接通过类似 `/webjars/jquery/3.4.1/jquery.js` 的URL访问。
3.  **配置静态路径模式**：这是最常用的部分。它通过 `this.mvcProperties.getStaticPathPattern()` 获取静态资源匹配模式（默认为 `/**`），并将其映射到一系列指定的目录。

那么，静态资源具体查找哪些目录呢？这由 `ResourceProperties` 类中的 `CLASSPATH_RESOURCE_LOCATIONS` 常量决定。

```java
// 静态资源默认查找的目录
private static final String[] CLASSPATH_RESOURCE_LOCATIONS = {
    "classpath:/META-INF/resources/",
    "classpath:/resources/",
    "classpath:/static/",
    "classpath:/public/"
};
```

这意味着，当请求一个静态资源（如 `/demo.js`）时，SpringBoot会按照以下**顺序**依次在以下目录中查找：

![](img/f8bdd66bdce2cbbc5fc4f5c04ce42adc_11.png)

![](img/f8bdd66bdce2cbbc5fc4f5c04ce42adc_13.png)

1.  `classpath:/META-INF/resources/`
2.  `classpath:/resources/`
3.  `classpath:/static/`
4.  `classpath:/public/`

![](img/f8bdd66bdce2cbbc5fc4f5c04ce42adc_15.png)

![](img/f8bdd66bdce2cbbc5fc4f5c04ce42adc_17.png)

![](img/f8bdd66bdce2cbbc5fc4f5c04ce42adc_19.png)

**顺序验证**：如果在 `resources`、`static`、`public` 三个目录下都创建了同名的 `1.js` 文件，访问 `/1.js` 会优先返回 `resources` 目录下的文件。删除该文件后，会返回 `static` 目录下的，最后才是 `public` 目录下的。这解释了为何要规范存放静态文件，避免同名文件被意外覆盖。

![](img/f8bdd66bdce2cbbc5fc4f5c04ce42adc_21.png)

![](img/f8bdd66bdce2cbbc5fc4f5c04ce42adc_23.png)

## 首页（欢迎页面）配置源码分析

![](img/f8bdd66bdce2cbbc5fc4f5c04ce42adc_25.png)

理解了静态资源的加载，我们再来看看为什么将页面命名为 `index.html` 并放在静态资源目录下，它就会自动成为应用的欢迎页面。

![](img/f8bdd66bdce2cbbc5fc4f5c04ce42adc_27.png)

配置逻辑同样在 `WebMvcAutoConfiguration` 的 `WebMvcAutoConfigurationAdapter` 中。我们可以找到一个名为 `welcomePageHandlerMapping` 的方法。

```java
// 欢迎页面处理器映射配置
@Bean
public WelcomePageHandlerMapping welcomePageHandlerMapping(...) {
    WelcomePageHandlerMapping welcomePageHandlerMapping = new WelcomePageHandlerMapping(...);
    // 设置欢迎页面
    welcomePageHandlerMapping.setWelcomePageProvider(this::getWelcomePage);
    return welcomePageHandlerMapping;
}

// 获取欢迎页面的逻辑
private Optional<Resource> getWelcomePage() {
    // 遍历所有静态资源位置（即上面提到的4个目录）
    for (String location : this.resourceProperties.getStaticLocations()) {
        // 在每个目录下查找 index.html
        Resource indexHtml = getIndexHtml(location);
        if (indexHtml != null) {
            return Optional.of(indexHtml);
        }
    }
    // 如果没找到静态的index.html，则会去查找模板引擎生成的index页面（如index.thymeleaf）
    return Optional.empty();
}

![](img/f8bdd66bdce2cbbc5fc4f5c04ce42adc_29.png)

// 在指定位置获取 index.html
private Resource getIndexHtml(String location) {
    // 核心：拼接路径，查找 location + “index.html”
    return this.resourceLoader.getResource(location + “index.html”);
}
```

从源码中可以看到，SpringBoot在启动时会遍历所有静态资源目录（`CLASSPATH_RESOURCE_LOCATIONS`），并在每个目录下查找 `index.html` 文件。找到的第一个 `index.html` 就会被自动配置为应用的根路径（`/`）访问的欢迎页面。如果找不到静态的 `index.html`，它还会继续查找模板引擎（如Thymeleaf）能否生成一个 `index` 页面。

## 总结

本节课中我们一起学习了：

![](img/f8bdd66bdce2cbbc5fc4f5c04ce42adc_31.png)

1.  **静态资源加载机制**：通过分析 `WebMvcAutoConfiguration.addResourceHandlers` 方法，我们了解到SpringBoot默认处理两类静态资源：Webjars（路径为 `/webjars/**`）和通用静态资源（路径为 `/**`）。通用静态资源会按**固定顺序**在四个类路径目录下查找：`/META-INF/resources/`、`/resources/`、`/static/`、`/public/`。
2.  **首页加载原理**：通过分析 `welcomePageHandlerMapping` 方法，我们明白了 `index.html` 能自动成为欢迎页面的原因：SpringBoot在启动时会自动扫描上述静态资源目录，并将找到的第一个 `index.html` 映射到应用根路径。

![](img/f8bdd66bdce2cbbc5fc4f5c04ce42adc_33.png)

![](img/f8bdd66bdce2cbbc5fc4f5c04ce42adc_35.png)

阅读源码是理解框架行为最直接的方式。SpringBoot通过大量的自动配置类，将复杂的配置逻辑简化，而了解这些原理有助于我们在开发中更好地定位问题和进行自定义配置。