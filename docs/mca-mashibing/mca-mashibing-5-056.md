# 056：什么是微服务架构？ 🚀

![](img/d50c2cf64a2c84faaeb5a7fc48a57870_1.png)

![](img/d50c2cf64a2c84faaeb5a7fc48a57870_3.png)

![](img/d50c2cf64a2c84faaeb5a7fc48a57870_5.png)

在本节课中，我们将要学习 Spring Boot 的基本概念，并澄清一个常见的误解：Spring Boot 与微服务架构的关系。我们将通过官方定义、核心特点以及架构演变图来帮助你建立清晰的认识。

![](img/d50c2cf64a2c84faaeb5a7fc48a57870_7.png)

---

![](img/d50c2cf64a2c84faaeb5a7fc48a57870_9.png)

![](img/d50c2cf64a2c84faaeb5a7fc48a57870_11.png)

## 课程概述

首先，让我们明确 Spring Boot 的官方定位。根据官网描述，Spring Boot 是构建所有基于 Spring 的应用程序的**启动点**。它的设计目标是让你能够**尽快**地搭建并运行应用，同时**最小化** Spring 的配置工作。

![](img/d50c2cf64a2c84faaeb5a7fc48a57870_13.png)

Spring Boot 的核心特点包括：
*   **快速启动**：通过 Spring Initializr，可以在几秒钟内完成项目初始化。
*   **构建万物**：支持 RESTful API、WebSocket、流处理任务等多种应用类型。
*   **简化安全**：提供了更简单的安全配置。
*   **数据支持**：对 SQL 和 NoSQL 数据库提供了丰富的支持。
*   **内嵌容器**：内置了 Tomcat、Jetty 或 Undertow 等服务器。
*   **开发工具**：包含热加载、自动重启等提高开发效率的工具。

![](img/d50c2cf64a2c84faaeb5a7fc48a57870_15.png)

从以上描述可以看出，Spring Boot 的官方定义中**并未提及**微服务。它本质上是一个用于**简化 Spring 应用初始搭建和开发过程**的工具。

![](img/d50c2cf64a2c84faaeb5a7fc48a57870_17.png)

![](img/d50c2cf64a2c84faaeb5a7fc48a57870_19.png)

![](img/d50c2cf64a2c84faaeb5a7fc48a57870_21.png)

---

![](img/d50c2cf64a2c84faaeb5a7fc48a57870_23.png)

## 架构演变之路

![](img/d50c2cf64a2c84faaeb5a7fc48a57870_25.png)

![](img/d50c2cf64a2c84faaeb5a7fc48a57870_27.png)

上一节我们介绍了 Spring Boot 的定位，本节中我们来看看软件开发架构是如何演变的，这有助于我们理解微服务出现的背景。

![](img/d50c2cf64a2c84faaeb5a7fc48a57870_29.png)

![](img/d50c2cf64a2c84faaeb5a7fc48a57870_31.png)

软件架构主要经历了以下几个阶段：

![](img/d50c2cf64a2c84faaeb5a7fc48a57870_33.png)

1.  **单体架构 (Monolithic Architecture)**
    *   描述：将一个应用中的所有服务都包含在一个程序里。所有的功能模块（如数据库访问、Web 界面）都被打包到一个可执行文件（如 WAR 或 JAR 包）中。
    *   公式：`应用程序 = 所有功能模块的集合体`

2.  **SOA 架构 (Service-Oriented Architecture)**
    *   描述：一种组件模型，将应用程序的不同功能单元拆分为“服务”。这些服务通过定义良好的接口和契约进行通信，且接口独立于硬件、操作系统和编程语言。
    *   核心概念：**RPC (远程过程调用)** 是其中一种重要的通信机制。

![](img/d50c2cf64a2c84faaeb5a7fc48a57870_35.png)

![](img/d50c2cf64a2c84faaeb5a7fc48a57870_37.png)

3.  **微服务架构 (Microservices Architecture)**
    *   描述：一种将单个应用程序作为一套**小型服务**来开发的方法。每个服务都在自己的进程中运行，并通过轻量级机制（通常是 HTTP 资源 API）进行通信。这些服务围绕业务功能构建，可以**独立部署**，并由不同的团队使用不同的技术栈进行管理。
    *   核心特点：**服务拆分**、**独立进程**、**轻量级通信**、**围绕业务**、**独立部署**。

![](img/d50c2cf64a2c84faaeb5a7fc48a57870_39.png)

![](img/d50c2cf64a2c84faaeb5a7fc48a57870_41.png)

![](img/d50c2cf64a2c84faaeb5a7fc48a57870_43.png)

![](img/d50c2cf64a2c84faaeb5a7fc48a57870_45.png)

为了更直观地理解，我们可以参考微服务官方论文中的架构演变图：
*   **整体架构**：所有功能组件（如 A、B、C、D）都紧密耦合在一个单一的进程内。
*   **服务拆分**：每个功能组件被拆分为独立的服务。
*   **集群化部署**：每个独立服务可以被部署到多台物理服务器上，形成集群，共同工作。

![](img/d50c2cf64a2c84faaeb5a7fc48a57870_47.png)

![](img/d50c2cf64a2c84faaeb5a7fc48a57870_49.png)

这张图清晰地展示了从“大而全”的单体应用到“小而专”的、可独立伸缩的微服务集群的转变过程。

---

## 核心总结

本节课中我们一起学习了以下关键内容：

![](img/d50c2cf64a2c84faaeb5a7fc48a57870_51.png)

![](img/d50c2cf64a2c84faaeb5a7fc48a57870_53.png)

![](img/d50c2cf64a2c84faaeb5a7fc48a57870_55.png)

1.  **Spring Boot 的本质**：它是一个用于快速启动和简化 Spring 应用配置的**开发框架**，其本身并不等同于微服务。
2.  **微服务架构的定义**：微服务是一种**架构风格**，强调将应用拆分为一系列小型、自治的服务。
3.  **两者的关系**：Spring Boot 因其快速开发和“开箱即用”的特性，常被用作**构建单个微服务**的理想技术选型。可以说，Spring Boot 是用于**实现**微服务架构中单个服务的优秀工具之一。

![](img/d50c2cf64a2c84faaeb5a7fc48a57870_57.png)

![](img/d50c2cf64a2c84faaeb5a7fc48a57870_59.png)

![](img/d50c2cf64a2c84faaeb5a7fc48a57870_61.png)

因此，请记住：**Spring Boot ≠ 微服务**，但它是构建微服务体系中每个独立服务单元的利器。

![](img/d50c2cf64a2c84faaeb5a7fc48a57870_63.png)

![](img/d50c2cf64a2c84faaeb5a7fc48a57870_65.png)

![](img/d50c2cf64a2c84faaeb5a7fc48a57870_67.png)

![](img/d50c2cf64a2c84faaeb5a7fc48a57870_69.png)

---
*建议课后阅读官方微服务论文及其中文翻译，以加深对微服务核心思想的理解。*