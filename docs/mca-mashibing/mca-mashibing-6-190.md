Spring Boot 安全实践：P190：如何实现 SpringBoot 应用程序的安全性

在本节课中，我们将学习如何为 Spring Boot 应用程序实现安全性。这是一个在高级工程师面试中常见的问题，主要考察对 Spring Boot 框架及其安全机制的理解。

---

### 概述

实现 Spring Boot 应用程序的安全性，核心在于理解其安全机制并正确配置。Spring Boot 本身并不直接提供完整的安全功能，而是依赖于 Spring Security 这样的安全框架。因此，实现安全性的关键在于引入并正确配置 Spring Security。

上一节我们介绍了实现安全性的基本思路，本节中我们来看看具体的实现步骤。

---

### 核心步骤

以下是实现 Spring Boot 应用程序安全性的主要步骤。

1.  **添加安全依赖**
    首先，需要在项目的 `pom.xml` 文件中添加 Spring Security 的起步依赖。
    ```xml
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-security</artifactId>
    </dependency>
    ```

2.  **创建安全配置类**
    仅添加依赖是不够的，还需要进行安全配置。为此，需要创建一个配置类。

3.  **扩展配置基类**
    这个配置类必须扩展 `WebSecurityConfigurerAdapter` 类。
    ```java
    @Configuration
    @EnableWebSecurity
    public class SecurityConfig extends WebSecurityConfigurerAdapter {
        // 配置内容将写在这里
    }
    ```

![](img/f4b4843eb77211be359575096067ffac_1.png)

4.  **覆盖配置方法**
    在配置类中，需要覆盖 `WebSecurityConfigurerAdapter` 类中的原生方法，以定义具体的安全规则，例如哪些路径需要认证、使用何种登录方式等。
    ```java
    @Override
    protected void configure(HttpSecurity http) throws Exception {
        http
            .authorizeRequests()
            .antMatchers("/", "/home").permitAll() // 允许所有人访问首页
            .anyRequest().authenticated() // 其他所有请求都需要认证
            .and()
            .formLogin() // 启用表单登录
            .loginPage("/login") // 自定义登录页
            .permitAll()
            .and()
            .logout()
            .permitAll();
    }
    ```

---

![](img/f4b4843eb77211be359575096067ffac_3.png)

### 总结

本节课中我们一起学习了为 Spring Boot 应用程序实现安全性的核心方法。关键在于引入 `spring-boot-starter-security` 依赖，并创建一个扩展了 `WebSecurityConfigurerAdapter` 的配置类，通过覆盖其 `configure` 方法来定义具体的安全策略。掌握这些步骤，是理解和实现 Spring Boot 安全性的基础。