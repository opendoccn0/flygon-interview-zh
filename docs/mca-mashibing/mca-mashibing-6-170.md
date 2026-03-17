Spring Boot 核心注解：P170：Import注解的三种用法 🧩

在本节课中，我们将要学习 Spring Boot 中 `@Import` 注解的三种核心用法。这道题常出现在面试中，考察的是对 Spring Boot 源码的理解深度。掌握这些用法，有助于你编写更灵活的组件和深入理解框架的启动机制。

![](img/022d80db9e38908131f03d8f2acd3597_1.png)

`@Import` 注解在 Spring Boot 中扮演着导入配置类的角色。它最常出现在 `@EnableAutoConfiguration` 注解的内部，用于动态地引入其他配置类或组件。接下来，我们将逐一探讨它的三种使用方式。

### 第一种用法：静态导入

第一种方式最为直接，即通过 `@Import` 注解直接指定需要注册到 Spring 容器中的类。这种方式被称为静态导入。

以下是静态导入的示例代码：

```java
@Import({Cat.class, Person.class, User.class})
@Configuration
public class AppConfig {
    // 无需再使用 @Bean 注解单独声明
    // @Bean
    // public Cat cat() { return new Cat(); }
}
```

运行程序后，`Cat`、`Person`、`User` 这三个类都会被成功注册为 Spring Bean。这种方式虽然简单，但灵活性较差。当需要导入的类很多时，注解参数会变得冗长，且无法在运行时根据条件决定导入哪些类。

![](img/022d80db9e38908131f03d8f2acd3597_3.png)

上一节我们介绍了最简单的静态导入，本节中我们来看看如何实现更灵活的、基于编程逻辑的导入方式。

### 第二种用法：实现 ImportSelector 接口

第二种方式通过编程动态决定要导入哪些类，这需要创建一个实现 `ImportSelector` 接口的类。

以下是实现 `ImportSelector` 接口的步骤：

1.  创建一个类，实现 `ImportSelector` 接口。
2.  实现接口中的 `selectImports` 方法，该方法返回一个字符串数组，包含了需要导入的类的**全限定名**。
3.  在 `@Import` 注解中引用这个 `ImportSelector` 实现类。

![](img/022d80db9e38908131f03d8f2acd3597_5.png)

示例代码如下：

```java
public class MyImportSelector implements ImportSelector {
    @Override
    public String[] selectImports(AnnotationMetadata importingClassMetadata) {
        // 可以在此处添加逻辑，动态决定返回哪些类
        // if (...) { ... }
        return new String[] {
            "com.example.Cat",
            "com.example.Person",
            "com.example.User"
        };
    }
}

![](img/022d80db9e38908131f03d8f2acd3597_7.png)

// 在配置类中使用
@Import(MyImportSelector.class)
@Configuration
public class AppConfig {
}
```

![](img/022d80db9e38908131f03d8f2acd3597_9.png)

通过这种方式，我们可以在 `selectImports` 方法内部编写判断逻辑，从而实现根据条件动态导入 Bean，灵活性大大增强。

![](img/022d80db9e38908131f03d8f2acd3597_11.png)

![](img/022d80db9e38908131f03d8f2acd3597_13.png)

我们刚刚学习了通过 `ImportSelector` 进行编程式导入，这提供了动态性。接下来，我们将探索功能最强大、控制粒度最细的第三种方式。

![](img/022d80db9e38908131f03d8f2acd3597_15.png)

### 第三种用法：实现 ImportBeanDefinitionRegistrar 接口

第三种方式提供了最精细的控制，它允许我们直接操作 Bean 的定义注册过程。这需要实现 `ImportBeanDefinitionRegistrar` 接口。

你可以将其理解为：`ImportSelector` 是“自动取款机”，你告诉它名字，它帮你完成注册；而 `ImportBeanDefinitionRegistrar` 是“银行柜台”，你可以亲手定义和操作每一个 Bean 的注册细节。

以下是实现 `ImportBeanDefinitionRegistrar` 接口的步骤：

![](img/022d80db9e38908131f03d8f2acd3597_17.png)

![](img/022d80db9e38908131f03d8f2acd3597_18.png)

1.  创建一个类，实现 `ImportBeanDefinitionRegistrar` 接口。
2.  实现接口中的 `registerBeanDefinitions` 方法，该方法提供了一个 `BeanDefinitionRegistry` 注册器。
3.  在方法内部，你可以手动创建并注册 `BeanDefinition`。

![](img/022d80db9e38908131f03d8f2acd3597_19.png)

![](img/022d80db9e38908131f03d8f2acd3597_20.png)

示例代码如下：

![](img/022d80db9e38908131f03d8f2acd3597_22.png)

```java
public class MyImportBeanDefinitionRegistrar implements ImportBeanDefinitionRegistrar {
    @Override
    public void registerBeanDefinitions(AnnotationMetadata importingClassMetadata, BeanDefinitionRegistry registry) {
        // 1. 创建一个 Bean 的定义（例如 RootBeanDefinition）
        RootBeanDefinition beanDefinition = new RootBeanDefinition(Cat.class);
        // 2. 可以设置 Bean 的属性、作用域等
        // beanDefinition.setScope(BeanDefinition.SCOPE_PROTOTYPE);
        // 3. 将 Bean 定义注册到容器中，并指定 Bean 的名称
        registry.registerBeanDefinition("myCat", beanDefinition);
    }
}

![](img/022d80db9e38908131f03d8f2acd3597_24.png)

// 在配置类中使用
@Import(MyImportBeanDefinitionRegistrar.class)
@Configuration
public class AppConfig {
}
```

这种方式提供了最高的灵活性，你可以在注册 Bean 时进行任何自定义操作，例如修改 Bean 的作用域、属性值，或根据复杂条件决定是否注册等。Spring Boot 内部的很多自动配置都采用了这种方式。

### 总结

本节课中我们一起学习了 `@Import` 注解的三种核心用法：
1.  **静态导入**：直接导入类，简单但不灵活。
2.  **实现 `ImportSelector` 接口**：编程式动态导入，可根据条件返回要导入的类名。
3.  **实现 `ImportBeanDefinitionRegistrar` 接口**：手动控制 Bean 定义注册过程，提供最精细的控制权。

![](img/022d80db9e38908131f03d8f2acd3597_26.png)

`@Import` 注解本身并非日常业务开发中的常用注解，但它对于编写可复用的 Spring 组件、Starter 包以及深入理解 Spring Boot 自动配置的源码至关重要。理解这三种方式的区别与适用场景，能帮助你更好地驾驭 Spring 框架。