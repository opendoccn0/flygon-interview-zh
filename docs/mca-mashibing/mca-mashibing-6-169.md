# 169：bootstrap.yml的意义 📚

在本节课中，我们将要学习Spring Boot中一个特殊的配置文件——`bootstrap.yml`。我们将探讨它存在的意义、与默认配置文件的区别，以及它在Spring Cloud环境中的关键作用。

## 默认配置文件概述

上一节我们介绍了课程背景，本节中我们来看看Spring Boot默认支持的配置文件。

![](img/0e66661502dbcd938dcf4a0d957e585f_1.png)

Spring Boot默认支持多种属性配置文件。以下是Spring Boot默认支持的四种属性文件格式：

![](img/0e66661502dbcd938dcf4a0d957e585f_2.png)

![](img/0e66661502dbcd938dcf4a0d957e585f_3.png)

*   `application.yml`
*   `application.yaml`
*   `application.properties`
*   `application.xml` (虽然使用较少，但确实被支持)

![](img/0e66661502dbcd938dcf4a0d957e585f_4.png)

其中，`application.properties`和`application.yml`是Spring Boot中最常使用的默认配置文件。

## bootstrap.yml的引入与作用

![](img/0e66661502dbcd938dcf4a0d957e585f_6.png)

既然已经有了默认的配置文件，为什么还需要`bootstrap.yml`或`bootstrap.properties`文件呢？

这是因为在Spring Cloud环境中，`bootstrap.yml`作为Spring Boot主应用启动之前的一个“父”配置文件。它是一个父容器文件，会优先于`application.yml`或`application.properties`启动。

这个父容器可以在Spring Boot主启动容器初始化之前，完成一些特定的加载和初始化操作。例如，一个典型的场景是：**从外部的配置中心（如Spring Cloud Config Server）加载配置信息**。`bootstrap.yml`会先加载配置中心的地址和认证信息，然后将配置中心中的配置拉取并加载到环境中，之后主应用才正式启动。

![](img/0e66661502dbcd938dcf4a0d957e585f_8.png)

因此，`bootstrap.yml`的核心意义在于**它拥有更高的优先级，用于配置那些需要在应用主上下文启动之前就必须加载的属性**，特别是与外部配置系统相关的属性。

![](img/0e66661502dbcd938dcf4a0d957e585f_9.png)

![](img/0e66661502dbcd938dcf4a0d957e585f_10.png)

## 总结

![](img/0e66661502dbcd938dcf4a0d957e585f_11.png)

本节课中我们一起学习了`bootstrap.yml`配置文件的意义。我们了解到，在Spring Boot中，虽然`application.*`是默认配置文件，但在Spring Cloud架构下，`bootstrap.yml`作为一个优先加载的父配置文件，承担着初始化外部配置（如连接配置中心）的关键角色，确保了应用在启动时就能获取到必要的远程配置信息。