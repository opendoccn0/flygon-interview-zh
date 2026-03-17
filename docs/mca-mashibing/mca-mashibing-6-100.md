# 100：基于ZooKeeper的分布式锁实现原理 🧩

![](img/1c45ddce69762a7be3b3ba16b9e74b8c_0.png)

![](img/1c45ddce69762a7be3b3ba16b9e74b8c_2.png)

![](img/1c45ddce69762a7be3b3ba16b9e74b8c_4.png)

![](img/1c45ddce69762a7be3b3ba16b9e74b8c_6.png)

在本节课中，我们将学习如何利用ZooKeeper的特性来实现一个健壮的分布式锁，并理解它如何解决缓存击穿问题。我们将从ZooKeeper的核心机制“事件回调”讲起，并通过一个生动的银行排队例子，逐步剖析分布式锁的工作流程。

![](img/1c45ddce69762a7be3b3ba16b9e74b8c_8.png)

![](img/1c45ddce69762a7be3b3ba16b9e74b8c_10.png)

![](img/1c45ddce69762a7be3b3ba16b9e74b8c_12.png)

## 事件回调机制

![](img/1c45ddce69762a7be3b3ba16b9e74b8c_14.png)

![](img/1c45ddce69762a7be3b3ba16b9e74b8c_16.png)

上一节我们介绍了ZooKeeper的数据存储和节点类型。本节中，我们来看看ZooKeeper另一个关键特性：**事件回调机制**。这是实现分布式锁必不可少的功能。

![](img/1c45ddce69762a7be3b3ba16b9e74b8c_18.png)

![](img/1c45ddce69762a7be3b3ba16b9e74b8c_20.png)

![](img/1c45ddce69762a7be3b3ba16b9e74b8c_22.png)

事件回调机制的工作方式如下：
1.  客户端可以连接到ZooKeeper集群中的任意节点。
2.  客户端可以在某个ZooKeeper节点（或目录）上**注册一个监听事件**。
3.  可以设置事件的触发条件，例如：该节点的数据发生变化，或其子节点被删除。
4.  一旦满足触发条件，ZooKeeper服务器就会**回调客户端预先设置的回调函数**，执行其中定义的业务逻辑。

![](img/1c45ddce69762a7be3b3ba16b9e74b8c_24.png)

![](img/1c45ddce69762a7be3b3ba16b9e74b8c_26.png)

![](img/1c45ddce69762a7be3b3ba16b9e74b8c_28.png)

![](img/1c45ddce69762a7be3b3ba16b9e74b8c_30.png)

简单来说，这就像一个订阅-通知模型。客户端订阅了某个节点的变化，当变化发生时，ZooKeeper会主动通知客户端。

![](img/1c45ddce69762a7be3b3ba16b9e74b8c_32.png)

![](img/1c45ddce69762a7be3b3ba16b9e74b8c_34.png)

![](img/1c45ddce69762a7be3b3ba16b9e74b8c_36.png)

## 从银行排队理解分布式锁

![](img/1c45ddce69762a7be3b3ba16b9e74b8c_38.png)

![](img/1c45ddce69762a7be3b3ba16b9e74b8c_40.png)

![](img/1c45ddce69762a7be3b3ba16b9e74b8c_42.png)

掌握了ZooKeeper的基本特点后，再来理解其分布式锁原理就轻松很多了。在深入原理之前，我们先通过一个生活中的例子来建立直观感受。

![](img/1c45ddce69762a7be3b3ba16b9e74b8c_44.png)

![](img/1c45ddce69762a7be3b3ba16b9e74b8c_46.png)

想象一下去银行办理业务的场景：
*   **资源（锁）**：只有一个业务办理窗口。
*   **并发请求**：多位客户同时到达银行。
*   **解决方案**：银行设置了一个叫号机。

![](img/1c45ddce69762a7be3b3ba16b9e74b8c_48.png)

![](img/1c45ddce69762a7be3b3ba16b9e74b8c_50.png)

![](img/1c45ddce69762a7be3b3ba16b9e74b8c_52.png)

以下是银行处理并发的步骤：
1.  所有客户先在叫号机上取一个**有序的号牌**（例如：1, 2, 3...）。
2.  窗口按**号牌顺序**依次叫号（1号先办理）。
3.  银行通过**广播（小喇叭）** 通知下一个号牌持有者前来办理。
4.  1号客户办完业务后离开，广播通知2号客户，以此类推。

![](img/1c45ddce69762a7be3b3ba16b9e74b8c_54.png)

![](img/1c45ddce69762a7be3b3ba16b9e74b8c_56.png)

![](img/1c45ddce69762a7be3b3ba16b9e74b8c_58.png)

这个模型完美地将并发请求转化为有序队列。其中，**号牌**对应ZooKeeper的**有序临时节点**，**广播通知**对应ZooKeeper的**事件回调**。

![](img/1c45ddce69762a7be3b3ba16b9e74b8c_60.png)

![](img/1c45ddce69762a7be3b3ba16b9e74b8c_62.png)

![](img/1c45ddce69762a7be3b3ba16b9e74b8c_64.png)

## ZooKeeper分布式锁的实现原理

![](img/1c45ddce69762a7be3b3ba16b9e74b8c_66.png)

![](img/1c45ddce69762a7be3b3ba16b9e74b8c_68.png)

![](img/1c45ddce69762a7be3b3ba16b9e74b8c_70.png)

![](img/1c45ddce69762a7be3b3ba16b9e74b8c_72.png)

现在，我们将银行排队的思路映射到ZooKeeper上，来看分布式锁的具体实现。假设有三个客户端（Client 1, 2, 3）需要竞争一把锁去访问共享资源（如查询数据库）。

