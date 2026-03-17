# 057：第一个 Spring Boot 程序 🚀

![](img/48110fac5610325fc74fce7fa3cf8724_1.png)

![](img/48110fac5610325fc74fce7fa3cf8724_3.png)

在本节课中，我们将要学习如何创建并运行第一个 Spring Boot 应用程序。我们将从环境配置开始，逐步完成一个简单的 Web 应用，并理解其核心结构和注解。

## 概述

Spring Boot 旨在简化 Spring 应用的初始搭建和开发过程。它内嵌了 Web 服务器，并提供了“约定优于配置”的理念，使得开发者可以快速构建独立运行的、生产级别的应用。

## 学习路径与官方文档 📚

上一节我们介绍了 Spring Boot 的基本概念，本节中我们来看看如何开始学习。

学习 Spring Boot 的最佳途径是查阅官方文档。Spring Boot 官网提供了详尽的参考手册。当前我们使用的最新版本是 2.2.x 系列。

对于英文阅读有困难的学习者，可以参考由社区维护的中文翻译文档（例如基于 Spring Boot 2.1.5 的 GitBook 版本）。虽然版本可能略有滞后，但核心概念是相通的。坚持阅读官方文档是提升技能的关键。

## 系统要求与环境准备

在开始编码之前，我们需要确保开发环境满足基本要求。

![](img/48110fac5610325fc74fce7fa3cf8724_5.png)

![](img/48110fac5610325fc74fce7fa3cf8724_7.png)

Spring Boot 2.2.x 要求 Java 8 或更高版本，虽然它兼容 Java 6/7，但强烈推荐使用 Java 8。我们还需要构建工具 Maven 或 Gradle，本教程使用 Maven。

![](img/48110fac5610325fc74fce7fa3cf8724_9.png)

![](img/48110fac5610325fc74fce7fa3cf8724_11.png)

以下是配置 Maven 的核心步骤：

1.  **安装 Maven**：从官网下载并安装。
2.  **配置本地仓库和镜像**：修改 Maven 安装目录下 `conf/settings.xml` 文件中的两个关键配置，以加速依赖下载。
    *   **本地仓库路径**：`<localRepository>你的本地仓库路径</localRepository>`
    *   **镜像地址**：推荐使用阿里云镜像。
    ```xml
    <mirror>
        <id>alimaven</id>
        <name>aliyun maven</name>
        <url>http://maven.aliyun.com/nexus/content/groups/public/</url>
        <mirrorOf>central</mirrorOf>
    </mirror>
    ```

## 创建第一个 Spring Boot 项目

![](img/48110fac5610325fc74fce7fa3cf8724_13.png)

配置好环境后，我们就可以创建项目了。有多种方式可以创建 Spring Boot 项目。

![](img/48110fac5610325fc74fce7fa3cf8724_15.png)

### 使用 Spring Initializr（在线工具）

![](img/48110fac5610325fc74fce7fa3cf8724_17.png)

Spring Initializr 是一个 Web 服务，可以快速生成 Spring Boot 项目骨架。

以下是操作步骤：
1.  访问 Spring Initializr 网站。
2.  选择 `Maven Project` 和 `Java` 语言。
3.  选择 Spring Boot 版本（如 2.2.2）。
4.  填写项目元数据（Group, Artifact）。例如：`com.mashibing` 和 `spring-boot-study`。
5.  在 `Dependencies` 中搜索并添加所需依赖，例如 `Spring Web`。
6.  点击生成按钮，下载压缩包并解压。
7.  使用 IDEA 等 IDE 打开项目。

### 使用 IDEA 直接创建

![](img/48110fac5610325fc74fce7fa3cf8724_19.png)

大多数集成开发环境（如 IntelliJ IDEA）都内置了对 Spring Initializr 的支持，可以在新建项目时直接选择，步骤与在线工具类似。

## 项目结构解析

打开项目后，你会看到标准的 Maven 项目结构。核心文件如下：

![](img/48110fac5610325fc74fce7fa3cf8724_21.png)

*   `pom.xml`：Maven 项目对象模型文件，管理项目依赖。
*   `src/main/java`：存放 Java 源代码。
*   `src/main/resources`：存放配置文件。
*   `src/main/java/com/mashibing/XXXApplication.java`：Spring Boot 应用的主启动类。

![](img/48110fac5610325fc74fce7fa3cf8724_23.png)

让我们重点看一下 `pom.xml` 文件。它继承了 `spring-boot-starter-parent`，这意味着一系列默认配置（如依赖版本）已被管理。在 `<dependencies>` 中，我们看到了 `spring-boot-starter-web` 和 `spring-boot-starter-test`。

