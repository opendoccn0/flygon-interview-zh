SpringBoot面试题精讲：P196：运行SpringBoot项目的多种方式 🚀

在本节课中，我们将学习运行Spring Boot项目的几种不同方式。这道题目是来自阿里巴巴的一道面试题，主要考察开发者对Spring Boot基础知识的掌握程度。它通常在中高级Java开发工程师的面试中出现，对应的薪资范围在15到25K之间。掌握这些方法不仅能帮助你在面试中得分，也能让你更灵活地管理和部署Spring Boot应用。

---

### 概述

运行Spring Boot项目主要有三种常见方式。我们将逐一介绍每种方法的原理和基本操作流程。

---

### 方式一：打包后部署至容器

上一节我们介绍了课程目标，本节中我们来看看第一种运行方式：将项目打包后部署到外部容器中运行。

这种方式是传统的Java Web应用部署方式。你需要先将Spring Boot项目打包成一个可执行的JAR包或WAR包，然后将其放入如Tomcat、Jetty等Servlet容器中运行。

以下是具体的操作步骤：
1.  使用Maven或Gradle进行项目打包。例如，在Maven中，可以执行命令 `mvn clean package`。
2.  打包完成后，会在 `target` 目录下生成一个JAR文件（例如 `myapp.jar`）。
3.  将这个JAR文件部署到安装好的Tomcat等服务器的指定目录（如 `webapps`），并启动服务器。

**核心命令示例**：
```bash
mvn clean package
java -jar target/myapp.jar
```

---

### 方式二：使用构建工具插件直接运行

除了打包部署，我们还可以利用构建工具提供的插件来直接运行项目，这通常用于开发环境，非常便捷。

这种方式省去了手动部署的步骤。Maven和Gradle都提供了相应的Spring Boot插件，可以直接从命令行启动内嵌的服务器并运行应用。

以下是利用插件运行的命令：
-   **使用Maven插件**：执行 `mvn spring-boot:run` 命令。
-   **使用Gradle插件**：执行 `gradle bootRun` 命令。

![](img/6c66be51c78b41bbe385825004501ddb_1.png)

**核心命令示例**：
```bash
# Maven
mvn spring-boot:run

![](img/6c66be51c78b41bbe385825004501ddb_2.png)

# Gradle
gradle bootRun
```

---

![](img/6c66be51c78b41bbe385825004501ddb_3.png)

### 方式三：通过Java主方法启动

![](img/6c66be51c78b41bbe385825004501ddb_4.png)

最后，我们来探讨最核心的一种启动方式：通过编写Java主方法，调用Spring Boot启动类的 `run` 方法来初始化IOC容器。

![](img/6c66be51c78b41bbe385825004501ddb_5.png)

这是Spring Boot应用的标准启动方式。每个Spring Boot应用都有一个入口类，其中包含一个 `main` 方法。在这个方法中，我们调用 `SpringApplication.run()` 来启动应用，该方法会完成IOC容器的初始化、自动配置等一系列启动过程。

**核心代码示例**：
```java
@SpringBootApplication
public class MyApplication {
    public static void main(String[] args) {
        SpringApplication.run(MyApplication.class, args);
    }
}
```

![](img/6c66be51c78b41bbe385825004501ddb_6.png)

---

### 总结

![](img/6c66be51c78b41bbe385825004501ddb_8.png)

本节课中我们一起学习了运行Spring Boot项目的三种主要方式：
1.  打包成JAR/WAR文件后部署到外部Servlet容器（如Tomcat）。
2.  使用Maven或Gradle的Spring Boot插件直接运行（`spring-boot:run` 或 `bootRun`）。
3.  通过Java主方法，调用 `SpringApplication.run()` 来启动应用并初始化IOC容器。

在面试中，清晰地阐述这三种方式及其基本流程，即可完整地回答相关问题。理解这些方式有助于你根据不同的环境（开发、测试、生产）选择最合适的启动策略。