![](img/1c45ddce69762a7be3b3ba16b9e74b8c_74.png)

![](img/1c45ddce69762a7be3b3ba16b9e74b8c_76.png)

![](img/1c45ddce69762a7be3b3ba16b9e74b8c_78.png)

![](img/1c45ddce69762a7be3b3ba16b9e74b8c_80.png)

以下是实现分布式锁的核心步骤：

![](img/1c45ddce69762a7be3b3ba16b9e74b8c_82.png)

![](img/1c45ddce69762a7be3b3ba16b9e74b8c_84.png)

![](img/1c45ddce69762a7be3b3ba16b9e74b8c_86.png)

1.  **创建锁节点**：所有客户端在ZooKeeper的同一个父节点（例如 `/lock`）下，创建**临时有序子节点**。
    *   Client 1 创建了 `/lock/lock-00001`
    *   Client 2 创建了 `/lock/lock-00002`
    *   Client 3 创建了 `/lock/lock-00003`
    *   **代码示例**：`create -e -s /lock/lock-`

![](img/1c45ddce69762a7be3b3ba16b9e74b8c_88.png)

![](img/1c45ddce69762a7be3b3ba16b9e74b8c_90.png)

![](img/1c45ddce69762a7be3b3ba16b9e74b8c_92.png)

2.  **判断锁获取**：每个客户端检查自己创建的子节点序号是否为当前最小的。
    *   Client 1 的序号最小（00001），因此它**成功获取锁**，可以执行业务逻辑。
    *   Client 2 和 Client 3 未获取到锁，进入等待状态。

![](img/1c45ddce69762a7be3b3ba16b9e74b8c_94.png)

![](img/1c45ddce69762a7be3b3ba16b9e74b8c_96.png)

3.  **注册监听事件**：未获取锁的客户端，需要向**序号紧邻自己且比自己小的节点**注册一个“节点删除”的监听事件。
    *   Client 2 监听 `lock-00001` 的删除。
    *   Client 3 监听 `lock-00002` 的删除。

![](img/1c45ddce69762a7be3b3ba16b9e74b8c_98.png)

![](img/1c45ddce69762a7be3b3ba16b9e74b8c_100.png)

![](img/1c45ddce69762a7be3b3ba16b9e74b8c_102.png)

4.  **锁的释放与传递**：
    *   Client 1 业务执行完毕后，**主动删除**自己创建的节点 `lock-00001`。
    *   `lock-00001` 被删除的事件触发，ZooKeeper 回调通知 Client 2。
    *   Client 2 被唤醒，检查发现自己现在的节点 `lock-00002` 已成为最小序号，于是**成功获取锁**。
    *   Client 2 执行完业务后删除 `lock-00002`，进而通知 Client 3，以此类推。

![](img/1c45ddce69762a7be3b3ba16b9e74b8c_104.png)

![](img/1c45ddce69762a7be3b3ba16b9e74b8c_106.png)

![](img/1c45ddce69762a7be3b3ba16b9e74b8c_108.png)

**核心公式**：**锁的获取 = 判断自己是否是最小序号节点**

![](img/1c45ddce69762a7be3b3ba16b9e74b8c_110.png)

![](img/1c45ddce69762a7be3b3ba16b9e74b8c_112.png)

![](img/1c45ddce69762a7be3b3ba16b9e74b8c_114.png)

## 关键特性与问题解决

![](img/1c45ddce69762a7be3b3ba16b9e74b8c_116.png)

![](img/1c45ddce69762a7be3b3ba16b9e74b8c_118.png)

![](img/1c45ddce69762a7be3b3ba16b9e74b8c_120.png)

![](img/1c45ddce69762a7be3b3ba16b9e74b8c_122.png)

这种实现方式天然解决了传统锁方案中的几个难题：

![](img/1c45ddce69762a7be3b3ba16b9e74b8c_124.png)

![](img/1c45ddce69762a7be3b3ba16b9e74b8c_126.png)

![](img/1c45ddce69762a7be3b3ba16b9e74b8c_128.png)

![](img/1c45ddce69762a7be3b3ba16b9e74b8c_130.png)

*   **解决死锁**：客户端创建的节点是**临时节点**。如果客户端宕机，它与ZooKeeper的会话结束，该临时节点会被**自动删除**，从而自动释放锁，不会造成死锁。
*   **解决惊群效应**：每个客户端只监听前一个节点，锁释放时只会精确通知下一个客户端，避免了所有等待客户端被同时唤醒的“惊群”问题。
*   **保证顺序性**：利用ZooKeeper的全局有序特性，确保了请求的绝对公平性（先来后到）。

![](img/1c45ddce69762a7be3b3ba16b9e74b8c_132.png)

![](img/1c45ddce69762a7be3b3ba16b9e74b8c_134.png)

## 总结

![](img/1c45ddce69762a7be3b3ba16b9e74b8c_136.png)

![](img/1c45ddce69762a7be3b3ba16b9e74b8c_138.png)

![](img/1c45ddce69762a7be3b3ba16b9e74b8c_140.png)

本节课中我们一起学习了基于ZooKeeper实现分布式锁的完整原理。我们首先认识了**事件回调机制**这一基石，然后通过**银行排队**的类比理解了将并发转为有序的核心思想。最后，我们详细拆解了客户端通过创建**临时有序节点**、**监听前序节点**来实现锁的排队、获取、释放和传递的全过程。这种方案优雅地解决了死锁、惊群效应等问题，是实践中非常可靠的分布式锁实现方式。