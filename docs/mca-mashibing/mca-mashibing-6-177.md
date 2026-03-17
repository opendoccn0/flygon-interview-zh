Spring Boot面试题精讲：P177：Spring Boot支持的日志框架与默认选择 📝

在本节课中，我们将学习Spring Boot支持的日志框架，并明确其推荐和默认的日志框架是哪一个。这道面试题主要考察开发者对Spring Boot日志体系的理解。

---

### **Spring Boot支持的日志框架**

Spring Boot为Java应用提供了灵活的日志记录支持，它兼容多种主流的日志框架。

以下是Spring Boot官方支持的三种主要日志框架：

1.  **Java Util Logging (JUL)**
    这是Java平台自带的日志框架。当你在代码中使用 `java.util.logging.Logger` 进行日志记录时，使用的就是此框架。

2.  **Log4j 2**
    这是一个功能强大且高效的日志框架。如果需要在项目中使用Log4j 2，你需要在Spring Boot的起步依赖中排除默认的日志框架。

3.  **Logback**
    这是Log4j框架的改进版，由同一作者开发，性能更优，并且是Spring Boot的**默认选择**。

---

![](img/10fe3579d355607056a5fa1780d8a8e7_1.png)

### **默认与推荐的日志框架**

上一节我们介绍了Spring Boot支持的几种日志框架，本节中我们来看看它的默认和推荐配置。

![](img/10fe3579d355607056a5fa1780d8a8e7_2.png)

如果你使用Spring Boot的Starter作为项目起步依赖（例如 `spring-boot-starter-web`），Spring Boot将**默认使用Logback作为日志框架**。这是因为大多数Starter都依赖于 `spring-boot-starter-logging`，而它自动引入了Logback。

![](img/10fe3579d355607056a5fa1780d8a8e7_3.png)

因此，当你需要引入其他日志框架（如Log4j 2）时，必须先将默认的Logback依赖排除，否则会导致库冲突。排除依赖的示例代码如下（Maven配置）：

![](img/10fe3579d355607056a5fa1780d8a8e7_4.png)

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
    <exclusions>
        <exclusion>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-logging</artifactId>
        </exclusion>
    </exclusions>
</dependency>
```

![](img/10fe3579d355607056a5fa1780d8a8e7_5.png)

---

![](img/10fe3579d355607056a5fa1780d8a8e7_6.png)

### **总结**

本节课中我们一起学习了Spring Boot的日志框架支持。关键点在于：Spring Boot支持JUL、Log4j 2和Logback；其中，**Logback是使用Starter时的默认且推荐的日志框架**。在需要更换框架时，务必记得排除默认的Logback依赖以避免冲突。