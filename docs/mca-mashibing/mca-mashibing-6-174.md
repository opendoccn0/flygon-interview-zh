Spring Boot 配置管理：P174：如何定义多套不同环境配置？ 🛠️

在本节课中，我们将学习如何在 Spring Boot 项目中定义和管理多套不同环境的配置。这是中级 Java 开发工程师需要掌握的一项核心技能，通常用于区分开发、测试和生产等环境。

---

### 概述

Spring Boot 项目通常需要适应不同的运行环境，例如开发环境、测试环境和生产环境。每个环境可能有不同的数据库连接、服务地址等配置。本节将介绍如何通过配置文件来管理这些差异。

---

### 环境配置的基本原理

首先，我们需要知道 Spring Boot 的配置通常基于 `.properties` 文件或 `.yml`/`.yaml` 文件。为了支持多环境，我们会为每个环境创建独立的配置文件。

以下是创建多环境配置的步骤：

![](img/b9dc4d2c90babaf6876cf96771d95766_1.png)

1.  **创建环境特定的配置文件**：为每个环境（如开发、测试、生产）创建一个配置文件，文件名格式为 `application-{环境标识}.properties` 或 `application-{环境标识}.yml`。
    *   例如：`application-dev.yml`（开发环境）、`application-test.yml`（测试环境）、`application-prod.yml`（生产环境）。

2.  **在主配置文件中激活指定环境**：在通用的 `application.properties` 或 `application.yml` 文件中，通过 `spring.profiles.active` 属性来指定当前激活的环境。
    *   例如，在 `application.yml` 中设置：`spring.profiles.active: dev`，项目启动时就会加载 `application-dev.yml` 中的配置。

通过这种方式，你只需修改主配置文件中的一个属性，即可切换整个项目的运行环境。

---

### 配置文件格式选择

Spring Boot 支持两种主要的配置文件格式：Properties 和 YAML。YAML 格式因其结构清晰、易于阅读，被 Spring Boot 官方推荐使用。

*   **Properties 格式示例**：
    ```properties
    spring.profiles.active=dev
    server.port=8080
    ```

*   **YAML 格式示例**：
    ```yaml
    spring:
      profiles:
        active: dev
    server:
      port: 8080
    ```

你可以根据团队习惯选择其中一种。如果使用 YAML 格式，只需一个 `application.yml` 文件即可，无需再保留 `application.properties` 文件。

---

![](img/b9dc4d2c90babaf6876cf96771d95766_3.png)

### 总结

本节课我们一起学习了 Spring Boot 中管理多环境配置的方法。核心步骤是：
1.  为每个环境创建独立的配置文件（如 `application-dev.yml`）。
2.  在主配置文件（`application.yml`）中，使用 `spring.profiles.active` 属性来指定当前激活的环境。

![](img/b9dc4d2c90babaf6876cf96771d95766_4.png)

掌握这项技能，可以让你轻松地在不同部署环境间切换配置，是开发企业级应用的基础。