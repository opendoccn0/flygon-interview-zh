# 123：RocketMQ源码之GC优化 🚀

在本节课中，我们将学习如何搭建RocketMQ源码环境，并分析其核心启动流程。我们将重点关注NameServer的启动过程，并从中挖掘出源码中值得学习的亮点，例如内存优化技巧。

## 启动RocketMQ服务

上一节我们介绍了学习源码的重要性，本节中我们来看看如何将RocketMQ源码运行起来。

首先，需要启动NameServer注册中心。在RocketMQ源码中，找到NameServer的启动类 `NameServerStartup`。

```java
// 示例：NameServer启动入口
public static void main(String[] args) {
    main0(args);
}
```

启动NameServer后，控制台会打印 `The Name Server boot success`，表示启动成功。NameServer默认使用9876端口，且该端口在源码中是固定的。

接着，启动Broker服务。找到Broker的启动类 `BrokerStartup` 并运行。Broker启动时，除了占用自身服务端口，还会向已启动的NameServer发起注册。

当Broker打印出NameServer的地址信息时，表明注册成功。此时，生产者就可以向指定的Topic发送消息了。

以下是消息发送的示例代码片段：

```java
// 向主题 “TopicA” 发送10条消息
for (int i = 0; i < 10; i++) {
    SendResult sendResult = producer.send(msg);
    // 打印发送结果，包含状态、消息ID、队列偏移量等信息
    System.out.println(sendResult);
}
```

发送成功后，`SendResult` 对象会返回 `SEND_OK` 状态、全局唯一的 `msgId`、消息在队列中的 `offset` 以及消息分布到的具体队列ID（如 `queueId=0`）。

## 源码阅读的三个核心方向

读RocketMQ源码，主要围绕以下三个核心流程展开：
1.  **启动流程**：了解NameServer和Broker是如何初始化和启动的。
2.  **消息生产过程**：了解一条消息从生产者发出到存入Broker的完整路径。
3.  **消息消费过程**：了解消费者如何从Broker拉取并处理消息。

## 深入NameServer启动流程

上一节我们介绍了源码的核心阅读方向，本节中我们深入看看NameServer的启动细节。

`NameServerStartup.main()` 方法是入口，它内部创建了一个 `NamesrvController` 实例。这个控制器类类似于Spring Boot中的启动类，负责协调所有组件。

启动的关键步骤如下：
1.  解析命令行参数和配置文件。
2.  创建并初始化 `NamesrvController` 实例。
3.  注册JVM关闭钩子，确保优雅停机。
4.  调用 `controller.start()` 方法启动服务。

最核心的初始化工作在 `NamesrvController.initialize()` 方法中完成，主要包括：
*   创建并配置网络服务（`NettyRemotingServer`），用于监听9876端口。
*   启动多个定时任务，例如定期扫描不活跃的Broker并将其从路由信息中剔除，实现故障转移。

最终，在 `controller.start()` 中启动Netty服务。其底层使用了Netty的 `ServerBootstrap`，并设置了业务处理器 `ServerHandler`，所有网络请求都将交由它处理。

## 源码阅读的亮点挖掘

读源码的关键不在于机械地跟踪每一步执行，而在于发现其中的设计亮点和优化技巧，这些才是面试或实践中真正有价值的部分。

![](img/c2ae5bf5ccc35d397b751b0009271855_1.png)

在NameServer的源码包（`namesrv`）中，类数量很少，核心业务逻辑集中在 `RouteInfoManager` 这个类中。它管理着所有的路由元数据。

![](img/c2ae5bf5ccc35d397b751b0009271855_3.png)

`RouteInfoManager` 内部使用了多个 `HashMap` 来存储数据，例如：
*   `topicQueueTable`: 主题与队列的映射关系。
*   `brokerAddrTable`: Broker地址信息。
*   `clusterAddrTable`: 集群信息。
*   `brokerLiveTable`: Broker心跳信息。

一个重要的亮点是，这些 `HashMap` 在初始化时都**显式指定了初始容量**，而不是使用默认值。

以下是代码示例：

```java
// 在构造函数中初始化HashMap，并指定初始容量
this.topicQueueTable = new HashMap<>(1024);
this.brokerAddrTable = new HashMap<>(128);
this.clusterAddrTable = new HashMap<>(32);
this.brokerLiveTable = new HashMap<>(256);
```

**为什么这是亮点？**
*   **避免不必要的扩容开销**：HashMap默认初始容量为16，当存储元素数量较多（几十上百个）时，会触发多次扩容（rehash），影响性能。
*   **预估容量提升效率**：根据RocketMQ的实际应用场景（Broker数量、Topic数量等）预估一个合理的初始容量，一次性分配足够空间，提升了内存使用效率和程序性能。

`RouteInfoManager` 类主要提供对这些映射表的增删改查（CRUD）方法，如 `registerBroker`, `getTopicRouteInfo`, `deleteBroker` 等。它是一个纯内存的操作类，所有路由数据都存储在JVM堆中。

## 总结

![](img/c2ae5bf5ccc35d397b751b0009271855_5.png)

本节课中我们一起学习了RocketMQ源码的入门方法。我们首先搭建了源码运行环境，启动了NameServer和Broker。然后，我们明确了阅读源码应聚焦于**启动流程**、**消息生产**和**消息消费**三大核心。通过深入分析NameServer的启动过程，我们特别挖掘了 `RouteInfoManager` 中通过**合理初始化HashMap容量来优化性能**的编码亮点。这种结合实际场景进行容量预判的思路，是高质量代码的体现，非常值得我们在日常开发中学习借鉴。