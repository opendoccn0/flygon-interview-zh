# 186：SpringBoot自动装配的核心配置文件有哪些？ 🔧

在本节课中，我们将学习SpringBoot自动装配机制背后的核心配置文件。理解这些文件是掌握SpringBoot自动装配原理的关键，也是高级Java工程师面试中的常见考点。

上一节我们介绍了SpringBoot自动装配的基本概念，本节中我们来看看支撑这一机制的两个核心配置文件。

## 源码入口分析

![](img/d354a4d096496984e4b5b9f070fc7847_1.png)

SpringBoot的自动装配功能主要由 `@SpringBootApplication` 注解驱动。我们可以通过分析这个注解来找到核心配置文件的线索。

```java
@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class, args);
    }
}
```

`@SpringBootApplication` 注解是一个组合注解，其中包含了 `@EnableAutoConfiguration` 注解。这个注解是开启自动装配功能的关键。

## 核心配置文件一：META-INF/spring.factories

![](img/d354a4d096496984e4b5b9f070fc7847_3.png)

在 `@EnableAutoConfiguration` 注解中，通过 `@Import` 注解导入了 `AutoConfigurationImportSelector` 类。这个类负责加载自动配置类。

以下是其关键方法 `selectImports` 的简化逻辑：

```java
public String[] selectImports(AnnotationMetadata annotationMetadata) {
    // 1. 检查自动装配开关是否开启
    if (!isEnabled(annotationMetadata)) {
        return NO_IMPORTS;
    }
    // 2. 获取所有候选的自动配置类
    AutoConfigurationEntry autoConfigurationEntry = getAutoConfigurationEntry(annotationMetadata);
    return StringUtils.toStringArray(autoConfigurationEntry.getConfigurations());
}
```

在 `getAutoConfigurationEntry` 方法内部，会调用 `getCandidateConfigurations` 方法。该方法会从 `META-INF/spring.factories` 文件中读取配置。

**作用**：该文件是一个“候选列表”，它定义了所有可能被SpringBoot加载的自动配置类。其内容格式如下：

```
org.springframework.boot.autoconfigure.EnableAutoConfiguration=\
com.example.MyAutoConfiguration,\
com.example.AnotherAutoConfiguration
```

## 核心配置文件二：META-INF/spring-autoconfigure-metadata.properties

从 `spring.factories` 获取到所有候选配置类后，SpringBoot并不会全部加载。它会进行一轮过滤，以提高启动效率。

过滤的依据就是第二个核心配置文件：`META-INF/spring-autoconfigure-metadata.properties`。

在 `AutoConfigurationImportSelector` 的筛选过程中，会使用 `AutoConfigurationMetadataLoader` 加载此文件。该文件包含了配置类的条件化加载元数据，例如某个配置类必须在特定类存在于类路径时才生效。

**作用**：该文件是一个“过滤规则”文件，它帮助SpringBoot在启动初期就快速排除掉大量不符合当前运行环境的配置类，从而减少不必要的类加载和Bean定义解析，显著提升应用启动速度。

![](img/d354a4d096496984e4b5b9f070fc7847_5.png)

## 配置文件总结

![](img/d354a4d096496984e4b5b9f070fc7847_7.png)

以下是两个核心配置文件的对比：

![](img/d354a4d096496984e4b5b9f070fc7847_9.png)

*   **META-INF/spring.factories**：定义了自动配置的“候选池”。SpringBoot会从这里读取所有可能的配置类全限定名。
*   **META-INF/spring-autoconfigure-metadata.properties**：定义了自动配置的“过滤规则”。SpringBoot利用这里的元数据对候选池进行快速筛选，只保留符合条件的配置类进行后续加载。

![](img/d354a4d096496984e4b5b9f070fc7847_11.png)

本节课中我们一起学习了SpringBoot自动装配的两个核心配置文件。第一个文件 `spring.factories` 提供了所有可能的配置，第二个文件 `spring-autoconfigure-metadata.properties` 则提供了高效的过滤机制。理解它们的作用，是深入掌握SpringBoot自动装配原理和进行性能调优的基础。