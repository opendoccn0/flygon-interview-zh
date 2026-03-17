# 007：根据需求进行JVM的规划和预调优 🎯

在本节课中，我们将学习如何在实战中定位JVM产生的各类问题，例如频繁的Full GC（FGC）和内存溢出（OOM）。我们将通过一个模拟问题的小程序，演示从问题观察到定位分析的全过程，并介绍实用的命令行工具。

![](img/97ef59242d4aac635cc0dacdf899ab0b_1.png)

---

## 问题观察与初步分析 🔍

上一节我们介绍了JVM调优的范畴。本节中，我们来看看如何在实际运行中发现问题。

![](img/97ef59242d4aac635cc0dacdf899ab0b_3.png)

首先，一个健康的JVM系统，其内存占用会在垃圾回收器的调节下保持相对稳定，不会持续增长或频繁进行Full GC。如果出现内存持续增长、频繁Full GC或最终导致OutOfMemoryError（OOM），则表明程序存在问题。

我们可以通过系统监控报警或手动命令来观察问题。一个简单的命令是 `top`。

![](img/97ef59242d4aac635cc0dacdf899ab0b_5.png)

![](img/97ef59242d4aac635cc0dacdf899ab0b_5.png)

执行 `top` 命令后，可以查看进程的CPU和内存使用情况。如果发现某个Java进程的内存占用（`%MEM`）持续增长直至接近100%，或者CPU使用率（`%CPU`）异常偏高，就说明该进程可能存在问题。

![](img/97ef59242d4aac635cc0dacdf899ab0b_7.png)

![](img/97ef59242d4aac635cc0dacdf899ab0b_9.png)

![](img/97ef59242d4aac635cc0dacdf899ab0b_11.png)

![](img/97ef59242d4aac635cc0dacdf899ab0b_12.png)

同时，查看JVM的GC日志也是重要手段。如果发现每次Full GC后，堆内存回收量极小（例如从19839K回收到19838K，仅回收1K），则意味着堆内存中存在大量无法回收的“活对象”，这通常是**内存泄漏（Memory Leak）**的典型表现。

![](img/97ef59242d4aac635cc0dacdf899ab0b_14.png)

![](img/97ef59242d4aac635cc0dacdf899ab0b_16.png)

**内存泄漏**是指程序分配了内存后，由于疏忽或错误，导致这些内存无法被垃圾回收器回收。**内存溢出**则是指程序申请内存时，没有足够的内存空间供其使用。泄漏积累到一定程度，就会引发溢出。

![](img/97ef59242d4aac635cc0dacdf899ab0b_18.png)

---

![](img/97ef59242d4aac635cc0dacdf899ab0b_20.png)

![](img/97ef59242d4aac635cc0dacdf899ab0b_22.png)

![](img/97ef59242d4aac635cc0dacdf899ab0b_23.png)

![](img/97ef59242d4aac635cc0dacdf899ab0b_25.png)

## 定位工具概述 🛠️

![](img/97ef59242d4aac635cc0dacdf899ab0b_27.png)

![](img/97ef59242d4aac635cc0dacdf899ab0b_29.png)

![](img/97ef59242d4aac635cc0dacdf899ab0b_31.png)

发现问题后，我们需要工具来深入定位。定位工具有图形界面和命令行两类。

![](img/97ef59242d4aac635cc0dacdf899ab0b_33.png)

![](img/97ef59242d4aac635cc0dacdf899ab0b_35.png)

常见的图形化工具有JConsole、JVisualVM以及功能强大但收费的JProfiler。它们可以连接到本地或远程JVM进程进行监控。

![](img/97ef59242d4aac635cc0dacdf899ab0b_37.png)

![](img/97ef59242d4aac635cc0dacdf899ab0b_39.png)

![](img/97ef59242d4aac635cc0dacdf899ab0b_41.png)

![](img/97ef59242d4aac635cc0dacdf899ab0b_49.png)

![](img/97ef59242d4aac635cc0dacdf899ab0b_43.png)

然而，在生产环境中，出于安全性和性能考虑，通常不允许直接开放端口进行远程图形化连接。因此，**命令行工具**是在线定位问题的更常用选择。

Java自带一系列命令行工具，例如：
*   `jps`：列出Java进程。
*   `jstat`：查看JVM统计信息，如GC情况。
*   `jstack`：打印线程堆栈信息。
*   `jmap`：生成堆内存转储（Heap Dump）。

![](img/97ef59242d4aac635cc0dacdf899ab0b_45.png)

![](img/97ef59242d4aac635cc0dacdf899ab0b_47.png)

