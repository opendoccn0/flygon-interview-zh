# 176：Spring Boot 有哪几种读取配置的方式 📚

在本节课中，我们将学习 Spring Boot 框架中读取外部配置的几种核心方式。理解这些方式及其适用场景，是应对相关面试题和进行实际项目开发的关键。

Spring Boot 默认支持两种格式的配置文件：`application.properties` 和 `application.yml`。配置文件查找的优先级是：优先加载 `.properties` 文件，其次才是 `.yml` 文件。

上一节我们介绍了配置文件的基础格式，本节中我们来看看具体的读取方式。

## 方式一：@PropertySource 注解

![](img/42213385d8edca43eccaf22cf32b0011_1.png)

`@PropertySource` 注解用于指定自定义资源文件的加载位置。它不仅能读取 `.properties` 文件，也能读取 `.yml` 文件。通过配合自定义的 `PropertySourceFactory` 和 YAML 解析器，可以实现对 YAML 文件的解析。

以下是使用 `@PropertySource` 的示例代码：

```java
@Configuration
@PropertySource(value = "classpath:custom-config.yml", factory = YamlPropertySourceFactory.class)
public class AppConfig {
    // 配置类内容
}
```

![](img/42213385d8edca43eccaf22cf32b0011_3.png)

## 方式二：@Value 注解

![](img/42213385d8edca43eccaf22cf32b0011_4.png)

`@Value` 注解是较为常用的一种方式。它适用于属性较少的对象，可以直接在对象的字段上使用 `@Value` 注解，并通过 `${}` 占位符注入配置文件中对应的属性值。同时，需要声明当前类为配置类（例如使用 `@Component` 或 `@Configuration`）。

以下是使用 `@Value` 的示例代码：

```java
@Component
public class MyComponent {
    @Value("${server.port}")
    private String serverPort;
}
```

## 方式三：Environment 接口

`Environment` 是 Spring 核心包中的一个接口，专门用于读取配置属性。通过 `@Autowired` 自动注入或 `@Resource` 注入 `Environment` 实例，然后调用其 `getProperty()` 方法来获取指定配置项的值。

以下是使用 `Environment` 的示例代码：

![](img/42213385d8edca43eccaf22cf32b0011_6.png)

![](img/42213385d8edca43eccaf22cf32b0011_7.png)

```java
@Component
public class MyComponent {
    @Autowired
    private Environment env;

    public void someMethod() {
        String port = env.getProperty("server.port");
    }
}
```

![](img/42213385d8edca43eccaf22cf32b0011_8.png)

## 方式四：@ConfigurationProperties 注解

![](img/42213385d8edca43eccaf22cf32b0011_9.png)

![](img/42213385d8edca43eccaf22cf32b0011_10.png)

当需要绑定的配置属性较多时，推荐使用 `@ConfigurationProperties` 注解。这种方式避免了在每个字段上都使用 `@Value` 注解的繁琐。只需在类上使用 `@ConfigurationProperties` 注解，并指定配置属性的前缀即可。

![](img/42213385d8edca43eccaf22cf32b0011_11.png)

以下是使用 `@ConfigurationProperties` 的示例代码：

```java
@Component
@ConfigurationProperties(prefix = "myapp")
public class MyAppProperties {
    private String name;
    private int version;
    // 标准的 getter 和 setter 方法
}
```

![](img/42213385d8edca43eccaf22cf32b0011_13.png)

本节课中我们一起学习了 Spring Boot 读取配置的四种主要方式：`@PropertySource`、`@Value`、`Environment` 接口和 `@ConfigurationProperties`。掌握每种方式的特点和适用场景，例如 `@Value` 适合简单属性注入，而 `@ConfigurationProperties` 适合绑定大量属性，是回答此类面试题和进行高效开发的基础。