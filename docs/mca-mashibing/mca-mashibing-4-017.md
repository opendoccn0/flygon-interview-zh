# 017：使用Arthas进行定位与调优 🛠️

![](img/7481e73e8c2a63e8097c5d8dfbc85dfe_1.png)

![](img/7481e73e8c2a63e8097c5d8dfbc85dfe_2.png)

![](img/7481e73e8c2a63e8097c5d8dfbc85dfe_4.png)

![](img/7481e73e8c2a63e8097c5d8dfbc85dfe_6.png)

![](img/7481e73e8c2a63e8097c5d8dfbc85dfe_8.png)

![](img/7481e73e8c2a63e8097c5d8dfbc85dfe_10.png)

在本节课中，我们将学习如何使用阿里开源的专业诊断工具Arthas。Arthas是一款功能强大的在线诊断工具，可以帮助我们实时监控、诊断和调优Java应用程序，而无需重启服务。我们将通过实战演示，掌握其核心命令的使用方法。

![](img/7481e73e8c2a63e8097c5d8dfbc85dfe_12.png)

![](img/7481e73e8c2a63e8097c5d8dfbc85dfe_14.png)

![](img/7481e73e8c2a63e8097c5d8dfbc85dfe_16.png)

![](img/7481e73e8c2a63e8097c5d8dfbc85dfe_17.png)

## 概述与启动

![](img/7481e73e8c2a63e8097c5d8dfbc85dfe_19.png)

![](img/7481e73e8c2a63e8097c5d8dfbc85dfe_20.png)

![](img/7481e73e8c2a63e8097c5d8dfbc85dfe_22.png)

![](img/7481e73e8c2a63e8097c5d8dfbc85dfe_24.png)

![](img/7481e73e8c2a63e8097c5d8dfbc85dfe_26.png)

![](img/7481e73e8c2a63e8097c5d8dfbc85dfe_28.png)

Arthas是阿里开源的一款Java诊断工具，拥有完善的中文文档。本节我们将直接使用它，安装过程请自行完成。

![](img/7481e73e8c2a63e8097c5d8dfbc85dfe_30.png)

![](img/7481e73e8c2a63e8097c5d8dfbc85dfe_32.png)

![](img/7481e73e8c2a63e8097c5d8dfbc85dfe_34.png)

下载并解压Arthas后，进入其目录，执行 `java -jar arthas-boot.jar` 即可启动。启动后，Arthas会自动探测当前机器上的Java进程。

```
java -jar arthas-boot.jar
```

选择对应的进程编号进行附着，当看到类似 `Attach to 12202 success.` 的输出时，说明Arthas已成功挂载到目标Java进程上。

## 核心命令详解

![](img/7481e73e8c2a63e8097c5d8dfbc85dfe_36.png)

成功连接后，我们就可以使用Arthas的各种命令了。输入 `help` 可以查看所有可用命令。

![](img/7481e73e8c2a63e8097c5d8dfbc85dfe_38.png)

### 1. 系统仪表盘：dashboard 📊

![](img/7481e73e8c2a63e8097c5d8dfbc85dfe_40.png)

![](img/7481e73e8c2a63e8097c5d8dfbc85dfe_42.png)

![](img/7481e73e8c2a63e8097c5d8dfbc85dfe_44.png)

`dashboard` 命令是最常用、最直观的命令之一。它提供了一个命令行下的实时仪表盘。

![](img/7481e73e8c2a63e8097c5d8dfbc85dfe_46.png)

![](img/7481e73e8c2a63e8097c5d8dfbc85dfe_48.png)

![](img/7481e73e8c2a63e8097c5d8dfbc85dfe_50.png)

```
dashboard
```

![](img/7481e73e8c2a63e8097c5d8dfbc85dfe_52.png)

这个仪表盘综合了类似 `top`、`top -Hp` 和 `jstat` 命令的功能。在这里，你可以看到：
*   **线程信息**：哪些线程正在消耗CPU，按消耗量排序，并显示线程状态。
*   **内存信息**：堆内存（Eden区、Survivor区、老年代）和非堆内存的使用情况。

使用Arthas的 `dashboard`，可以免去在 `jstack` 和 `top -Hp` 命令间进行十进制与十六进制线程ID转换的麻烦，直接定位到消耗CPU的线程。

### 2. 线程分析：thread 🧵

`thread` 命令用于列出所有线程信息。

![](img/7481e73e8c2a63e8097c5d8dfbc85dfe_54.png)

![](img/7481e73e8c2a63e8097c5d8dfbc85dfe_56.png)

```
thread
```

![](img/7481e73e8c2a63e8097c5d8dfbc85dfe_58.png)

它会展示所有线程，并标识出CPU消耗最高的线程。该命令有一个非常强大的参数 `-b`。

![](img/7481e73e8c2a63e8097c5d8dfbc85dfe_60.png)

以下是 `thread` 命令的一些常用参数：

![](img/7481e73e8c2a63e8097c5d8dfbc85dfe_62.png)

