# JVM调优实战：5：系统上线前预估系统的并发访问情况

![](img/167cf299b53cd4fb028f74dca9b2765e_0.png)

![](img/167cf299b53cd4fb028f74dca9b2765e_1.png)

![](img/167cf299b53cd4fb028f74dca9b2765e_2.png)

![](img/167cf299b53cd4fb028f74dca9b2765e_4.png)

在本节课中，我们将学习如何使用阿里开源的Arthas工具进行JVM性能监控与问题定位。我们将通过一个实际的例子程序，演示如何发现内存泄漏、线程问题，并掌握几个核心的Arthas命令，让你在简历上可以自信地写上“具备JVM调优经验”。

## 回顾与工具引入

上一节我们介绍了常见的垃圾回收器组合以及使用JDK自带命令进行基础监控。本节中，我们来看看一个更强大的“核武器”级工具——Arthas。它能让我们在一个统一的界面里，更直观、更高效地完成大部分JVM问题诊断工作。

首先，我们需要启动待分析的目标程序。这个程序模拟了一个信用卡风险控制模型，它存在内存不断增长的问题。

```bash
# 假设目标Java进程的PID是2176
java -jar your_problem_app.jar
```

接着，我们启动Arthas并附加到这个进程上。

![](img/167cf299b53cd4fb028f74dca9b2765e_6.png)

```bash
# 启动Arthas并选择目标进程
./as.sh
# 在Arthas提示符下，输入进程号（例如2176）并回车
```

当看到 `[arthas@2176]$` 这样的提示符时，说明Arthas已经成功挂载到目标JVM进程上了。

## 核心监控命令详解

![](img/167cf299b53cd4fb028f74dca9b2765e_8.png)

Arthas提供了丰富的命令，我们首先学习几个最常用、最核心的。

![](img/167cf299b53cd4fb028f74dca9b2765e_10.png)

### 1. 全局仪表盘：dashboard

![](img/167cf299b53cd4fb028f74dca9b2765e_12.png)

![](img/167cf299b53cd4fb028f74dca9b2765e_14.png)

`dashboard` 命令提供了一个动态刷新的命令行图形界面，让你对JVM状态有一个全局概览。

```bash
[arthas@2176]$ dashboard
```

执行后，你会看到类似下面的信息（每隔5秒自动刷新）：
*   **线程列表**：显示最繁忙的线程、线程状态、CPU占用率。
*   **内存信息**：显示堆内存各区域（Eden, Survivor, Old Gen）的使用情况。
*   **运行时信息**：显示JVM版本、主机信息等。

这个命令非常适合快速查看系统是否有CPU占用率异常的线程，或者老年代内存是否在持续增长。

### 2. 查看JVM信息：jvm

如果你想查看更详细的JVM配置信息，比如当前使用的垃圾回收器组合，可以使用 `jvm` 命令。

```bash
[arthas@2176]$ jvm
```

这个命令的输出比JDK自带的 `jinfo` 更详细，能清晰地告诉你使用的是Parallel Scavenge + Parallel Old组合，还是G1等。

### 3. 线程分析：thread

线程问题是线上常见故障。`thread` 命令可以列出所有线程，查看指定线程的堆栈，甚至找出死锁。

![](img/167cf299b53cd4fb028f74dca9b2765e_16.png)

```bash
# 列出所有线程
[arthas@2176]$ thread

![](img/167cf299b53cd4fb028f74dca9b2765e_18.png)

![](img/167cf299b53cd4fb028f74dca9b2765e_19.png)

![](img/167cf299b53cd4fb028f74dca9b2765e_21.png)

# 查看线程ID为16的详细堆栈信息
[arthas@2176]$ thread 16

# 找出阻塞其他线程最多的线程（常用于定位死锁）
[arthas@2176]$ thread -b
```

如果你的应用线程都有规范的命名，还可以用 `thread | grep ‘你的线程名’` 进行过滤，快速定位问题线程。

![](img/167cf299b53cd4fb028f74dca9b2765e_23.png)

### 4. 类与方法查询：sc & sm

当需要检查JVM加载了哪些类，或者某个类有哪些方法时，这两个命令非常有用。