但上述工具功能相对分散。本节重点推荐一款功能强大的开源命令行诊断工具——**Arthas**。

---

![](img/97ef59242d4aac635cc0dacdf899ab0b_49.png)

## 使用Arthas进行诊断 🚀

Arthas是阿里开源的Java诊断工具，功能集成度高，非常适用于在线问题排查。

![](img/97ef59242d4aac635cc0dacdf899ab0b_51.png)

安装并启动Arthas后，它会检测到当前机器上的Java进程。使用 `dashboard` 命令可以进入一个实时监控面板。

![](img/97ef59242d4aac635cc0dacdf899ab0b_79.png)

![](img/97ef59242d4aac635cc0dacdf899ab0b_53.png)

以下是 `dashboard` 命令输出面板的核心部分解析：

1.  **线程列表（Threads）**：按CPU使用率从高到低排列。可以快速发现哪个线程占用了过高的CPU资源。
2.  **内存概览（Memory）**：显示堆内存各区域（Eden, Survivor, Old Gen）和非堆内存的使用情况。如果老年代（Old Gen）使用量持续增长且Full GC后回收效果甚微，就指向了内存泄漏。
3.  **运行时信息**：显示JVM版本、主机信息等。

![](img/97ef59242d4aac635cc0dacdf899ab0b_55.png)

通过 `dashboard` 命令，我们可以对系统的线程和内存状况有一个宏观的快速了解。

![](img/97ef59242d4aac635cc0dacdf899ab0b_57.png)

![](img/97ef59242d4aac635cc0dacdf899ab0b_59.png)

![](img/97ef59242d4aac635cc0dacdf899ab0b_61.png)

---

![](img/97ef59242d4aac635cc0dacdf899ab0b_63.png)

## 实战：定位CPU暴增问题 ⚡

![](img/97ef59242d4aac635cc0dacdf899ab0b_65.png)

一个常见的面试题是：如何定位一个Java进程CPU使用率突然暴增的问题？

![](img/97ef59242d4aac635cc0dacdf899ab0b_67.png)

![](img/97ef59242d4aac635cc0dacdf899ab0b_69.png)

![](img/97ef59242d4aac635cc0dacdf899ab0b_71.png)

使用Arthas可以这样操作：

![](img/97ef59242d4aac635cc0dacdf899ab0b_73.png)

![](img/97ef59242d4aac635cc0dacdf899ab0b_75.png)

![](img/97ef59242d4aac635cc0dacdf899ab0b_77.png)

![](img/97ef59242d4aac635cc0dacdf899ab0b_79.png)

1.  通过 `top` 命令找到CPU使用率异常的Java进程ID（PID）。
2.  启动Arthas并附着（attach）到该进程：`java -jar arthas-boot.jar [PID]`。
3.  在Arthas命令行中输入 `dashboard`，观察线程列表。
4.  识别出CPU占用率最高的线程。
5.  使用 `thread [线程ID]` 命令查看该线程的详细堆栈信息，分析其正在执行的代码，从而定位问题根源。

![](img/97ef59242d4aac635cc0dacdf899ab0b_81.png)

例如，如果发现是某个业务线程池中的线程在疯狂执行，就可以进一步检查该线程池的任务队列和任务逻辑。

![](img/97ef59242d4aac635cc0dacdf899ab0b_83.png)

---

![](img/97ef59242d4aac635cc0dacdf899ab0b_85.png)

## 总结 📝

![](img/97ef59242d4aac635cc0dacdf899ab0b_87.png)

![](img/97ef59242d4aac635cc0dacdf899ab0b_89.png)

![](img/97ef59242d4aac635cc0dacdf899ab0b_91.png)

本节课中我们一起学习了JVM问题定位的实战流程：

![](img/97ef59242d4aac635cc0dacdf899ab0b_93.png)

1.  **观察问题**：通过系统命令（如`top`）或GC日志，发现内存持续增长、频繁Full GC或CPU异常等异常现象。
2.  **理解概念**：区分了**内存泄漏**（对象无法回收）和**内存溢出**（内存不足）及其关联。
3.  **选用工具**：了解了图形化工具（JVisualVM）的局限性，并认识到命令行工具（特别是Arthas）在生产环境中的实用性。
4.  **实战定位**：以CPU暴增问题为例，演示了如何使用Arthas的 `dashboard` 等命令快速定位问题线程。

![](img/97ef59242d4aac635cc0dacdf899ab0b_95.png)

掌握这些方法和工具，你就能在面对JVM性能问题时，有章法地进行排查和定位，为后续的调优打下坚实基础。