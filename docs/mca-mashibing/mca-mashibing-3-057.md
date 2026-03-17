# 057：Spring Boot 配置文件及区别 🛠️

![](img/76918256075277321f31f60e7debe7f5_1.png)

![](img/76918256075277321f31f60e7debe7f5_3.png)

在本节课中，我们将要学习 Spring Boot 中配置文件的使用方法，了解不同配置文件格式的区别，并掌握如何将配置文件中的属性注入到 Java 类中。

![](img/76918256075277321f31f60e7debe7f5_5.png)

---

![](img/76918256075277321f31f60e7debe7f5_7.png)

![](img/76918256075277321f31f60e7debe7f5_9.png)

## 创建 Spring Boot 项目 🚀

![](img/76918256075277321f31f60e7debe7f5_11.png)

上一节我们介绍了通过 Spring Initializr 网站创建项目。本节中我们来看看如何在 IntelliJ IDEA 中直接创建 Spring Boot 项目。

![](img/76918256075277321f31f60e7debe7f5_13.png)

![](img/76918256075277321f31f60e7debe7f5_15.png)

在 IntelliJ IDEA 中创建项目非常简单。以下是具体步骤：

![](img/76918256075277321f31f60e7debe7f5_17.png)

![](img/76918256075277321f31f60e7debe7f5_19.png)

1.  选择 `Spring Initializr`。
2.  使用默认的网址，点击 `Next`。
3.  填写项目信息（如 Group、Artifact），与网站创建时一致。
4.  点击 `Next`，选择项目所需的依赖（如 Web、DevTools）。
5.  点击 `Next`，选择项目存储目录并完成创建。

![](img/76918256075277321f31f60e7debe7f5_21.png)

创建完成后，项目的目录结构与之前通过网站创建的一模一样，可以直接使用。

![](img/76918256075277321f31f60e7debe7f5_23.png)

![](img/76918256075277321f31f60e7debe7f5_25.png)

![](img/76918256075277321f31f60e7debe7f5_27.png)

![](img/76918256075277321f31f60e7debe7f5_29.png)

---

![](img/76918256075277321f31f60e7debe7f5_31.png)

![](img/76918256075277321f31f60e7debe7f5_33.png)

## 自定义启动 Banner 🎨

![](img/76918256075277321f31f60e7debe7f5_35.png)

Spring Boot 启动时会输出默认的 `SPRING` 字样。我们可以自定义这个启动 Banner。

自定义 Banner 的方法如下：

![](img/76918256075277321f31f60e7debe7f5_37.png)

1.  在 `src/main/resources` 目录下创建一个名为 `banner.txt` 的文件。
2.  将自定义的 ASCII 艺术字粘贴到该文件中。

以下是两个可以生成 ASCII 艺术字的网站：
*   `https://www.bootschool.net/ascii`
*   `https://patorjk.com/software/taag/`

启动项目后，控制台将显示你自定义的 Banner。这只是一个有趣的小工具，实际开发中通常不需要修改。

![](img/76918256075277321f31f60e7debe7f5_39.png)

---

![](img/76918256075277321f31f60e7debe7f5_41.png)

## 项目打包与运行 📦

Spring Boot 项目可以方便地打包成可执行的 JAR 文件，并在服务器上运行。

以下是运行方式：

1.  在 Maven 面板中执行 `package` 命令，生成 JAR 文件。
2.  在 `target` 目录下找到生成的 JAR 文件。
3.  使用 `java -jar` 命令运行该 JAR 文件。

**代码示例：**
```bash
java -jar your-project-name.jar
```
这样，项目就可以脱离 IDE，在任何安装了 Java 环境的服务器上运行。

---

![](img/76918256075277321f31f60e7debe7f5_43.png)

![](img/76918256075277321f31f60e7debe7f5_45.png)

## 配置文件格式：Properties vs YAML ⚙️

Spring Boot 支持两种主要的配置文件格式：`.properties` 和 `.yml`/`.yaml`。

![](img/76918256075277321f31f60e7debe7f5_47.png)

**Properties 格式** 使用 `key=value` 的格式。
**YAML 格式** 使用 `key: value` 的格式，通过缩进来表示层级关系。

YAML 格式在配置具有层级结构的数据时更加简洁清晰，因此 Spring Boot 官方推荐使用 YAML。

**示例：设置服务器端口**

*   **Properties 格式 (`application.properties`)**:
    ```
    server.port=8081
    ```
*   **YAML 格式 (`application.yml`)**:
    ```yaml
    server:
      port: 8082
    ```
**注意**：在 YAML 文件中，冒号 `:` 后面必须有一个空格。