*   **`thread -b`**：**查找死锁**。此命令可以快速定位持有锁并阻塞了最多线程的“罪魁祸首”。如果程序存在死锁，它会直接指出，而使用 `jstack` 则需要人工分析线程等待链。
*   **`thread -n 3`**：列出CPU使用率最高的前3个线程。
*   **`thread id`**：查看指定ID线程的详细堆栈信息。

![](img/7481e73e8c2a63e8097c5d8dfbc85dfe_64.png)

![](img/7481e73e8c2a63e8097c5d8dfbc85dfe_66.png)

### 3. JVM信息：jvm ℹ️

![](img/7481e73e8c2a63e8097c5d8dfbc85dfe_68.png)

![](img/7481e73e8c2a63e8097c5d8dfbc85dfe_70.png)

![](img/7481e73e8c2a63e8097c5d8dfbc85dfe_72.png)

![](img/7481e73e8c2a63e8097c5d8dfbc85dfe_74.png)

![](img/7481e73e8c2a63e8097c5d8dfbc85dfe_76.png)

`jvm` 命令类似于 `jinfo`，用于查看当前JVM的详细信息。

```
jvm
```

它可以列出JVM的各种参数设置。其中一个有用的信息是查看垃圾回收器类型：

```
jvm | grep garbage
```

例如，输出可能显示年轻代使用 `Copy` 算法，老年代使用 `MarkSweepCompact` 算法（即Serial Old），并在碎片化严重时进行压缩（Compact）。

### 4. 反编译：jad 🔍

`jad` 命令用于**在线反编译**指定的Java类。

![](img/7481e73e8c2a63e8097c5d8dfbc85dfe_78.png)

![](img/7481e73e8c2a63e8097c5d8dfbc85dfe_80.png)

```
jad com.example.YourClass
```

**这个功能非常实用**。在大型项目中，多个团队协作，可能会发生依赖版本错误的问题。例如，A团队错误地引用了B团队的老版本JAR包，导致运行结果不符合预期。通过在线反编译，可以直接查看生产环境上实际运行的代码版本，快速定位是否是版本问题，避免团队间无谓的争论。

### 5. 热更新代码：redefine ♻️

![](img/7481e73e8c2a63e8097c5d8dfbc85dfe_82.png)

`redefine` 命令是Arthas的“杀手锏”之一，它允许**在线修改并重新加载Class文件**，而无需重启应用。

![](img/7481e73e8c2a63e8097c5d8dfbc85dfe_84.png)

![](img/7481e73e8c2a63e8097c5d8dfbc85dfe_86.png)

**操作流程如下：**
1.  在本地修改源代码（例如，将输出从 `1` 改为 `2`）。
2.  编译生成新的 `.class` 文件。
3.  在Arthas中使用 `redefine` 命令上传并重新定义这个类。

```
redefine /path/to/YourNewClass.class
```

**应用场景**：在大型在线系统中，重启服务往往需要复杂的审批流程。如果遇到紧急Bug（例如，商品价格误标），可以使用 `redefine` 进行紧急修复，待下次正常版本发布时再固化修改。这常被称为“救命”操作。

> **注意**：`redefine` 命令对系统性能有一定影响，通常会使性能下降10%-15%，且并非所有修改都支持（如方法签名变更）。

### 6. 方法调用追踪：trace 🕵️

`trace` 命令用于**追踪方法内部调用路径，并统计每个节点的耗时**，是性能瓶颈定位的利器。

![](img/7481e73e8c2a63e8097c5d8dfbc85dfe_88.png)

假设我们有一个方法调用链：`A()` -> `B()` -> `C()`，但整个请求响应很慢。使用 `trace` 可以快速定位是哪个方法耗时过长。

![](img/7481e73e8c2a63e8097c5d8dfbc85dfe_90.png)

```
trace com.example.ABC a
```

执行后，Arthas会监控该方法的所有调用。输出结果会显示：
*   `A()` 方法总耗时。
*   在 `A()` 方法中，自身逻辑（如`sleep`）耗时。
*   在 `A()` 方法中，调用 `B()` 方法的耗时。
*   以此类推，层层递进。

![](img/7481e73e8c2a63e8097c5d8dfbc85dfe_92.png)

通过分析，我们可以迅速发现是 `B()` 还是 `C()` 成为了性能瓶颈。这相当于一个**单机版的链路追踪工具**。对于跨服务的分布式链路追踪，则需要使用 SkyWalking、Zipkin 等工具。

![](img/7481e73e8c2a63e8097c5d8dfbc85dfe_94.png)

## 总结

本节课我们一起学习了阿里开源诊断工具Arthas的核心实战功能。

我们首先了解了如何启动并附着到目标Java进程。接着，我们掌握了几个关键命令：使用 **`dashboard`** 一览系统全局状态；用 **`thread -b`** 快速定位死锁；通过 **`jad`** 在线反编译验证运行代码版本；借助 **`redefine`** 实现不停机热修复线上Bug；最后，利用 **`trace`** 命令精准定位方法调用链中的性能瓶颈。

![](img/7481e73e8c2a63e8097c5d8dfbc85dfe_96.png)

Arthas集成了多种JDK自带命令的功能，并提供了更直观、更强大的交互方式，极大地提升了Java应用的线上问题诊断和调优效率。建议在日常开发和运维中多加练习，使其成为你工具箱中的得力助手。