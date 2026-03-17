# 055：第一个Spring Boot程序 🚀

![](img/5d95995cdabffdbe750efc84ba9d902f_1.png)

![](img/5d95995cdabffdbe750efc84ba9d902f_3.png)

在本节课中，我们将学习如何创建并运行第一个 Spring Boot 应用程序。我们将从环境配置开始，逐步完成项目的创建、编码和运行，并理解其中的核心概念。

## 概述 📋

Spring Boot 是基于 Spring 平台的应用框架，它简化了 Spring 应用的初始搭建和开发过程。大多数 Spring Boot 应用只需要很少的配置。我们可以通过 `java -jar` 命令来运行一个打包好的 Spring Boot 应用。

## 系统要求与环境配置 ⚙️

上一节我们介绍了 Spring Boot 的基本概念，本节中我们来看看运行它需要满足哪些条件以及如何配置环境。

Spring Boot 2.x 要求 Java 版本至少为 8，并强烈推荐使用 Java 8 或更高版本。虽然它可以在 Java 6 或 7 上运行，但为了获得最佳支持，请使用 Java 8。

以下是开发前需要准备的工具：

*   **Java JDK 8+**：确保已安装并配置好环境变量。
*   **Maven**：用于项目构建和依赖管理。
*   **IDE（如 IntelliJ IDEA）**：提高开发效率。

对于 Maven，有两个重要的配置需要修改：

1.  **本地仓库路径**：在 `settings.xml` 文件中设置本地仓库的位置。
2.  **镜像地址**：为了提高依赖下载速度，建议将镜像仓库地址更换为阿里云的镜像。

```xml
<!-- settings.xml 中镜像配置示例 -->
<mirror>
    <id>alimaven</id>
    <name>aliyun maven</name>
    <url>http://maven.aliyun.com/nexus/content/groups/public/</url>
    <mirrorOf>central</mirrorOf>
</mirror>
```

![](img/5d95995cdabffdbe750efc84ba9d902f_5.png)

![](img/5d95995cdabffdbe750efc84ba9d902f_7.png)

## 创建第一个 Spring Boot 项目 🛠️

![](img/5d95995cdabffdbe750efc84ba9d902f_9.png)

![](img/5d95995cdabffdbe750efc84ba9d902f_11.png)

环境配置好后，我们就可以开始创建项目了。Spring Boot 提供了多种创建方式，我们将使用官方提供的在线工具和 IDE 两种方式来演示。

### 方式一：使用 Spring Initializr（在线工具）

Spring Initializr 是一个网页工具，可以快速生成 Spring Boot 项目骨架。

以下是使用 Spring Initializr 的步骤：

![](img/5d95995cdabffdbe750efc84ba9d902f_13.png)