![](img/48110fac5610325fc74fce7fa3cf8724_25.png)

**关键概念**：Spring Boot 的依赖命名非常规范，格式通常为 `spring-boot-starter-*`。这个 `starter` 概念意味着，如果你想添加其他功能（如 Redis、JPA），只需引入对应的 `starter` 依赖即可，无需关心版本兼容和次级依赖。

![](img/48110fac5610325fc74fce7fa3cf8724_27.png)

## 编写第一个控制器

上一节我们介绍了项目结构，本节中我们来看看如何编写一个处理 HTTP 请求的控制器。

主启动类 `XxxApplication` 中的 `main` 方法是程序的入口。运行它，内嵌的 Tomcat 服务器就会启动（默认端口 8080）。但目前我们还没有任何业务逻辑。

![](img/48110fac5610325fc74fce7fa3cf8724_29.png)

现在，我们创建一个简单的控制器来响应 Web 请求。

![](img/48110fac5610325fc74fce7fa3cf8724_31.png)

![](img/48110fac5610325fc74fce7fa3cf8724_33.png)

![](img/48110fac5610325fc74fce7fa3cf8724_35.png)

1.  在 `com.mashibing` 包下（**注意：主启动类所在的包及其子包会被自动扫描**），创建 `HelloController` 类。
2.  为类添加 `@RestController` 注解。这个注解是 `@Controller` 和 `@ResponseBody` 的组合，表示这个类的所有方法返回值都会直接写入 HTTP 响应体。
3.  在类中创建一个方法，并使用 `@RequestMapping(“/hello”)` 注解映射 URL 路径。

![](img/48110fac5610325fc74fce7fa3cf8724_37.png)

![](img/48110fac5610325fc74fce7fa3cf8724_39.png)

**核心代码示例**：
```java
package com.mashibing;

![](img/48110fac5610325fc74fce7fa3cf8724_41.png)

import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

![](img/48110fac5610325fc74fce7fa3cf8724_43.png)

@RestController
public class HelloController {

    @RequestMapping("/hello")
    public String hello() {
        return “Hello, Spring Boot!”;
    }
}
```
4.  重启应用，在浏览器中访问 `http://localhost:8080/hello`，你将看到返回的字符串。

![](img/48110fac5610325fc74fce7fa3cf8724_45.png)

**关于包扫描的注意事项**：Spring Boot 默认会扫描主启动类所在包及其所有子包下的组件（如 `@RestController`）。如果你移动了主启动类的位置，可能导致扫描不到控制器。此时，可以在主启动类的 `@SpringBootApplication` 注解上显式指定扫描路径：`@SpringBootApplication(scanBasePackages = “com.yourpackage”)`。但最佳实践是保持合理的包结构，不要随意移动主启动类。

![](img/48110fac5610325fc74fce7fa3cf8724_47.png)

![](img/48110fac5610325fc74fce7fa3cf8724_49.png)

## 运行与打包

![](img/48110fac5610325fc74fce7fa3cf8724_51.png)

Spring Boot 应用可以通过多种方式运行。

*   **在 IDE 中运行**：直接运行 `XxxApplication` 类的 `main` 方法。
*   **使用 Maven 命令运行**：在项目根目录执行 `mvn spring-boot:run`。
*   **打包为可执行 JAR**：执行 `mvn clean package`，会在 `target` 目录下生成一个可执行的 JAR 文件（如 `spring-boot-study-0.0.1-SNAPSHOT.jar`）。你可以使用 `java -jar` 命令直接运行它：`java -jar target/spring-boot-study-0.0.1-SNAPSHOT.jar`。这种将应用及其所有依赖、甚至内嵌服务器打包成一个独立 JAR 文件的方式，是 Spring Boot “生产就绪”特性的重要体现。

## 总结

![](img/48110fac5610325fc74fce7fa3cf8724_53.png)

本节课中我们一起学习了 Spring Boot 的入门知识。我们了解了查阅官方文档的重要性，配置了 Maven 环境，并通过 Spring Initializr 创建了第一个 Spring Boot 项目。我们分析了项目结构，特别是 `pom.xml` 中的依赖管理，并编写了一个简单的 `@RestController` 来处理 HTTP 请求。最后，我们知道了如何运行和打包这个独立的应用。整个过程体现了 Spring Boot 快速启动、简化配置的核心优势。在接下来的课程中，我们将深入探讨更多特性，如自动配置、注解原理等。