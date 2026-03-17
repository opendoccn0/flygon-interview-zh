# 051：ReentrantLock源码解析

![](img/43955ff99962d0b7c89b26d02056500d_1.png)

在本节课中，我们将学习如何阅读和分析`ReentrantLock`的源码。我们将重点关注其`lock()`方法的调用链路，理解其内部如何通过AQS（AbstractQueuedSynchronizer）框架实现锁机制。通过绘制调用关系图，我们将清晰地梳理从`ReentrantLock`到其内部同步器`Sync`，再到AQS的整个流程。

![](img/43955ff99962d0b7c89b26d02056500d_3.png)

## 理解源码阅读方法

![](img/43955ff99962d0b7c89b26d02056500d_5.png)

![](img/43955ff99962d0b7c89b26d02056500d_7.png)

上一节我们介绍了阅读源码的重要性，本节中我们来看看具体的方法。阅读源码时，自己动手绘制调用关系图是理解复杂流程的有效手段。

![](img/43955ff99962d0b7c89b26d02056500d_9.png)

以下是绘制调用关系图的建议：
*   可以使用支持UML序列图的插件（如PlantUML）来辅助绘图。
*   即使不熟悉UML，只要能清晰地画出类与方法之间的调用关系即可。
*   绘图有助于理清逻辑，随着阅读深入，理解会越来越顺畅。

![](img/43955ff99962d0b7c89b26d02056500d_11.png)

## ReentrantLock.lock() 调用链分析

现在，我们开始分析`ReentrantLock`的`lock()`方法。当我们调用`lock.lock()`时，实际发生了一系列的方法调用。

![](img/43955ff99962d0b7c89b26d02056500d_13.png)

![](img/43955ff99962d0b7c89b26d02056500d_15.png)

**`ReentrantLock.lock()` -> `sync.acquire(1)`**

![](img/43955ff99962d0b7c89b26d02056500d_17.png)

首先，`ReentrantLock`的`lock()`方法内部调用了其成员变量`sync`的`acquire(1)`方法。这里的`sync`是`ReentrantLock`的一个内部类实例。

**`sync` 的类型是 `NonfairSync`**

![](img/43955ff99962d0b7c89b26d02056500d_19.png)

![](img/43955ff99962d0b7c89b26d02056500d_21.png)

通过调试或查看源码可知，默认情况下（非公平锁），`sync`是`NonfairSync`类的实例。`NonfairSync`是`Sync`的子类，而`Sync`又是AQS（`AbstractQueuedSynchronizer`）的子类。

因此，我们得到了初步的类继承关系：**`NonfairSync` -> `Sync` -> `AbstractQueuedSynchronizer (AQS)`**。

**`sync.acquire(1)` -> `AQS.acquire(1)`**

![](img/43955ff99962d0b7c89b26d02056500d_23.png)

`NonfairSync`本身没有实现`acquire`方法，因此调用的是其父类AQS的`acquire(int arg)`方法。这是理解AQS作为锁实现核心框架的关键一步。

![](img/43955ff99962d0b7c89b26d02056500d_25.png)

**`AQS.acquire(1)` 的内部逻辑**

![](img/43955ff99962d0b7c89b26d02056500d_27.png)

![](img/43955ff99962d0b7c89b26d02056500d_29.png)

在AQS的`acquire`方法中，核心逻辑是尝试获取锁。其伪代码逻辑如下：
```java
public final void acquire(int arg) {
    if (!tryAcquire(arg) && acquireQueued(addWaiter(Node.EXCLUSIVE), arg)) {
        selfInterrupt();
    }
}
```
该方法首先调用`tryAcquire(arg)`尝试获取锁。如果成功，则直接返回；如果失败，则会将当前线程包装成节点加入等待队列，并可能挂起线程。

![](img/43955ff99962d0b7c89b26d02056500d_31.png)

**`tryAcquire(arg)` 的模板方法模式**

`AQS.tryAcquire(int arg)` 是一个**模板方法**。它在AQS中的默认实现是直接抛出异常：
```java
protected boolean tryAcquire(int arg) {
    throw new UnsupportedOperationException();
}
```
这意味着AQS将获取锁的具体逻辑交由子类实现。这就像是一个造车的模板：AQS定义了“获取锁”这个流程，但“如何尝试获取”（是公平策略还是非公平策略）则由具体的子类（如`NonfairSync`）来实现。这个需要子类重写的方法被称为**钩子函数（Hook Method）**。

**`AQS.acquire` -> `NonfairSync.tryAcquire`**

在`ReentrantLock`（非公平模式）的上下文中，AQS的`acquire`方法调用的`tryAcquire`，实际上是由子类`NonfairSync`重写后的版本。我们跟进`NonfairSync.tryAcquire`，会发现它内部又调用了`nonfairTryAcquire`方法。至此，我们进入了`ReentrantLock`实现锁获取逻辑的核心地带。

![](img/43955ff99962d0b7c89b26d02056500d_33.png)

## 总结

![](img/43955ff99962d0b7c89b26d02056500d_35.png)

本节课中我们一起学习了`ReentrantLock.lock()`方法的源码调用链路。我们掌握了通过画图来梳理复杂调用关系的方法，并理解了从`ReentrantLock`到内部类`NonfairSync`，再到其父类AQS的继承体系。最关键的是，我们认识了AQS中**模板方法模式**的应用：`acquire`方法定义了获取锁的框架，而具体的尝试获取逻辑（`tryAcquire`）则作为钩子函数，由`NonfairSync`这样的子类来提供具体实现。这为我们后续深入分析锁的公平/非公平实现、状态管理以及等待队列机制打下了坚实的基础。