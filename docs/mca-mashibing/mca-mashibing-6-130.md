# 130：并发消费流程 🚀

在本节课中，我们将深入分析RocketMQ并发消费的核心流程。我们将从消费者启动开始，逐步追踪其如何获取路由信息、分配队列、拉取消息以及更新消费进度，最终理解整个并发消费的数据流转与实现原理。

## 概述

并发消费是RocketMQ中一种高效的消息处理模式。本节我们将剖析其源码实现，重点关注消费者、NameServer和Broker三者之间的交互，以及消费者内部如何管理队列分配和消息拉取。

---

## 1. 获取主题路由信息 🗺️

上一节我们介绍了RocketMQ的基本架构。本节中我们来看看消费者启动后的第一步：获取主题路由信息。

消费者启动后，首先需要知道消息存储在哪些Broker上。由于Broker可能是单机或集群，消费者通过配置的NameServer地址来获取这些路由信息。

在 `MQClientInstance` 的启动方法中，会启动一个定时任务。这个定时任务负责从NameServer获取路由地址和路由信息。

以下是获取路由信息的核心代码调用链：

```java
// 定时任务更新路由信息
this.scheduledExecutorService.scheduleAtFixedRate(new Runnable() {
    @Override
    public void run() {
        try {
            // 1. 更新NameServer地址列表
            MQClientInstance.this.updateTopicRouteInfoFromNameServer();
        } catch (Exception e) {
            log.error("ScheduledTask updateTopicRouteInfoFromNameServer exception", e);
        }
    }
}, 10, 30 * 1000, TimeUnit.MILLISECONDS);
```

![](img/c7327daf34c374897ae56b52bc952240_1.png)

深入 `updateTopicRouteInfoFromNameServer` 方法，最终会调用一个远程请求，其功能号（Request Code）为 **`GET_ROUTEINFO_BY_TOPIC`**（值为105）。这个请求会根据指定的主题（Topic）从NameServer获取完整的路由表，其中包含了Broker地址、队列数量等关键信息。

![](img/c7327daf34c374897ae56b52bc952240_3.png)

**核心概念**：消费者通过定时任务（默认30秒一次）调用NameServer的 `GET_ROUTEINFO_BY_TOPIC` 接口，获取主题的路由表。

![](img/c7327daf34c374897ae56b52bc952240_5.png)

---

![](img/c7327daf34c374897ae56b52bc952240_7.png)

## 2. 获取消费者列表 👥

![](img/c7327daf34c374897ae56b52bc952240_8.png)

获取到主题路由信息后，消费者需要知道当前消费组内有哪些活跃的消费者，这对于后续的队列负载均衡至关重要。这一步主要针对集群消费模式。

消费者会通过远程调用（RPC）询问Broker，获取指定消费组（Consumer Group）下的消费者ID列表。其功能号为 **`GET_CONSUMER_LIST_BY_GROUP`**。

![](img/c7327daf34c374897ae56b52bc952240_10.png)

![](img/c7327daf34c374897ae56b52bc952240_12.png)

源码中，这个调用发生在负载均衡服务启动时。在 `RebalanceService` 的 `run` 方法中，会触发 `doRebalance`。对于默认的 `DefaultMQPushConsumerImpl`，最终会调用 `MQClientAPIImpl.getConsumerIdListByGroup` 方法。

```java
// 通过RPC从Broker获取消费者列表
public ConsumerGroupInfo getConsumerIdListByGroup(String group) throws RemotingException, ... {
    // 构建请求命令，功能号为 GET_CONSUMER_LIST_BY_GROUP
    RemotingCommand request = RemotingCommand.createRequestCommand(RequestCode.GET_CONSUMER_LIST_BY_GROUP, requestHeader);
    // 执行同步调用
    RemotingCommand response = this.remotingClient.invokeSync(addr, request, timeoutMillis);
    // 解析响应，得到消费者ID列表
    GetConsumerListByGroupResponseBody body = ...;
    return body.getConsumerIdList();
}
```

这个列表信息类似于RocketMQ控制台中看到的“消费者详情”，它帮助消费者了解消费组的整体状态。