1.  访问 [start.spring.io](https://start.spring.io)。
2.  选择项目类型为 `Maven Project`，语言为 `Java`。
3.  选择 Spring Boot 版本（例如 2.2.2）。
4.  填写项目元数据（Group、Artifact）。例如，Group 可以填写公司域名倒写，如 `com.mashibing`。
5.  在 `Dependencies` 中添加项目所需的依赖。对于第一个 Web 应用，可以搜索并添加 `Spring Web` 依赖。
6.  点击 `Generate` 按钮，下载生成的项目压缩包。
7.  解压后，用 IDE（如 IntelliJ IDEA）导入该项目。

![](img/5d95995cdabffdbe750efc84ba9d902f_15.png)

### 方式二：使用 IDE（IntelliJ IDEA）直接创建

大多数 IDE 都集成了 Spring Initializr 功能，可以直接在 IDE 内创建项目。

![](img/5d95995cdabffdbe750efc84ba9d902f_17.png)

![](img/5d95995cdabffdbe750efc84ba9d902f_19.png)

1.  打开 IntelliJ IDEA，选择 `File -> New -> Project`。
2.  在左侧选择 `Spring Initializr`。
3.  后续步骤与在线工具类似，填写项目信息并选择依赖（如 `Spring Web`）。
4.  IDEA 会自动下载项目模板并创建好项目结构。

项目创建成功后，你会看到一个标准的 Maven 项目结构。核心文件包括：

*   `pom.xml`：Maven 项目对象模型文件，管理项目依赖。
*   `src/main/java`：存放 Java 源代码。
*   `src/main/resources`：存放配置文件。
*   `Application` 类：包含 `main` 方法的应用程序启动入口。

![](img/5d95995cdabffdbe750efc84ba9d902f_21.png)

## 理解项目结构与核心文件 🔍

现在我们已经有了项目骨架，让我们深入看看几个关键文件的作用。

打开 `pom.xml` 文件，你会看到类似以下内容：

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project>
    <!-- 父项目，定义了Spring Boot的版本及很多默认配置 -->
    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>2.2.2.RELEASE</version>
    </parent>

    <groupId>com.mashibing</groupId>
    <artifactId>springboot-hello</artifactId>
    <version>0.0.1-SNAPSHOT</version>

    <properties>
        <java.version>1.8</java.version>
    </properties>

    <dependencies>
        <!-- Spring Web Starter 依赖 -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>
        <!-- Spring Boot Test Starter 依赖 -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-test</artifactId>
            <scope>test</scope>
        </dependency>
    </dependencies>

    <build>
        <plugins>
            <!-- Spring Boot Maven 插件，用于打包和运行 -->
            <plugin>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-maven-plugin</artifactId>
            </plugin>
        </plugins>
    </build>
</project>
```

![](img/5d95995cdabffdbe750efc84ba9d902f_23.png)

**核心概念解析：**

*   **`spring-boot-starter-parent`**：这是一个特殊的“父”项目，它管理了所有 Spring Boot 相关依赖的版本。这意味着在子项目中，我们通常不需要为 Spring Boot 相关的库指定版本号，避免了版本冲突。
*   **`spring-boot-starter-*`**：这些是“启动器”依赖。例如 `spring-boot-starter-web` 就包含了开发 Web 应用所需的所有常见依赖（如内嵌的 Tomcat、Spring MVC）。需要其他功能时，只需添加对应的启动器即可，如 `spring-boot-starter-data-jpa` 用于 JPA。
*   **内嵌容器**：Spring Boot 应用内置了 Servlet 容器（如 Tomcat、Jetty、Undertow）。因此，我们不需要像传统 Web 项目那样将应用部署到外部的 Tomcat 中，可以直接运行。

![](img/5d95995cdabffdbe750efc84ba9d902f_25.png)

## 编写第一个控制器与运行程序 ✍️

![](img/5d95995cdabffdbe750efc84ba9d902f_27.png)

了解了项目结构后，现在我们来编写一个简单的 Web 接口并运行程序。

![](img/5d95995cdabffdbe750efc84ba9d902f_29.png)

1.  **创建控制器**：在 `src/main/java` 下的包中（例如 `com.mashibing`），创建一个新的 Java 类，命名为 `HelloController`。

2.  **编写代码**：在类中添加一个处理 HTTP 请求的方法。

```java
package com.mashibing;

![](img/5d95995cdabffdbe750efc84ba9d902f_31.png)

import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController // 组合了 @Controller 和 @ResponseBody 注解
public class HelloController {

    @RequestMapping("/hello") // 映射 HTTP 请求到该方法
    public String sayHello() {
        return "Hello, Spring Boot!";
    }
}
```

![](img/5d95995cdabffdbe750efc84ba9d902f_33.png)

![](img/5d95995cdabffdbe750efc84ba9d902f_35.png)

![](img/5d95995cdabffdbe750efc84ba9d902f_37.png)

**代码解释：**

![](img/5d95995cdabffdbe750efc84ba9d902f_39.png)

*   **`@RestController`**：这是一个类级别的注解。它告诉 Spring，这个类是一个控制器（Controller），并且其所有方法的返回值都会直接写入 HTTP 响应体（Response Body），而不是跳转到某个视图页面。它等价于 `@Controller` + `@ResponseBody`。
*   **`@RequestMapping(“/hello”)`**：这是一个方法级别的注解。它将 HTTP 请求路径 `/hello` 映射到 `sayHello` 方法上。当用户访问 `http://localhost:8080/hello` 时，就会执行这个方法。
*   **方法体**：简单地返回一个字符串 “Hello, Spring Boot!“。

![](img/5d95995cdabffdbe750efc84ba9d902f_41.png)

3.  **运行应用程序**：找到包含 `main` 方法的启动类（通常名为 `Application` 或 `*Application`），直接运行它。你会在控制台看到 Spring Boot 的启动日志，包括内嵌 Tomcat 启动的端口号（默认是 8080）。

![](img/5d95995cdabffdbe750efc84ba9d902f_43.png)

4.  **测试接口**：打开浏览器，访问 `http://localhost:8080/hello`。你应该能看到页面上显示 “Hello, Spring Boot!“。

![](img/5d95995cdabffdbe750efc84ba9d902f_45.png)

## 常见问题与注意事项 ⚠️

![](img/5d95995cdabffdbe750efc84ba9d902f_47.png)

在开发过程中，你可能会遇到一些小问题，以下是两个常见的注意事项：

![](img/5d95995cdabffdbe750efc84ba9d902f_49.png)

*   **组件扫描路径**：Spring Boot 默认会扫描启动类所在包及其子包下的所有组件（如 `@RestController`, `@Service`）。如果你把控制器类放在了启动类所在的包之外，Spring Boot 将无法发现它，导致 404 错误。
    *   **解决方案**：确保控制器类在启动类的子包下，或者在启动类上使用 `@ComponentScan` 注解显式指定要扫描的包。
    *   **最佳实践**：建议将所有业务代码都组织在启动类所在的根包下。

![](img/5d95995cdabffdbe750efc84ba9d902f_51.png)

![](img/5d95995cdabffdbe750efc84ba9d902f_53.png)

*   **热部署**：在开发过程中，每次修改代码都需要重启应用，这很浪费时间。可以引入 `spring-boot-devtools` 依赖来实现热部署，修改代码后应用会自动重启（并非真正的热替换，但速度很快）。
    ```xml
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-devtools</artifactId>
        <scope>runtime</scope>
        <optional>true</optional>
    </dependency>
    ```

## 总结 🎉

本节课中我们一起学习了 Spring Boot 的入门知识：

1.  **环境搭建**：确认了 Java 8 和 Maven 的要求，并配置了 Maven 的镜像以加速依赖下载。
2.  **项目创建**：使用 Spring Initializr（在线或通过 IDE）快速生成了一个 Spring Boot 项目骨架。
3.  **理解核心**：分析了 `pom.xml` 中的父项目、启动器依赖以及内嵌容器的概念。
4.  **编写与运行**：创建了一个简单的 `@RestController`，编写了第一个接口，并成功运行和测试了 Spring Boot 应用。
5.  **注意事项**：了解了组件扫描的规则和热部署的配置方法。

![](img/5d95995cdabffdbe750efc84ba9d902f_55.png)

通过这个简单的程序，你已经体验了 Spring Boot 如何极大地简化 Spring 应用的初始配置和开发流程。在接下来的课程中，我们将深入探索更多特性和原理。