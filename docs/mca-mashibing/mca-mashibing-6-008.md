# 008：优化运行JVM运行环境（慢、卡顿）🚀

![](img/3e5ee26e6ad961a0d48af46acb4935d9_1.png)

![](img/3e5ee26e6ad961a0d48af46acb4935d9_3.png)

![](img/3e5ee26e6ad961a0d48af46acb4935d9_5.png)

在本节课中，我们将学习如何排查和定位JVM运行环境中常见的性能问题，特别是CPU占用率过高和内存泄漏导致的系统卡顿。我们将介绍实用的命令行工具和分析方法，帮助初学者理解问题排查的基本思路。

![](img/3e5ee26e6ad961a0d48af46acb4935d9_7.png)

![](img/3e5ee26e6ad961a0d48af46acb4935d9_8.png)

## 线程命名规范与问题定位🧵

上一节我们介绍了JVM的基本概念，本节中我们来看看如何从线程层面定位问题。

阿里巴巴内部的编程规约要求，在创建线程或线程池时，必须指定有意义的线程名称。这样做的核心原因是：当系统出现问题时（例如CPU占用率达到100%），我们需要快速定位是哪个线程导致了问题，以及这个线程的用途是什么。

![](img/3e5ee26e6ad961a0d48af46acb4935d9_10.png)

![](img/3e5ee26e6ad961a0d48af46acb4935d9_12.png)

![](img/3e5ee26e6ad961a0d48af46acb4935d9_14.png)

## CPU占用率100%如何排查？🔥

![](img/3e5ee26e6ad961a0d48af46acb4935d9_16.png)

![](img/3e5ee26e6ad961a0d48af46acb4935d9_18.png)

![](img/3e5ee26e6ad961a0d48af46acb4935d9_20.png)

当系统出现CPU暴增的情况时，排查流程如下：

![](img/3e5ee26e6ad961a0d48af46acb4935d9_22.png)

![](img/3e5ee26e6ad961a0d48af46acb4935d9_24.png)

1.  **定位问题线程**：首先需要找出是哪个线程占用了大量CPU资源。可以使用Linux命令 `top -Hp [进程ID]` 或Arthas工具的 `dashboard` / `thread` 命令来观察。
2.  **分析线程类型**：确定高CPU线程后，需要区分它是**业务线程**还是**JVM系统线程**（通常是GC线程）。
    *   **业务线程**：需要检查该线程的业务逻辑代码。在Arthas中，可以使用 `thread [线程ID]` 命令打印该线程的堆栈信息，从而定位到具体的方法调用链。
    *   **GC线程**：如果占用CPU的是GC线程，则说明发生了垃圾回收异常。此时需要去查看**GC日志**，分析是发生了频繁GC还是一次Full GC时间过长等问题。

![](img/3e5ee26e6ad961a0d48af46acb4935d9_26.png)

![](img/3e5ee26e6ad961a0d48af46acb4935d9_28.png)

![](img/3e5ee26e6ad961a0d48af46acb4935d9_30.png)

以下是使用Arthas查看线程CPU占用的示例：
```bash
# 查看所有线程信息
thread
# 查看指定线程ID的堆栈信息
thread 17
```

![](img/3e5ee26e6ad961a0d48af46acb4935d9_32.png)

## 死锁如何排查？🔒

如果怀疑系统中存在死锁，可以使用以下方法进行排查。

![](img/3e5ee26e6ad961a0d48af46acb4935d9_34.png)

![](img/3e5ee26e6ad961a0d48af46acb4935d9_36.png)

使用Arthas工具排查死锁非常简单。`thread` 命令有一个 `-b` 参数，专门用于查找可能导致死锁的线程。

![](img/3e5ee26e6ad961a0d48af46acb4935d9_38.png)

![](img/3e5ee26e6ad961a0d48af46acb4935d9_40.png)

