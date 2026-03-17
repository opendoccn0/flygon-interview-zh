# JVM调优实战：P16：使用Arthas定位百万级TPS系统频繁GC问题 🔍

## 概述
在本节课中，我们将学习如何使用阿里开源的Arthas工具，对一个模拟的、存在内存泄漏问题的百万级TPS信用卡风控系统进行JVM调优实战。我们将从回顾基础知识开始，逐步掌握Arthas的核心命令，并最终定位到导致频繁Full GC和OOM的程序问题。

## 回顾与引入
上一节我们介绍了常见的垃圾回收器及其组合，以及如何使用简单的JDK命令观察JVM状态。本节中，我们来看看一个更强大的“核武器”级工具——Arthas。

![](img/5c927bccdd368bb5a532245c3bdfd4f5_1.png)

昨天我们运行了一个模拟信用卡风控模型匹配的小程序。该程序本身存在内存问题，运行一段时间后内存会不断增长。在实际调优中，除了基础的JDK命令，Arthas是一个特别好用的工具。掌握其操作，能让你的简历具备“JVM调优经验”的含金量。

## 启动与连接Arthas
首先，我们需要让目标Java进程运行起来。Arthas本身也是一个Java进程，启动后会通过JVM TI（Java Virtual Machine Tool Interface）接口Attach到目标进程上进行观察和诊断。

以下是启动和连接步骤：
1.  运行存在问题的Java应用程序。
2.  启动Arthas，并输入目标进程的PID（例如2176）进行连接。
3.  连接成功后，会进入Arthas的命令行界面。

## Arthas核心命令详解
Arthas命令繁多，建议直接查阅其GitHub主页的详细中文文档，或在命令行中使用 `help` 命令查看。下面介绍几个最常用和强大的命令。

### 全局仪表盘：dashboard
`dashboard` 命令提供了一个动态刷新的命令行仪表盘，用于全局监控目标JVM的状态。

**核心信息包括：**
*   **线程信息**：显示最繁忙的线程、线程状态、CPU占用率等。如果某个线程持续占用100% CPU，则很可能存在问题。
*   **内存信息**：动态展示Eden区、Survivor区、老年代（Tenured Generation）的内存使用百分比和容量。
*   **运行时信息**：显示操作系统、Java版本等基础信息。

这个命令非常适合用于观察内存是否不断增长、GC是否频繁，以及定位热点线程。

### 查看JVM信息：jvm
`jvm` 命令用于显示详细的JVM信息，比JDK自带的 `jinfo` 命令更全面。

**特别有用的信息是：**
*   当前使用的垃圾回收器组合（例如：`PS Scavenge` (Young GC) + `PS MarkSweep` (Old GC)），这对应我们之前讲的Parallel Scavenge + Parallel Old组合。

### 线程分析：thread
`thread` 命令用于分析和查看JVM中的所有线程，功能比 `jstack` 更强大易用。

**常用操作：**
*   `thread`：列出所有线程。
*   `thread 16`：查看ID为16的线程的详细堆栈信息。
*   `thread -n 3`：列出CPU占用率最高的3个线程。
*   `thread -b`：一键检测并列出当前阻塞了其他线程、可能导致死锁的线程（如果存在）。

任何命令后加 `-h` 或 `--help` 都可以查看详细用法和示例。

### 类与方法查找：sc & sm
在定位问题时，我们常常需要先找到特定的类和方法。

**sc (Search Class)**：用于搜索已加载的类。
*   `sc com.mashibing.jvm.*`：查找指定包下的所有类。

**sm (Search Method)**：用于查看类的方法信息。
*   `sm com.mashibing.jvm.JVMCase1`：列出`JVMCase1`类的所有方法。
*   `sm com.mashibing.jvm.JVMCase1 main`：查看`main`方法的详细信息。

找到目标方法后，就可以使用更强大的监控命令。

### 方法执行监控：trace & monitor
这两个命令是性能问题定位的利器。

**trace**：追踪方法内部调用路径，并输出每个节点的耗时。用于定位方法性能瓶颈。
```bash
trace com.example.OrderService makeOrder
```

**monitor**：监控方法的执行统计数据，如调用次数、成功率、平均耗时等。
```bash
monitor -c 5 com.example.OrderService makeOrder
```

## 实战：定位频繁GC与OOM
现在，我们回到那个有问题的风控小程序。程序运行一段时间后，会观察到频繁的Full GC，最终导致OOM（OutOfMemoryError）进程僵死。

![](img/5c927bccdd368bb5a532245c3bdfd4f5_3.png)

### 关键命令：heapdump
在发生OOM或内存异常时，最关键的步骤是**导出堆内存快照（Heap Dump）**进行分析。
```bash
heapdump /tmp/dump.hprof
```
导出后，可以使用MAT（Memory Analyzer Tool）、JProfiler等工具分析 `dump.hprof` 文件，精确查看是哪个对象占用了大量内存且无法被回收，从而定位内存泄漏的根源。

### 日志配置最佳实践（补充知识）
在实战和面试中，GC日志的配置也很重要。一个专业的配置应该是**滚动日志**，而不是单个无限增大的文件。

**业余配置（不推荐）：**
```
-Xloggc:gc.log
```

**推荐配置：**
```
-Xloggc:./logs/gc-%t.log -XX:+UseGCLogFileRotation -XX:NumberOfGCLogFiles=5 -XX:GCLogFileSize=20M
```
**参数说明：**
*   `-XX:+UseGCLogFileRotation`：启用GC日志滚动。
*   `-XX:NumberOfGCLogFiles=5`：保留5个日志文件。
*   `-XX:GCLogFileSize=20M`：每个日志文件最大20MB。
这样总共只占用约100MB磁盘空间，便于管理和分析。面试中被问到日志配置时，这能体现你的工程经验。

![](img/5c927bccdd368bb5a532245c3bdfd4f5_5.png)

## 总结
本节课我们一起学习了JVM调优的实战利器——Arthas。我们从连接进程开始，逐步掌握了：
1.  使用 `dashboard` 进行全局实时监控。
2.  使用 `jvm`、`thread` 查看详细运行时和线程信息。
3.  使用 `sc`/`sm` 定位类和目标方法。
4.  使用 `trace`/`monitor` 对关键方法进行性能监控。
5.  最重要的是，在出现内存问题时，使用 `heapdump` 导出堆快照进行根本原因分析。
最后，我们还补充了生产环境GC日志配置的最佳实践。通过这套组合拳，你能够有效地定位并分析诸如“百万级TPS系统频繁GC”这类复杂的性能问题。