![](img/76918256075277321f31f60e7debe7f5_49.png)

当两种格式的配置文件同时存在时，Spring Boot 默认优先使用 `.properties` 文件的配置。

---

## 注入自定义配置属性 🔧

除了 Spring Boot 内置的配置，我们还可以在配置文件中定义自己的属性，并将其注入到 Java Bean 中。

以下是实现步骤：

1.  在 `application.yml` 中定义自定义属性。
    ```yaml
    person:
      name: 张三
      age: 12
      sex: 男
      hobby:
        - book
        - movie
        - game
    ```
2.  创建一个 Java 类，并使用 `@ConfigurationProperties` 注解来批量注入属性。
    ```java
    @Component
    @ConfigurationProperties(prefix = "person")
    public class Person {
        private String name;
        private Integer age;
        private String sex;
        private List<String> hobby;
        // 省略 getter, setter, toString 方法
    }
    ```
3.  在测试类中注入 `Person` 对象并打印，即可看到属性值已被成功加载。

---

## 注解 `@ConfigurationProperties` 与 `@Value` 的区别 🔍

`@ConfigurationProperties` 和 `@Value` 都用于注入配置属性，但两者有以下区别：

以下是主要区别点：

![](img/76918256075277321f31f60e7debe7f5_51.png)

![](img/76918256075277321f31f60e7debe7f5_53.png)

*   **功能**：`@ConfigurationProperties` 支持**批量注入**配置文件中的属性；`@Value` 只能**逐个指定**注入。
*   **松散绑定**：`@ConfigurationProperties` 支持松散绑定（如配置文件中 `last-name` 对应 Java 属性 `lastName`），`@Value` 不支持。
*   **SpEL 表达式**：`@Value` 支持 SpEL 表达式，`@ConfigurationProperties` 不支持。
*   **JSR303 数据校验**：`@ConfigurationProperties` 支持使用 `@Validated` 注解进行数据校验（如邮箱格式），`@Value` 不支持。
*   **复杂类型封装**：`@ConfigurationProperties` 可以封装 Map、List 等复杂类型，`@Value` 通常用于注入简单值。

因此，当需要注入多个相关属性时，使用 `@ConfigurationProperties` 更为方便和强大。

![](img/76918256075277321f31f60e7debe7f5_55.png)

---

![](img/76918256075277321f31f60e7debe7f5_57.png)

## 注解的本质与自定义 ✨

`@ConfigurationProperties` 和 `@Value` 都是注解。注解的本质是 Java 提供的一种元数据机制，其核心原理是**反射**。

![](img/76918256075277321f31f60e7debe7f5_59.png)

![](img/76918256075277321f31f60e7debe7f5_61.png)

Java 定义了四个**元注解**，用于描述注解本身的行为：

*   **`@Target`**：指定注解可以应用的目标（如类、方法、字段）。
*   **`@Retention`**：指定注解的保留策略（源码级、类文件级、运行时级）。
*   **`@Documented`**：指定注解是否包含在 Javadoc 中。
*   **`@Inherited`**：指定注解是否可以被继承。

![](img/76918256075277321f31f60e7debe7f5_63.png)

**自定义注解示例：**
```java
@Target({ElementType.FIELD, ElementType.METHOD}) // 可用于字段和方法
@Retention(RetentionPolicy.RUNTIME) // 运行时保留
public @interface MyAnnotation {
    String name() default "张三"; // 定义一个带默认值的属性
}
```
定义好注解后，就可以在代码中使用 `@MyAnnotation(name="李四")`。框架通过反射读取注解信息，并执行相应的逻辑。理解这些有助于阅读 Spring Boot 等框架的源码。

![](img/76918256075277321f31f60e7debe7f5_65.png)

---

![](img/76918256075277321f31f60e7debe7f5_67.png)

![](img/76918256075277321f31f60e7debe7f5_69.png)

## 总结 📚

本节课中我们一起学习了：
1.  在 IntelliJ IDEA 中创建 Spring Boot 项目。
2.  自定义项目启动 Banner。
3.  将项目打包成可执行的 JAR 文件并运行。
4.  认识了 Properties 和 YAML 两种配置文件格式及其区别。
5.  掌握了如何使用 `@ConfigurationProperties` 和 `@Value` 注解将配置文件中的属性注入到 Bean 中，并了解了两者的差异。
6.  探讨了注解的本质和元注解的作用，为理解框架底层原理打下基础。

![](img/76918256075277321f31f60e7debe7f5_71.png)

![](img/76918256075277321f31f60e7debe7f5_73.png)

配置文件是 Spring Boot 简化配置的关键，熟练掌握其用法能极大提升开发效率。