以下是相关命令：
```bash
# 查看thread命令帮助，了解-b参数
thread -h
# 查找持有锁并阻塞了最多其他线程的线程（可能死锁）
thread -b
```
`-b` 参数的意思是“include blocking threads, find the thread who is holding a lock that blocks the most threads”，即找出那个持有一把锁，并导致最多其他线程被阻塞的线程，这通常意味着存在死锁。

![](img/3e5ee26e6ad961a0d48af46acb4935d9_42.png)

## 内存泄漏与对象分析💾

![](img/3e5ee26e6ad961a0d48af46acb4935d9_44.png)

上一节我们介绍了CPU和死锁的排查，本节中我们来看看如何揪出导致内存泄漏的“元凶”对象。

![](img/3e5ee26e6ad961a0d48af46acb4935d9_46.png)

![](img/3e5ee26e6ad961a0d48af46acb4935d9_48.png)

如果系统因内存泄漏导致频繁Full GC，我们需要找出是哪些对象在持续占用内存。这时一般会使用 `jmap` 命令。

![](img/3e5ee26e6ad961a0d48af46acb4935d9_50.png)

![](img/3e5ee26e6ad961a0d48af46acb4935d9_52.png)

![](img/3e5ee26e6ad961a0d48af46acb4935d9_54.png)

`jmap` 是JDK自带的重要工具，用于生成堆内存的快照（Heap Dump）或查看堆内存中对象的统计信息。**注意：`jmap` 命令在生产环境直接使用可能导致STW（Stop-The-World）停顿，影响服务，需谨慎。**

![](img/3e5ee26e6ad961a0d48af46acb4935d9_56.png)

![](img/3e5ee26e6ad961a0d48af46acb4935d9_58.png)

![](img/3e5ee26e6ad961a0d48af46acb4935d9_60.png)

以下是 `jmap` 命令的一个常用示例，用于查看堆中对象实例的直方图：
```bash
# 生成指定Java进程的堆中对象直方图，并只输出前20行
jmap -histo:live [进程ID] | head -20
```
执行后，你会看到类似以下的输出，显示了哪些类的实例数量最多，从而快速定位可疑对象：
```
 num     #instances         #bytes  class name
----------------------------------------------
   1:        390000       152100000  java.util.concurrent.ScheduledFutureTask
   2:        390000        62400000  com.example.BigAnimal
   ...
```

![](img/3e5ee26e6ad961a0d48af46acb4935d9_62.png)

![](img/3e5ee26e6ad961a0d48af46acb4935d9_64.png)

![](img/3e5ee26e6ad961a0d48af46acb4935d9_66.png)

## 安全获取堆转储文件📁

![](img/3e5ee26e6ad961a0d48af46acb4935d9_68.png)

![](img/3e5ee26e6ad961a0d48af46acb4935d9_70.png)

![](img/3e5ee26e6ad961a0d48af46acb4935d9_72.png)

![](img/3e5ee26e6ad961a0d48af46acb4935d9_74.png)

既然直接在生产环境使用 `jmap` 有风险，那么如何安全地获取内存快照呢？

![](img/3e5ee26e6ad961a0d48af46acb4935d9_76.png)

有以下几种安全的策略：

1.  **在测试环境进行压测**时使用 `jmap`。
2.  如果系统是**高可用架构**，可以隔离其中一台机器，在这台机器上执行分析。
3.  通过 **TCP流量复制**，将线上流量导到单独的测试机进行复现和分析。
4.  **配置JVM参数，让JVM在发生OOM时自动生成堆转储文件**。这是最常用且对线上影响最小的方式。

推荐配置的JVM参数如下：
```
-XX:+HeapDumpOnOutOfMemoryError -XX:HeapDumpPath=/path/to/dump.hprof
```
*   **`-XX:+HeapDumpOnOutOfMemoryError`**：当JVM发生 `OutOfMemoryError` 时，自动生成堆转储文件。
*   **`-XX:HeapDumpPath`**：指定堆转储文件的保存路径。

![](img/3e5ee26e6ad961a0d48af46acb4935d9_78.png)

