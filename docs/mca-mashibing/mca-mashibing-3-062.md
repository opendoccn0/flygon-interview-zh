# 062：资源配置详解

![](img/243095b528ec5ee2c72a229fe80aae98_1.png)

在本节课中，我们将学习SpringBoot如何加载静态资源（如CSS、JS文件）以及如何配置欢迎页面。我们将通过分析源码来理解其背后的机制，确保内容简单直白，让初学者也能看懂。

## 静态资源加载规则 🔍

上一节我们介绍了课程概述，本节中我们来看看SpringBoot处理静态资源的核心逻辑。我们都知道，在编写页面时需要加载很多CSS、JS等静态文件。SpringBoot官网指出，静态文件可以放在`classpath`下的特定目录中。

![](img/243095b528ec5ee2c72a229fe80aae98_3.png)

为什么可以这样配置？官网提示，你可以添加`WebMvcConfigurer`并重写`addResourceHandlers`方法来修改此行为。

![](img/243095b528ec5ee2c72a229fe80aae98_5.png)

![](img/243095b528ec5ee2c72a229fe80aae98_1.png)

通过源码查找，你应该已经发现，需要先打开`WebMvcConfiguration`，然后找到`WebMvcAutoConfiguration`类。在这个类中，有一个方法叫`addResourceHandlers`，它定义了如何进行相关配置。

![](img/243095b528ec5ee2c72a229fe80aae98_7.png)

![](img/243095b528ec5ee2c72a229fe80aae98_9.png)

![](img/243095b528ec5ee2c72a229fe80aae98_11.png)

以下是该方法中三个核心的逻辑判断：

![](img/243095b528ec5ee2c72a229fe80aae98_13.png)

1.  **判断是否自定义了资源处理器**：代码会检查`this.resourceProperties.getStaticLocations()`是否为空。如果开发者已经通过`WebMvcConfigurer`自定义了资源处理器，那么SpringBoot默认的配置可能不会生效。
    *   **核心概念**：`ResourceProperties`类中定义了`spring.resources.static-locations`属性，你可以在`application.yml`或`application.properties`文件中直接配置它。其前缀`spring.resources`由`ResourceProperties`类上的`@ConfigurationProperties`注解标识。

2.  **判断是否启用WebJars**：代码会检查`registry.hasMappingForPattern("/webjars/**")`。WebJars是将前端库（如jQuery、Bootstrap）打包成Jar文件的标准方式。
    *   **如何使用**：你可以在Maven仓库搜索`webjars`，找到需要的库（例如`org.webjars:jquery`），并将其依赖添加到项目的`pom.xml`文件中。添加后，你可以通过类似`/webjars/jquery/3.4.1/jquery.js`的路径直接访问Jar包内的静态资源。

3.  **添加静态资源路径**：这是最核心的部分。代码会调用`this.resourceProperties.getStaticLocations()`来获取静态资源的存放目录。
    *   **源码定位**：在`WebMvcProperties`类的`getStaticPathPattern()`方法中，可以看到默认的路径模式是`/**`。而具体的目录位置则在`ResourceProperties`类的`CLASSPATH_RESOURCE_LOCATIONS`常量中定义。
    *   **默认目录**：该常量定义了四个目录，按顺序分别是：
        *   `"classpath:/META-INF/resources/"`
        *   `"classpath:/resources/"`
        *   `"classpath:/static/"`
        *   `"classpath:/public/"`
    *   **加载顺序**：当请求一个静态资源（例如`/demo.js`）时，SpringBoot会按照上述顺序依次在这些目录中查找。找到第一个匹配的文件后即返回，不再继续查找。

为了验证这个顺序，我们可以进行一个简单的测试。在`resources`目录下分别创建`/resources/demo.js`、`/static/demo.js`和`/public/demo.js`三个同名文件，内容加以区分。然后访问`/demo.js`，观察返回的是哪个文件。接着，按顺序删除文件并刷新请求，你会发现返回的文件来源确实遵循了`resources` -> `static` -> `public`的顺序。

![](img/243095b528ec5ee2c72a229fe80aae98_15.png)

因此，在放置静态资源时，需要注意这个加载顺序。优先级高的目录（靠前的）会覆盖优先级低的目录中的同名文件。通常建议将资源统一放在`/static/`目录下，并做好子目录分类。

![](img/243095b528ec5ee2c72a229fe80aae98_17.png)

![](img/243095b528ec5ee2c72a229fe80aae98_19.png)

## 欢迎页面配置 🏠

![](img/243095b528ec5ee2c72a229fe80aae98_21.png)

![](img/243095b528ec5ee2c72a229fe80aae98_23.png)

![](img/243095b528ec5ee2c72a229fe80aae98_25.png)

上一节我们弄清楚了静态资源的加载规则，本节中我们来看看SpringBoot如何确定欢迎页面（通常是`index.html`）。官网说明，SpringBoot支持静态和模板化的欢迎页面。它会先在配置的静态内容位置中查找`index.html`，如果找不到，再寻找`index`模板。找到任何一个，都会自动用作应用的欢迎页面。

![](img/243095b528ec5ee2c72a229fe80aae98_27.png)

![](img/243095b528ec5ee2c72a229fe80aae98_29.png)

那么，为什么默认的欢迎页面必须是`index.html`呢？原因同样藏在源码里。

我们继续在`WebMvcAutoConfiguration`类中寻找。可以找到一个内部类`WebMvcAutoConfigurationAdapter`，其中有一个方法`welcomePageHandlerMapping`。

在这个方法中，它创建了一个`WelcomePageHandlerMapping`对象。关键点在于，它通过一个`TemplateAvailabilityProvider`来获取欢迎页，并最终调用`getIndexHtml`方法。

![](img/243095b528ec5ee2c72a229fe80aae98_31.png)

**核心逻辑**：在`getIndexHtml`方法中，代码会遍历我们之前提到的静态资源目录（`staticLocations`），并在每个目录下拼接`index.html`进行查找。一旦找到，就将其作为欢迎页面。

```java
// 简化后的核心逻辑示意
this.getResource("index.html", location);
```

![](img/243095b528ec5ee2c72a229fe80aae98_33.png)

这意味着，只要你将`index.html`文件放在`resources`、`static`或`public`目录下，SpringBoot启动后，直接访问应用根路径（`/`）就会自动展示这个页面。

通过阅读这部分源码，你就能清晰地理解欢迎页面的配置原理，并且知道如何根据自己的需求进行定制。

## 总结 📝

本节课中我们一起学习了SpringBoot资源配置的核心机制：

1.  **静态资源加载**：SpringBoot默认从`classpath`下的`/META-INF/resources/`、`/resources/`、`/static/`、`/public/`目录加载静态资源，并且有明确的**查找顺序**。同时，它也支持通过`WebJars`来管理前端依赖。
2.  **欢迎页面配置**：SpringBoot通过`WelcomePageHandlerMapping`自动在配置的静态资源目录中查找`index.html`文件，并将其设置为应用的欢迎页面。

![](img/243095b528ec5ee2c72a229fe80aae98_35.png)

![](img/243095b528ec5ee2c72a229fe80aae98_37.png)

阅读源码是理解框架行为最直接的方式。SpringBoot的源码结构清晰，通过跟踪关键配置类（如`WebMvcAutoConfiguration`、`ResourceProperties`），我们能够轻松掌握其默认行为背后的逻辑，从而更自信地进行定制和开发。