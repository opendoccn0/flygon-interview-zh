# 053：互联网架构演变之路

![](img/954b4faa5c63fa3532268eaee3b958d9_0.png)

在本节课中，我们将一起回顾互联网架构的演变历程。理解这一发展脉络，有助于我们更好地认识Spring Boot等现代框架诞生的背景和解决的问题。

## 架构演变概述

上一节我们介绍了课程的整体安排，本节中我们来看看互联网架构是如何一步步发展到今天的。

![](img/954b4faa5c63fa3532268eaee3b958d9_2.png)

随着互联网的发展，网站应用的规模不断扩大，常规的垂直应用架构已无法应对需求，分布式服务架构及流动计算架构势在必行。Dubbo官网的背景介绍中，清晰地描绘了这一演变路径。

![](img/954b4faa5c63fa3532268eaee3b958d9_4.png)

## 单一应用架构 (All in One)

在网站流量非常小的时候，只需一个应用，将所有功能都部署在一起，以减少部署节点和成本。此时，用于简化增删改查工作量的数据访问框架（ORM）是关键。

这好比初学者在接触Java Web开发时，将Servlet、JSP和业务逻辑全部打包在一个WAR包中，部署到一个Tomcat容器中运行。

![](img/954b4faa5c63fa3532268eaee3b958d9_6.png)

## 垂直应用架构 (Vertical Application Architecture)

当访问量逐渐增大，单一应用通过增加机器带来的性能提升越来越小。因为任何硬件都有性能上限。于是，将单一应用拆分成多个互不相干的应用，以提升效率。

在垂直应用架构中，用于加速前端页面开发的Web框架（MVC）成为关键。**MVC** 即 Model-View-Controller 模式。

## 分布式服务架构 (Distributed Service Architecture)

当垂直应用越来越多，应用之间的交互不可避免。此时，将核心业务抽离出来，作为独立的服务，逐渐形成稳定的服务中心。

服务之间需要通过 **RPC（Remote Procedure Call）** 进行远程调用和数据交互。

## 流动计算架构 (Elastic Computing Architecture)

当服务数量激增，会出现容量评估、小服务资源浪费等问题。此时需要增加一个调度中心，基于访问压力实时管理集群容量，提高集群利用率。

用于提高集群利用率的资源调度和治理中心（**SOA**， Service-Oriented Architecture）成为关键。

![](img/954b4faa5c63fa3532268eaee3b958d9_8.png)

![](img/954b4faa5c63fa3532268eaee3b958d9_10.png)

## Spring的定位

Spring致力于提供一套完整的解决方案。其官网展示了三个核心方向：
*   **Spring Boot**: Build anything - 构建一切
*   **Spring Cloud**: Coordinate anything - 协调一切
*   **Spring Cloud Data Flow**: Connect anything - 连接一切

![](img/954b4faa5c63fa3532268eaee3b958d9_12.png)

Spring框架本身及其庞大的生态组件，正是为了应对和简化上述复杂架构下的开发工作而不断演进的。

![](img/954b4faa5c63fa3532268eaee3b958d9_14.png)

![](img/954b4faa5c63fa3532268eaee3b958d9_16.png)

---

![](img/954b4faa5c63fa3532268eaee3b958d9_18.png)

本节课中我们一起学习了从单一架构到流动计算架构的互联网架构演变之路。理解这个背景，能让我们明白Spring Boot等现代框架的设计初衷——**简化配置、快速构建、易于部署**，从而更高效地开发适应现代分布式环境的应用程序。下一节，我们将正式开始Spring Boot的学习。