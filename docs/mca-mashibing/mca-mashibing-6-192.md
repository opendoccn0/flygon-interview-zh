# 192：如何实现无需重启服务器的代码更新？ 🔥

在本节课中，我们将学习如何在Spring Boot项目中实现热部署，即在不重启服务器的情况下，实时加载代码更改。这对于提升开发效率至关重要。

---

## 概述

热部署指的是在应用程序运行时，能够自动检测并加载代码的修改，而无需手动重启服务器。Spring Boot提供了两种主要方式来实现这一功能。

上一节我们介绍了热部署的概念，本节中我们来看看具体的实现方式。

---

## 两种热部署方式

Spring Boot有两种方式可以实现热部署。

![](img/aaa7333524d7ef5120c95e8ad7ace171_1.png)

### 1. 使用Spring Boot DevTools工具

Spring Boot DevTools是一个开发工具模块，旨在提高开发者的生产力。Java开发中一个常见问题是需要将文件更改自动部署到服务器并重启。DevTools模块解决了这个问题。

以下是使用DevTools的Maven依赖配置：

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-devtools</artifactId>
    <scope>runtime</scope>
</dependency>
```

添加此依赖后，Spring Boot应用在开发模式下会自动检测类路径下的文件更改，并触发应用重启。这种重启比冷启动快得多，因为它使用了两个类加载器：一个用于不改变的第三方库，另一个用于你正在开发的类。

**注意**：此功能通常在生产环境中被禁用，因为Java本身并不完全支持生产环境的热部署。

### 2. 页面自动重载（LiveReload）

除了后端代码的热部署，DevTools还集成了LiveReload服务器，可以实现前端页面（如HTML、CSS、JavaScript）的自动刷新。

以下是配置方式：
*   确保`spring-boot-devtools`依赖已添加。
*   在浏览器中安装LiveReload插件。
*   启动应用后，启用浏览器插件，当你修改并保存前端资源文件时，浏览器页面会自动刷新。

---

![](img/aaa7333524d7ef5120c95e8ad7ace171_3.png)

## 总结

![](img/aaa7333524d7ef5120c95e8ad7ace171_4.png)

本节课中我们一起学习了Spring Boot热部署的两种方法：
1.  通过**Spring Boot DevTools**实现后端Java类的快速重启。
2.  利用DevTools内置的**LiveReload**功能实现前端页面的自动刷新。

掌握这些技巧可以显著减少开发过程中的等待时间，提升工作效率。请注意，这些工具主要用于开发环境。