这个参数**不会影响线上正常性能**，因为它只在程序即将因OOM崩溃时触发，此时“病人”已“病危”，生成“病历”（堆转储文件）用于事后分析是必要的。

## 分析堆转储文件🔍

当我们通过配置参数或其它方式获得了堆转储文件（`.hprof` 文件）后，下一步就是分析它。

可以使用多种工具来分析堆转储文件，例如：JDK自带的 `jhat`、`jvisualvm`，以及常用的 **Eclipse Memory Analyzer Tool (MAT)**。

![](img/3e5ee26e6ad961a0d48af46acb4935d9_80.png)

分析步骤通常很简单：
1.  将堆转储文件从服务器下载到本地开发环境。
2.  使用MAT等工具打开该文件。
3.  工具会自动解析并展示内存概况，例如：
    *   **类直方图**：直接查看哪些类的实例数量最多、占用内存最大。
    *   **支配树**：查看对象间的引用关系，找到保持大量对象存活的GC Root。
    *   **OQL控制台**：使用类SQL的语法查询特定对象。

![](img/3e5ee26e6ad961a0d48af46acb4935d9_82.png)

例如，在MAT中查看类直方图，可以迅速发现如 `BigDecimal`、`ScheduledFutureTask` 等对象实例数量异常增多，从而定位到可能发生内存泄漏的代码区域。

![](img/3e5ee26e6ad961a0d48af46acb4935d9_84.png)

![](img/3e5ee26e6ad961a0d48af46acb4935d9_86.png)

![](img/3e5ee26e6ad961a0d48af46acb4935d9_88.png)

也可以使用OQL进行查询：
```sql
-- 查询所有String对象
SELECT * FROM java.lang.String s
```

![](img/3e5ee26e6ad961a0d48af46acb4935d9_90.png)

![](img/3e5ee26e6ad961a0d48af46acb4935d9_92.png)

![](img/3e5ee26e6ad961a0d48af46acb4935d9_94.png)

![](img/3e5ee26e6ad961a0d48af46acb4935d9_96.png)

## 使用Arthas生成堆转储⚡

![](img/3e5ee26e6ad961a0d48af46acb4935d9_98.png)

除了 `jmap`，Arthas也提供了生成堆转储文件的命令，更加方便。

在Arthas中，可以使用 `heapdump` 命令来导出堆内存快照。

![](img/3e5ee26e6ad961a0d48af46acb4935d9_100.png)

以下是命令示例：
```bash
# 导出堆转储文件到指定路径
heapdump /root/dump-20240614.hprof
# 或者只导出存活的对象
heapdump --live /root/dump-live.hprof
```

## 总结📝

本节课中我们一起学习了JVM性能问题排查的核心实战技能：

1.  **规范先行**：为线程设置有意义的名字，是后续排查的基础。
2.  **CPU暴增排查**：先定位高CPU线程，再区分是**业务线程**（查代码）还是**GC线程**（查GC日志）。
3.  **死锁排查**：利用Arthas的 `thread -b` 命令可以快速定位死锁嫌疑线程。
4.  **内存泄漏分析**：
    *   谨慎使用 `jmap` 命令直接分析线上系统。
    *   推荐通过JVM参数 `-XX:+HeapDumpOnOutOfMemoryError` 在OOM时自动生成堆转储文件。
    *   使用MAT等工具分析堆转储文件，通过类直方图、支配树等功能找出内存消耗大户和泄漏根源。
5.  **工具使用**：熟练掌握 `jmap`、Arthas（`dashboard`， `thread`， `heapdump`）、MAT等工具的组合使用，能高效定位各类性能问题。

![](img/3e5ee26e6ad961a0d48af46acb4935d9_102.png)

![](img/3e5ee26e6ad961a0d48af46acb4935d9_104.png)

掌握这些方法，你就能系统地应对JVM环境下的CPU过高、死锁、内存泄漏等常见性能故障，并进行有效优化。