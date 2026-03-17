SpringBoot 系列课程：P180：SpringBoot 可执行 Jar 与普通 Jar 的区别

在本节课中，我们将要学习 Spring Boot 项目打包生成的可执行 Jar 包与普通 Jar 包之间的核心区别。理解这一区别对于掌握 Spring Boot 的打包机制和项目部署至关重要。

这道面试题主要考察对 Spring Boot 框架的深入理解，常见于高级 Java 开发工程师的面试中，对应的薪资区间通常在 25K 到 40K 之间。

---

### 核心区别概述

Spring Boot 项目最终打包生成的 Jar 包是一个**可执行**的 Jar 包。因为它内嵌了 Web 服务器（如 Tomcat）和所有依赖，可以直接通过 `java -jar` 命令运行。

```bash
java -jar your-application.jar
```

然而，这种可执行 Jar 包**不能**作为普通的依赖库被其他项目直接引用。即使强行将其添加到其他项目的依赖中，也无法正常使用其中的类，因为这些类无法被加载到当前项目的类路径或 Spring 容器中。

---

### 内部结构差异

上一节我们介绍了核心功能区别，本节中我们来看看它们在文件结构上的具体差异。

普通 Jar 包解压后，其目录结构直接对应 Java 的包名，内部即是编译后的 `.class` 文件。

而 Spring Boot 打包生成的可执行 Jar 包，其内部结构则完全不同。解压后，你会在 `BOOT-INF/classes/` 目录下找到项目的代码，依赖库则位于 `BOOT-INF/lib/` 目录下。这种特殊的结构是导致它无法被直接引用的根本原因。

![](img/a796a94adec34e11c5840fc7988fefc0_1.png)

---

### 如何生成可引用的 Jar 包

如果希望将 Spring Boot 项目既作为可执行应用，又作为公共库被其他项目依赖，需要进行特殊配置。

以下是解决方案：在项目的 `pom.xml` 文件中增加插件配置，将项目打包成两个独立的 Jar 包。

```xml
<build>
    <plugins>
        <plugin>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-maven-plugin</artifactId>
            <configuration>
                <!-- 配置生成可执行jar -->
                <classifier>exec</classifier>
            </configuration>
        </plugin>
    </plugins>
</build>
```

通过此配置，Maven 打包后会生成两个文件：
1.  `your-application-exec.jar`: 可执行的 Fat Jar。
2.  `your-application.jar`: 普通的、不包含内嵌依赖的 Jar 包，可供其他项目引用。

通常，我们将公共的、需要被依赖的模块（例如 `common-starter`）打包成这种可引用的普通 Jar 包。

---

![](img/a796a94adec34e11c5840fc7988fefc0_3.png)

### 总结

![](img/a796a94adec34e11c5840fc7988fefc0_4.png)

本节课中我们一起学习了 Spring Boot 可执行 Jar 包与普通 Jar 包的关键区别。主要总结为三点：
1.  **可执行性**：Spring Boot Jar 内嵌容器，可通过 `java -jar` 直接运行；普通 Jar 不行。
2.  **可依赖性**：Spring Boot 可执行 Jar 因其特殊结构，无法被其他项目直接依赖；普通 Jar 可以。
3.  **内部结构**：两者解压后的目录结构截然不同，这是功能差异的物理体现。

理解这些区别，有助于在项目架构中正确地进行模块划分、依赖管理和构建部署。