**核心概念**：消费者通过调用Broker的 `GET_CONSUMER_LIST_BY_GROUP` 接口，获取同组内所有消费者的列表，为负载均衡做准备。

---

## 3. 队列分配（负载均衡）⚖️

![](img/c7327daf34c374897ae56b52bc952240_14.png)

在知晓了主题队列信息和消费者列表后，接下来就需要将队列合理地分配给各个消费者，这个过程称为负载均衡。

![](img/c7327daf34c374897ae56b52bc952240_16.png)

RocketMQ提供了几种负载均衡策略，最常用的是 **`AllocateMessageQueueAveragely`**（平均分配）和 **`AllocateMessageQueueByCircle`**（轮询分配）。

-   **平均分配**：将队列列表排序后，尽可能均匀地分给所有消费者。例如，6个队列，3个消费者，则每人分得2个队列。
-   **轮询分配**：按顺序依次给每个消费者分配一个队列，循环进行，直到分完为止。

分配逻辑在 `RebalanceImpl` 类的 `rebalanceByTopic` 方法中实现。它会根据订阅模式和负载均衡策略，计算出当前消费者应该负责哪些消息队列（MessageQueue）。

```java
// 根据策略分配队列
Set<MessageQueue> allocatedResult = strategy.allocate(
    this.consumerGroup,
    this.mQClientFactory.getClientId(),
    mqAll,
    cidAll
);
```

![](img/c7327daf34c374897ae56b52bc952240_18.png)

![](img/c7327daf34c374897ae56b52bc952240_20.png)

**核心概念**：负载均衡组件根据策略（如平均分配）为当前消费者计算并分配它应该消费的消息队列集合。

---

## 4. 获取队列消费偏移量 📍

分配好队列后，消费者需要知道每个队列应该从什么位置开始消费。消费进度（Offset）对于集群消费模式是持久化在Broker上的。

因此，消费者需要为分配到的每一个队列，向Broker查询其当前的消费偏移量。对应的功能号是 **`QUERY_CONSUMER_OFFSET`**。

在 `RebalancePushImpl` 的 `updateProcessQueueTable` 方法中，会遍历分配到的队列，并为每个队列计算起始消费点（`computePullFromWhere`）。对于集群消费，会调用 `remoteBrokerOffsetStore.readOffset` 方法，该方法内部会发起 `QUERY_CONSUMER_OFFSET` 请求到Broker。

![](img/c7327daf34c374897ae56b52bc952240_22.png)

```java
// 从Broker读取指定队列的消费偏移量
public long readOffset(final MessageQueue mq, final ReadOffsetType type) {
    // 构建请求头，包含消费组、主题、队列ID等信息
    QueryConsumerOffsetRequestHeader requestHeader = new QueryConsumerOffsetRequestHeader();
    requestHeader.setConsumerGroup(this.groupName);
    requestHeader.setTopic(mq.getTopic());
    requestHeader.setQueueId(mq.getQueueId());
    // 发起RPC调用
    RemotingCommand request = RemotingCommand.createRequestCommand(RequestCode.QUERY_CONSUMER_OFFSET, requestHeader);
    RemotingCommand response = this.remotingClient.invokeSync(...);
    // 解析响应，得到偏移量
    QueryConsumerOffsetResponseHeader responseHeader = ...;
    return responseHeader.getOffset();
}
```

![](img/c7327daf34c374897ae56b52bc952240_24.png)

**核心概念**：消费者为每个分配到的队列，调用Broker的 `QUERY_CONSUMER_OFFSET` 接口，获取该队列上一次的消费进度，从而决定本次拉取的起点。

---

## 5. 拉取消息 🎣

万事俱备，现在可以开始拉取消息了。虽然PushConsumer名为“推”，但其底层是基于“拉”模式实现的。消费者会为每个分配到的队列启动一个独立的拉取任务。

拉取任务的核心类是 `PullMessageService`，它是一个后台线程，不断从拉取请求队列中取出任务并执行。拉取消息的入口方法是 `DefaultMQPushConsumerImpl` 的 `pullMessage`。

最终，拉取请求会被封装，通过 `MQClientAPIImpl` 发起远程调用，其功能号为 **`PULL_MESSAGE`**。

