# 059：配置文件优先级与多环境配置 🚀

在本节课中，我们将要学习Spring Boot配置文件的存放位置及其优先级规则，以及如何配置多环境（如开发、测试、生产）的配置文件。理解这些概念能帮助你更灵活地管理不同场景下的应用配置。

![](img/34a35ef79c7b00ab3a37343964cd1bdc_1.png)

![](img/34a35ef79c7b00ab3a37343964cd1bdc_3.png)

## 配置文件位置的优先级 📊

![](img/34a35ef79c7b00ab3a37343964cd1bdc_5.png)

上一节我们介绍了配置文件的基本写法，本节中我们来看看配置文件的存放位置。Spring Boot允许在多个目录下放置配置文件，但这些位置有明确的优先级顺序。

以下是Spring Boot官方定义的四个配置文件路径，按优先级从高到低排列：

![](img/34a35ef79c7b00ab3a37343964cd1bdc_7.png)

![](img/34a35ef79c7b00ab3a37343964cd1bdc_9.png)

1.  **`file:./config/`**：当前项目根目录下的 `/config` 子目录。
2.  **`file:./`**：当前项目的根目录。
3.  **`classpath:/config/`**：类路径（通常是 `src/main/resources`）下的 `/config` 子目录。
4.  **`classpath:/`**：类路径（通常是 `src/main/resources`）的根目录。

![](img/34a35ef79c7b00ab3a37343964cd1bdc_11.png)

当存在多个同名配置文件（如 `application.yml`）时，Spring Boot会按照上述优先级加载，高优先级配置会覆盖低优先级配置中的相同属性。

![](img/34a35ef79c7b00ab3a37343964cd1bdc_13.png)

为了验证这个优先级，我们可以进行一个简单的测试。创建四个 `application.yml` 文件，分别设置不同的服务器端口：

*   在 `./config/` 目录下的文件设置 `server.port: 8081`
*   在 `./` 目录下的文件设置 `server.port: 8082`
*   在 `classpath:/config/` 目录下的文件设置 `server.port: 8083`
*   在 `classpath:/` 目录下的文件设置 `server.port: 8084`

![](img/34a35ef79c7b00ab3a37343964cd1bdc_15.png)

依次启动应用并删除高优先级的配置文件，观察端口号的变化，可以直观地看到配置的加载顺序。

在实际开发中，如果配置文件数量不多，通常直接放在 `classpath:/`（即 `resources` 目录下）即可。如果配置较多希望分类管理，可以放入 `classpath:/config/` 目录。

## 属性值的表达式支持 🔢

![](img/34a35ef79c7b00ab3a37343964cd1bdc_17.png)

在配置文件中，除了直接赋值，Spring Boot还支持简单的SpEL表达式。这意味着你可以进行基本的运算。

例如，在 `application.yml` 中，可以这样写：
```yaml
myapp:
  calculatedValue: #{1 + 2}
```
或者在Java类中使用 `@Value` 注解注入时：
```java
@Value("#{1 + 2}")
private int calculatedValue;
```
这样，`calculatedValue` 属性的值将是计算结果 `3`。虽然这个功能存在，但在实际配置中直接使用表达式的情况并不常见。

## 多环境配置 🔄

![](img/34a35ef79c7b00ab3a37343964cd1bdc_19.png)

在实际项目中，我们通常需要为开发、测试、生产等不同环境准备不同的配置（如数据库地址、日志级别）。Spring Boot提供了简便的多环境配置支持。

![](img/34a35ef79c7b00ab3a37343964cd1bdc_21.png)

以下是配置多环境的步骤：

1.  在 `resources` 目录下，创建多个配置文件，命名格式为 `application-{profile}.yml`。
    *   例如：`application-dev.yml` (开发环境)
    *   例如：`application-test.yml` (测试环境)
    *   例如：`application-prod.yml` (生产环境)

2.  在每个文件中配置对应环境的属性。例如，在 `application-dev.yml` 中设置开发端口：
    ```yaml
    server:
      port: 8080
    ```
    在 `application-test.yml` 中设置测试端口：
    ```yaml
    server:
      port: 8081
    ```

![](img/34a35ef79c7b00ab3a37343964cd1bdc_23.png)

3.  在主配置文件 `application.yml` 中，使用 `spring.profiles.active` 属性来激活指定的环境配置。
    ```yaml
    spring:
      profiles:
        active: dev # 激活开发环境配置
    ```
    启动应用时，将加载 `application.yml` 和 `application-dev.yml` 的配置，且后者中定义的属性会覆盖前者中的相同属性。

你也可以在启动应用时通过命令行参数来指定激活的环境，这为部署提供了极大的灵活性：
```bash
java -jar myapp.jar --spring.profiles.active=prod
```

多环境配置同样适用于 `.properties` 文件，规则与 `.yml` 文件一致，只是语法格式不同。

## 总结 📝

本节课中我们一起学习了Spring Boot配置文件的核心知识。我们明确了配置文件的四个标准存放位置及其优先级规则，这有助于我们理解配置的生效顺序。我们还了解了配置属性支持简单的表达式计算。最后，我们重点掌握了如何通过 `application-{profile}.yml` 的命名约定和 `spring.profiles.active` 配置项来轻松管理多套环境配置，这是实际项目开发中不可或缺的技能。

![](img/34a35ef79c7b00ab3a37343964cd1bdc_25.png)

Spring Boot的官方文档对配置有非常详尽的说明，建议课后进一步阅读以掌握更多高级特性和最佳实践。