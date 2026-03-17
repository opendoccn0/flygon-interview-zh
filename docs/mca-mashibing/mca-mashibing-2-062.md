# 062：0.7 Netty如何解决粘包拆包 🧩

## 概述
在本节课中，我们将学习Netty框架的核心模型——Reactor模型，并理解它是如何基于Java NIO的多路复用器（Selector）构建的。我们将从单线程模型开始，逐步过渡到多线程模型，最终理解Netty中`EventLoopGroup`和`Boss`/`Worker`线程组的设计原理。通过对比原生Java NIO代码和Netty API，你将清晰地看到Netty是如何优雅地处理高并发连接的。

![](img/fa64608c2ca85fce84aac70a723a2570_1.png)

---

![](img/fa64608c2ca85fce84aac70a723a2570_3.png)

![](img/fa64608c2ca85fce84aac70a723a2570_5.png)

## 从单线程模型到性能瓶颈

![](img/fa64608c2ca85fce84aac70a723a2570_7.png)

上一节我们介绍了Java NIO中`Selector`的基本工作原理。在单线程模型中，一个`Selector`需要同时处理新连接的建立（`accept`）和已有连接的读写（`read`/`write`）事件。

如果程序在读取到数据后，还需要进行复杂的业务计算处理，那么它就会长时间阻塞在事件处理环节。这会导致`Selector`无法及时进行下一次轮询（`select`），新的事件（如新的连接请求）就无法被及时处理。

**核心问题**：一个线程既负责I/O事件监听，又负责耗时的业务处理，会造成事件响应的延迟。

---

![](img/fa64608c2ca85fce84aac70a723a2570_9.png)

## Reactor模型：分工与协作

为了解决上述问题，Reactor模型被提出。其核心思想是**将事件监听与事件处理分离**。

![](img/fa64608c2ca85fce84aac70a723a2570_11.png)

![](img/fa64608c2ca85fce84aac70a723a2570_13.png)

以下是Reactor模型常见的两种模式示意图：

1.  **单Reactor单线程**：所有工作（连接建立、数据读写、业务处理）都在一个线程内完成。
    ![](img/fa64608c2ca85fce84aac70a723a2570_1.png)

2.  **单Reactor多线程**：一个线程专门负责监听和分发事件（如连接建立），而将耗时的I/O读写和业务处理交给其他线程池。
    ![](img/fa64608c2ca85fce84aac70a723a2570_3.png)

Tomcat等服务器也采用了类似的思想。Netty的底层正是基于这种Reactor模型进行构建的。

---

## 用Java NIO实现多Reactor模型

理解了模型，我们来看看如何用原生Java NIO API实现一个多`Selector`（即多Reactor）的版本。这能帮助我们理解Netty的底层逻辑。

**核心思路**：使用多个`Selector`，并将它们运行在不同的线程中，实现职责分工。

以下是关键代码逻辑的解析：

1.  **创建多个Selector**：我们创建三个`Selector`对象。
    ```java
    Selector selector1 = Selector.open();
    Selector selector2 = Selector.open();
    Selector selector3 = Selector.open();
    ```

2.  **分工设计**：
    *   `selector1` 专门用于监听服务器端口，处理`ACCEPT`事件。
    *   `selector2` 和 `selector3` 作为工作`Selector`，专门处理建立好的连接的`READ`/`WRITE`事件。

3.  **线程与队列通信**：
    *   主线程（运行`selector1`）在接收到新连接（`SocketChannel`）后，不会自己处理，而是通过一个**阻塞队列**，将这个新连接分发给`selector2`或`selector3`。
    *   工作线程（运行`selector2`和`selector3`）会不断地从属于自己的队列中取出新连接，并将其注册到自己的`Selector`上，开始监听其读写事件。
    ![](img/fa64608c2ca85fce84aac70a723a2570_7.png)

4.  **代码要点**：
    *   主线程`selector1`的循环中，只处理`ACCEPT`事件和分发任务。
    *   工作线程`selector2`/`selector3`的循环主要做两件事：
        *   处理自己`Selector`上已就绪的读写事件。
        *   从队列中获取新的连接并注册。
    ![](img/fa64608c2ca85fce84aac70a723a2570_9.png)

这个简陋的实现清晰地展示了“接收线程”与“处理线程”分离的多Reactor模式。数据通过队列在线程间传递。
![](img/fa64608c2ca85fce84aac70a723a2570_11.png)

---

## Netty中的Reactor模型实现

有了上面的基础，我们再来看Netty的API，就会豁然开朗。Netty通过`EventLoopGroup`和`EventLoop`优雅地封装了Reactor模型。

![](img/fa64608c2ca85fce84aac70a723a2570_15.png)

![](img/fa64608c2ca85fce84aac70a723a2570_17.png)

### 关键API：EventLoopGroup

以下是Netty服务器端的典型启动代码：
```java
// 创建两个EventLoopGroup
EventLoopGroup bossGroup = new NioEventLoopGroup(1); // 用来接收连接
EventLoopGroup workerGroup = new NioEventLoopGroup(4); // 用来处理连接的业务

ServerBootstrap b = new ServerBootstrap();
b.group(bossGroup, workerGroup) // 设置两个Group
 .channel(NioServerSocketChannel.class)
 .childHandler(new YourChannelInitializer());

// 绑定端口
ChannelFuture f = b.bind(8888).sync();
```