```java
// 发起拉取消息的RPC请求
public PullResult pullMessage(
    final String addr,
    final PullMessageRequestHeader requestHeader,
    final long timeoutMillis,
    final CommunicationMode communicationMode,
    final PullCallback pullCallback) throws RemotingException, ... {
    // 构建请求命令
    RemotingCommand request = RemotingCommand.createRequestCommand(RequestCode.PULL_MESSAGE, requestHeader);
    // 根据通信模式（同步/异步）发起调用
    switch (communicationMode) {
        case ASYNC:
            this.remotingClient.invokeAsync(addr, request, timeoutMillis, pullCallback);
            break;
        case SYNC:
            RemotingCommand response = this.remotingClient.invokeSync(addr, request, timeoutMillis);
            return this.processPullResponse(response);
        // ... 其他模式
    }
}
```

在Broker端，有一个对应的 `PullMessageProcessor` 处理器来处理 `PULL_MESSAGE` 请求。它会根据请求中的主题、队列和偏移量，从存储文件中查询对应的消息并返回。

**核心概念**：消费者为每个队列启动拉取线程，通过调用Broker的 `PULL_MESSAGE` 接口，批量获取消息。底层通信默认使用Netty。

---

## 6. 更新消费偏移量 🔄

由于拉取消息是批量进行的，消费者不会每消费一条消息就立即向Broker提交进度。这样做效率太低。RocketMQ采用定时任务来周期性更新消费偏移量。

在 `MQClientInstance` 启动时，会启动一个定时任务，默认每5秒执行一次，用于持久化消费进度。对于集群消费，它会调用 `RemoteBrokerOffsetStore` 的 `updateConsumeOffsetToBroker` 方法。

该方法会遍历所有消费中的队列，将最新的消费偏移量通过RPC调用上报给Broker，对应的功能号是 **`UPDATE_CONSUMER_OFFSET`**。

```java
// 定时更新消费偏移量到Broker
this.scheduledExecutorService.scheduleAtFixedRate(new Runnable() {
    @Override
    public void run() {
        try {
            // 持久化消费进度
            MQClientInstance.this.persistConsumerOffset();
        } catch (Exception e) {
            log.error("ScheduledTask persistConsumerOffset exception", e);
        }
    }
}, 1000 * 10, 1000 * 5, TimeUnit.MILLISECONDS); // 首次10秒后执行，之后每5秒一次
```

![](img/c7327daf34c374897ae56b52bc952240_26.png)

![](img/c7327daf34c374897ae56b52bc952240_28.png)

**核心概念**：消费者通过一个定时任务（默认5秒一次），调用Broker的 `UPDATE_CONSUMER_OFFSET` 接口，批量更新所有已消费队列的进度。

---

## 7. 消费者注销 🚪

最后，当消费者优雅关闭时，需要向Broker注销自己，以便Broker能及时更新消费者列表，触发其他存活的消费者重新进行负载均衡。对应的功能号是 **`UNREGISTER_CLIENT`**。

在消费者调用 `shutdown` 方法时，会触发相关逻辑，通知Broker此消费者客户端即将下线。

---

## 总结

本节课我们一起学习了RocketMQ并发消费的完整源码流程。我们将其核心步骤梳理如下：

1.  **获取路由**：消费者定时从NameServer获取主题的路由信息（Broker、队列）。
2.  **获取列表**：消费者从Broker获取消费组内所有消费者列表。
3.  **分配队列**：根据负载均衡策略（如平均分配），为当前消费者分配具体的消息队列。
4.  **获取偏移量**：为每个分配到的队列，从Broker查询上一次的消费进度。
5.  **拉取消息**：为每个队列启动拉取任务，从Broker批量获取消息进行消费。
6.  **更新偏移量**：定时将消费进度批量提交回Broker进行持久化。
7.  **注销**：消费者关闭时，通知Broker注销自己。

![](img/c7327daf34c374897ae56b52bc952240_30.png)

整个过程涉及消费者、NameServer、Broker三者之间的多次RPC交互，通过定时任务和事件驱动机制，共同实现了高并发、高可靠的消息消费能力。理解这个流程，对于掌握RocketMQ的核心原理和进行问题排查至关重要。