```bash
# 搜索加载的类，例如查找包含‘Test’的类
[arthas@2176]$ sc *Test*

# 搜索指定类中所有方法，例如查看String类的方法
[arthas@2176]$ sm java.lang.String

# 搜索指定类中的特定方法，例如查找main方法
[arthas@2176]$ sm com.yourpackage.YourClass main
```

![](img/167cf299b53cd4fb028f74dca9b2765e_25.png)

通常，先用 `sc` 找到关心的类，再用 `sm` 查看其方法，为后续的监控和跟踪做准备。

## 高级诊断与问题定位

掌握了基础信息查看，我们来看看如何定位更深层次的问题。我们的示例程序运行一段时间后，会出现频繁Full GC，最终导致OOM。下面介绍定位这类问题的关键命令。

### 5. 方法执行跟踪：trace & monitor

如果你怀疑某个关键方法（如生成订单的Service方法）性能低下，可以使用 `trace` 和 `monitor` 进行跟踪。

```bash
# 跟踪指定方法的调用耗时
[arthas@2176]$ trace com.yourpackage.YourService makeOrder

# 监控指定方法的调用统计，如成功率、平均耗时等
[arthas@2176]$ monitor com.yourpackage.YourService makeOrder
```
*   **trace**：会打印出该方法每次调用的执行时间，帮助你定位耗时最长的调用链路。
*   **monitor**：会统计该方法的调用次数、成功失败率、平均耗时等数据，适合监控核心接口的健康状况。

### 6. 内存泄漏定位：heapdump

当程序发生OOM或怀疑有内存泄漏时，最直接的手段是分析堆内存快照。Arthas可以轻松生成堆转储文件。

```bash
# 生成堆转储文件到指定目录
[arthas@2176]$ heapdump /tmp/dump.hprof
```

生成 `dump.hprof` 文件后，你可以使用MAT、JVisualVM等工具进行离线分析，查看是哪个对象占用了大量内存，以及它的引用链，从而找到泄漏根源。

## 实战技巧与注意事项

在实际调优中，一些细节决定了你的专业程度。

**GC日志配置**：很多人在设置GC日志时，只指定一个文件路径，这是不专业的做法。正确的做法是配置滚动日志，避免单个日志文件过大。

```bash
# 专业的GC日志参数示例
-Xloggc:/path/to/gc.log -XX:+PrintGCDetails -XX:+PrintGCDateStamps -XX:+UseGCLogFileRotation -XX:NumberOfGCLogFiles=5 -XX:GCLogFileSize=20M
```
*   `UseGCLogFileRotation`：启用日志滚动。
*   `NumberOfGCLogFiles=5`：保留5个日志文件。
*   `GCLogFileSize=20M`：每个日志文件最大20MB。
这样配置后，总共最多占用100MB磁盘空间，日志文件会自动滚动覆盖，便于管理和分析。面试中被问到如何设置GC日志时，这样回答能体现你的经验。

![](img/167cf299b53cd4fb028f74dca9b2765e_27.png)

**性能影响**：需要明确的是，像Arthas这类工具通过JVMTI接口挂载到目标JVM，**一定会对目标进程的性能产生轻微影响**。因此，它主要用于诊断和监控，不建议在生产环境长期开启。

## 总结

![](img/167cf299b53cd4fb028f74dca9b2765e_29.png)

![](img/167cf299b53cd4fb028f74dca9b2765e_31.png)

本节课中我们一起学习了JVM调优的实战利器——Arthas。我们从回顾基础命令开始，逐步深入，掌握了：
1.  使用 `dashboard` 和 `jvm` 进行全局监控。
2.  使用 `thread` 命令分析和定位线程问题。
3.  使用 `sc` 和 `sm` 命令查询加载的类和方法。
4.  使用 `trace` 和 `monitor` 对关键方法进行性能跟踪。
5.  使用 `heapdump` 生成堆转储文件，用于分析内存泄漏。
6.  了解了生产环境中配置GC日志的最佳实践。

![](img/167cf299b53cd4fb028f74dca9b2765e_33.png)

![](img/167cf299b53cd4fb028f74dca9b2765e_35.png)

通过本课的学习，你不仅能够使用工具发现JVM问题，更能理解其背后的原理，从而在面试和实际工作中，从容应对性能调优的挑战。记住，工具只是手段，对JVM运行机制的理解才是根本。