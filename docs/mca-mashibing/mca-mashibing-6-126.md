# 126：Netty的运用 🚀

在本节课中，我们将深入分析RocketMQ源码中Netty的应用，特别是消息写入磁盘的核心流程。我们将重点关注零拷贝技术的运用、异步处理机制以及高性能锁的设计，理解RocketMQ如何通过这些技术实现高吞吐量。

## 零拷贝技术的效率提升 📈

上一节我们介绍了Netty的基础运用，本节中我们来看看RocketMQ如何利用零拷贝技术优化性能。

通过之前的性能测试推算，可以对比两种方式的耗时：
*   **传统方式（无零拷贝）**：一次DMA（2毫秒） + CPU拷贝（200毫秒） + 另一次DMA（2毫秒） = **404毫秒**。
*   **使用零拷贝技术后**：一次DMA（2毫秒） + 另一次DMA（2毫秒） = **204毫秒**。

从404毫秒优化到204毫秒，零拷贝技术能极大提高IO效率。在RocketMQ源码的 `MappedFile` 初始化方法 `init` 中，就明确使用了零拷贝技术。该方法会将物理文件与一个 `MappedByteBuffer` 进行内存映射。

![](img/3cf47abea9a6d3ac68cac5874e710ba5_1.png)

![](img/3cf47abea9a6d3ac68cac5874e710ba5_2.png)

## 消息生产与存储的核心流程 🔄

理解了零拷贝的优势后，我们接着追踪一条消息从生产到存储的完整路径。

当生产者发送消息时，会通过RocketMQ自定义的协议，经由Netty网络通信，将消息发送到Broker。Broker接收到消息后，需要将其写入磁盘。我们的分析重点在于Broker如何处理这个写入请求。

以下是处理消息写入的两个核心入口类：
*   **`SendMessageProcessor`**：生产者发送消息时的处理入口。
*   **`QueryMessageProcessor`**：消费者查询消息时的处理入口。

这两个类位于 `rocketmq-broker` 模块下的 `processor` 包中。`SendMessageProcessor` 是生产者消息的入口点。

## 异步处理与高性能写入 🔄

找到入口后，我们来看Broker如何处理具体的写入请求。

当消息到达Broker，首先会调用 `SendMessageProcessor` 的 `processRequest` 方法。为了提高性能，RocketMQ在这里采用了**异步调用**的方式。

你会看到类似 `xxxFuture.get()` 的代码模式，这是典型的异步调用。方法内部返回的是 `CompletableFuture` 包装的类型，实际处理交由子线程执行，主线程通过 `get()` 方法等待结果。这种设计避免了主线程阻塞，提升了并发处理能力。

从RocketMQ 4.7版本开始，核心流程普遍采用了 `CompletableFuture` 进行异步化改造，这是性能优化的重要一环。

异步处理流程会经过一系列步骤：检查权限、自动创建Topic、包装消息对象、设置消息头（如诞生时间、存储Host、重试时间等）。对于普通消息，最终会交给存储模块处理。

![](img/3cf47abea9a6d3ac68cac5874e710ba5_4.png)

![](img/3cf47abea9a6d3ac68cac5874e710ba5_5.png)

## 存储引擎与文件写入 📂

![](img/3cf47abea9a6d3ac68cac5874e710ba5_7.png)

经过异步调度，消息处理进入存储组件。

存储功能由一个独立的组件 `rocketmq-store` 负责，其核心入口类是 `DefaultMessageStore`。它会调用 `CommitLog` 的 `asyncPutMessage` 方法。

![](img/3cf47abea9a6d3ac68cac5874e710ba5_9.png)

`CommitLog` 是RocketMQ存储消息的核心文件。默认每个文件大小为1GB。当文件写满后，会新建下一个文件继续写入。RocketMQ设计上始终只有一个活跃的 `CommitLog` 文件用于写入，历史文件仅用于查询。

在写入前，需要获取最近的一个 `MappedFile`（即活跃的CommitLog文件的内存映射）。由于写入可能是多线程并发的，此处需要加锁。但RocketMQ并没有使用传统的 `ReentrantLock`。

## 自旋锁与无锁化性能优化 ⚡

在高并发架构中，应尽量避免在方法层面加锁。RocketMQ在关键的文件写入操作 `appendMessage` 前才进行加锁。

值得注意的是，这里使用的锁是可配置的，通过配置项 `useReentrantLockWhenPutMessage` 决定。**默认值为 `false`**，这意味着默认不使用可重入锁，而是使用 `PutMessageSpinLock`，即**自旋锁**。

自旋锁的实现基于 `AtomicBoolean` 和 **CAS（Compare And Swap）** 机制：
```java
// 简化的自旋锁逻辑
while (!flag.compareAndSet(true, false)) {
    // 自旋等待
}
```
当线程尝试加锁时，会通过CAS操作尝试将原子变量的值从 `true` 改为 `false`。成功则获得锁；失败则循环（自旋）重试，直到成功为止。

为什么采用自旋锁而非 `ReentrantLock`？因为写入锁的竞争非常激烈。使用 `ReentrantLock` 在竞争失败时会发生线程挂起和上下文切换，开销较大。而**自旋锁通过忙等待避免了上下文切换**，在锁持有时间极短的场景下（如内存映射文件的写入），能获得更好的性能。

![](img/3cf47abea9a6d3ac68cac5874e710ba5_11.png)

## 总结 📝

![](img/3cf47abea9a6d3ac68cac5874e710ba5_13.png)

本节课中我们一起学习了RocketMQ源码中Netty运用的几个高性能设计要点：
1.  **零拷贝技术**：通过内存映射文件（MappedByteBuffer）减少CPU拷贝次数，显著提升IO效率。
2.  **异步处理链**：从Broker接收到消息开始，利用 `CompletableFuture` 构建全异步处理流程，提高系统吞吐量。
3.  **存储文件设计**：`CommitLog` 顺序写入，单个文件1GB，写满新建，始终保持一个活跃写入文件。
4.  **高性能锁设计**：在写入文件的关键路径上，默认采用基于CAS的自旋锁，避免了线程上下文切换，适应高并发写入场景。

![](img/3cf47abea9a6d3ac68cac5874e710ba5_15.png)

阅读RocketMQ源码时，结合多线程并发、锁优化和Java NIO等知识，能帮助我们更深刻地理解其高性能架构的设计思想。