### 参数配置与模型对应

![](img/fa64608c2ca85fce84aac70a723a2570_19.png)

Netty的模型灵活性体现在`EventLoopGroup`的构造参数和组合方式上：

![](img/fa64608c2ca85fce84aac70a723a2570_21.png)

![](img/fa64608c2ca85fce84aac70a723a2570_23.png)

1.  **单线程模型**：
    *   只使用一个`EventLoopGroup`，并且线程数设置为1。
    *   这个唯一的线程既负责接收连接，也负责处理所有连接的读写。
    *   **代码示例**：`b.group(new NioEventLoopGroup(1))`。
    ![](img/fa64608c2ca85fce84aac70a723a2570_15.png)

![](img/fa64608c2ca85fce84aac70a723a2570_25.png)

![](img/fa64608c2ca85fce84aac70a723a2570_27.png)

2.  **多线程模型（非对称分工）**：
    *   使用两个`EventLoopGroup`：`bossGroup`和`workerGroup`。
    *   `bossGroup`：通常只设置**1个**线程。因为它只监听一个服务器端口，一个线程足矣。设置大于1的数字对于监听单个端口没有意义。
    *   `workerGroup`：设置**N个**线程（如CPU核心数）。负责处理所有被接收的连接的读写业务。
    *   **这就是Netty最常用的主从Reactor多线程模型**。
    ![](img/fa64608c2ca85fce84aac70a723a2570_17.png)

![](img/fa64608c2ca85fce84aac70a723a2570_29.png)

### 实验验证

![](img/fa64608c2ca85fce84aac70a723a2570_31.png)

![](img/fa64608c2ca85fce84aac70a723a2570_33.png)

我们可以通过JDK自带的`jconsole`或`jvisualvm`工具来观察线程情况，验证上述理论。

![](img/fa64608c2ca85fce84aac70a723a2570_35.png)

![](img/fa64608c2ca85fce84aac70a723a2570_37.png)

1.  启动一个`bossGroup(1), workerGroup(2)`的Netty服务器。
2.  使用`nc`（Netcat）命令创建多个客户端连接到服务器。
3.  在可视化工具中观察，会发现：
    *   始终只有一个`boss`线程（名称类似`nioEventLoopGroup-2-1`）。
    *   每接入一个新连接，`worker`线程池（本例中大小为2）会分配一个线程来处理。当连接数超过2个时，这些连接会复用这两个`worker`线程。
    ![](img/fa64608c2ca85fce84aac70a723a2570_19.png)
    ![](img/fa64608c2ca85fce84aac70a723a2570_21.png)

![](img/fa64608c2ca85fce84aac70a723a2570_39.png)

![](img/fa64608c2ca85fce84aac70a723a2570_41.png)

这个过程完美体现了“接收者”与“工作者”分工协作的Reactor模式。

![](img/fa64608c2ca85fce84aac70a723a2570_43.png)

---

## 扩展知识：其他框架的I/O模型

Reactor模型和I/O多路复用技术是高性能网络服务器的基石。不止是Netty，许多知名软件都采用了类似技术。

我们可以使用Linux的`strace`命令来追踪系统调用，验证这一点：

![](img/fa64608c2ca85fce84aac70a723a2570_45.png)

*   **Nginx**：其`worker`进程使用了`epoll`（Linux下的I/O多路复用实现）来管理连接。
    ![](img/fa64608c2ca85fce84aac70a723a2570_45.png)
    通过`strace`追踪，可以看到`epoll_create`、`epoll_ctl`、`epoll_wait`等系统调用。

*   **Redis**：作为单线程内存数据库，它也使用`epoll`来处理所有客户端连接和请求，实现了极高的并发性能。
    ![](img/fa64608c2ca85fce84aac70a723a2570_47.png)
    同时，Redis通过设置`epoll_wait`的超时时间，在等待I/O事件的间隙，穿插执行键过期淘汰、持久化等后台任务。
    ![](img/fa64608c2ca85fce84aac70a723a2570_49.png)

---

## 总结

本节课我们一起深入学习了Netty解决高并发问题的核心架构。

![](img/fa64608c2ca85fce84aac70a723a2570_47.png)

1.  **从问题出发**：我们首先分析了单线程NIO处理耗时业务时存在的性能瓶颈。
2.  **理解模型**：引入了Reactor模型，其核心是**事件分发与处理职责分离**。
3.  **动手实现**：通过原生Java NIO代码模拟了多`Selector`分工协作的多Reactor模型，理解了线程间通过队列通信的机制。
4.  **学习Netty**：将上述原理对应到Netty的`EventLoopGroup` API上。明白了`bossGroup`与`workerGroup`的角色分工，以及参数配置背后的含义。
5.  **开阔视野**：了解到Nginx、Redis等软件同样基于I/O多路复用和Reactor模式构建，并通过系统调用追踪进行了验证。

![](img/fa64608c2ca85fce84aac70a723a2570_49.png)

掌握这种**从底层原理到上层框架**的学习方法，你就能真正理解Netty的设计精髓，而不仅仅是死记硬背API。这对于学习任何复杂技术都是至关重要的。