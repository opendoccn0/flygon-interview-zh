# JVM调优实战：P15：用jmap导出内存转储文件 📂

![](img/171aa58ce67caaadb37bbd9fecf0fd52_1.png)

![](img/171aa58ce67caaadb37bbd9fecf0fd52_3.png)

![](img/171aa58ce67caaadb37bbd9fecf0fd52_5.png)

![](img/171aa58ce67caaadb37bbd9fecf0fd52_6.png)

![](img/171aa58ce67caaadb37bbd9fecf0fd52_8.png)

![](img/171aa58ce67caaadb37bbd9fecf0fd52_10.png)

![](img/171aa58ce67caaadb37bbd9fecf0fd52_12.png)

在本节课中，我们将学习如何在工业环境中使用先进的工具进行JVM问题排查。我们将重点介绍一系列命令行工具，特别是`jmap`命令，并引入阿里开源的`Arthas`工具，以更高效地定位内存泄漏、CPU飙高等问题。

![](img/171aa58ce67caaadb37bbd9fecf0fd52_14.png)

![](img/171aa58ce67caaadb37bbd9fecf0fd52_16.png)

![](img/171aa58ce67caaadb37bbd9fecf0fd52_17.png)

---

![](img/171aa58ce67caaadb37bbd9fecf0fd52_19.png)

## 命令行工具概览 🔧

![](img/171aa58ce67caaadb37bbd9fecf0fd52_21.png)

![](img/171aa58ce67caaadb37bbd9fecf0fd52_23.png)

上一节我们介绍了JVM的基础监控概念，本节中我们来看看几个核心的命令行工具。这些工具是排查线上问题的基石。

![](img/171aa58ce67caaadb37bbd9fecf0fd52_25.png)

![](img/171aa58ce67caaadb37bbd9fecf0fd52_27.png)

![](img/171aa58ce67caaadb37bbd9fecf0fd52_29.png)

![](img/171aa58ce67caaadb37bbd9fecf0fd52_31.png)

以下是几个关键的JDK自带命令：

![](img/171aa58ce67caaadb37bbd9fecf0fd52_33.png)

![](img/171aa58ce67caaadb37bbd9fecf0fd52_35.png)

![](img/171aa58ce67caaadb37bbd9fecf0fd52_37.png)

*   **`jps`**：列出当前系统中所有的Java进程及其进程ID。
*   **`jinfo`**：查看和调整JVM的配置参数。
*   **`jstack`**：导出Java进程的线程堆栈信息。
*   **`jmap`**：生成Java堆的内存转储文件（Heap Dump），用于分析内存使用情况。
*   **`jstat`**：监控JVM的垃圾回收和内存统计信息（本教程略过，因其数据可读性较差）。

![](img/171aa58ce67caaadb37bbd9fecf0fd52_39.png)

## 深入 `jstack` 命令 🧵

![](img/171aa58ce67caaadb37bbd9fecf0fd52_41.png)

![](img/171aa58ce67caaadb37bbd9fecf0fd52_43.png)

`jstack` 是一个非常有用的命令，它可以列出Java进程中所有线程的详细信息。

执行命令 `jstack <pid>` 可以查看指定进程的线程快照。输出内容非常长，通常会通过管道配合 `more` 命令分页查看，例如：
```bash
jstack 1958 | more
```
这个命令会列出当前进程中的所有线程，包括：
*   线程名称
*   线程ID
*   线程优先级
*   线程状态（如 `RUNNABLE`, `WAITING`, `TIMED_WAITING`, `BLOCKED`）
*   线程的调用栈（Stack Trace），即方法调用链

![](img/171aa58ce67caaadb37bbd9fecf0fd52_45.png)

![](img/171aa58ce67caaadb37bbd9fecf0fd52_47.png)

例如，一个处于 `TIMED_WAITING` 状态的线程，其调用栈末端可能显示为 `sun.misc.Unsafe.park(Native Method)`，这表明该线程正在等待一把锁（Lock）。

`jstack` 命令主要有两个作用：
1.  **排查死锁**：通过分析线程状态和持有的锁，可以定位死锁问题。
2.  **定位高CPU线程**：结合其他命令（如`top`），可以找出消耗CPU过高的线程，并查看其执行栈。

## 图形化工具与生产环境考量 🖥️

除了命令行，JDK也提供了图形化工具，如 `jconsole` 和 `jvisualvm`。它们界面友好，能直观展示进程状态、内存、线程等信息，甚至支持远程连接。

然而，在生产环境中直接使用图形化工具通常不被推荐，原因如下：
*   **服务器环境限制**：生产服务器通常是Linux系统，且为了安全和性能，不会安装图形界面。
*   **权限与安全**：为图形化工具开放远程连接端口可能带来安全风险，在严格管控的环境中不被允许。

![](img/171aa58ce67caaadb37bbd9fecf0fd52_49.png)

在面试中，如果被问及排查方法，应优先提及命令行工具。若需提及图形化工具，可以这样表述以体现专业性：
*   **预案与熔断**：在集群环境中，可以熔断（隔离）一台问题机器，在其上进行分析，不影响整体服务。
*   **流量复制**：通过TCP复制将生产流量导入到独立的调试服务器进行分析。
*   **压测阶段**：在系统上线前的压力测试阶段使用图形化工具进行深度分析。

## 强大的阿里开源工具：Arthas ⚡

![](img/171aa58ce67caaadb37bbd9fecf0fd52_51.png)

![](img/171aa58ce67caaadb37bbd9fecf0fd52_53.png)

![](img/171aa58ce67caaadb37bbd9fecf0fd52_55.png)

![](img/171aa58ce67caaadb37bbd9fecf0fd52_57.png)

![](img/171aa58ce67caaadb37bbd9fecf0fd52_59.png)

`Arthas` 是一款基于命令行的Java诊断工具，功能强大，在生产环境中被广泛使用。它下载解压后即可使用，通过 `java -jar arthas-boot.jar` 启动，然后选择要诊断的Java进程ID进行附着（Attach）。

![](img/171aa58ce67caaadb37bbd9fecf0fd52_61.png)

![](img/171aa58ce67caaadb37bbd9fecf0fd52_63.png)

以下是 `Arthas` 的几个核心命令：

**`dashboard`**：系统仪表板
这个命令提供一个实时的系统概览界面。
```bash
dashboard
```
它会动态显示：
*   **线程列表**：显示所有线程的ID、名称、组、状态和CPU使用率。这是定位**CPU飙高**问题的第一入口，可以快速识别是业务线程还是GC线程在消耗资源。
*   **内存信息**：显示堆内存（Heap）和各分区（Eden, Survivor, Old）的使用情况、非堆内存、直接内存等。可以直观观察内存是否持续增长。
*   **系统信息**：JVM版本、主机信息等。

**`jvm`**：JVM信息
此命令等同于 `jinfo`，用于查看详细的JVM信息。
```bash
jvm
```
特别地，它可以明确告诉你当前JVM使用的**垃圾回收器**类型，例如 `G1 Young Generation` 和 `MarkSweepCompact`（指Serial Old）。

![](img/171aa58ce67caaadb37bbd9fecf0fd52_65.png)

![](img/171aa58ce67caaadb37bbd9fecf0fd52_67.png)

**`thread`**：线程分析
此命令是增强版的 `jstack`。
*   `thread`：列出所有线程，比`jstack`格式更清晰。
*   `thread <id>`：查看指定线程的详细堆栈信息。
*   `thread -b`：**一键检测死锁**。此参数会直接找出导致最多线程阻塞的那个线程（锁持有者），极大简化了死锁排查流程。

![](img/171aa58ce67caaadb37bbd9fecf0fd52_69.png)

![](img/171aa58ce67caaadb37bbd9fecf0fd52_71.png)

![](img/171aa58ce67caaadb37bbd9fecf0fd52_73.png)

## 定位内存问题与 `jmap` 命令 🗺️

![](img/171aa58ce67caaadb37bbd9fecf0fd52_75.png)

![](img/171aa58ce67caaadb37bbd9fecf0fd52_77.png)

![](img/171aa58ce67caaadb37bbd9fecf0fd52_79.png)

![](img/171aa58ce67caaadb37bbd9fecf0fd52_81.png)

回到我们的核心问题：如何定位**内存不断增长**和**频繁Full GC（FGC）**。

![](img/171aa58ce67caaadb37bbd9fecf0fd52_83.png)

![](img/171aa58ce67caaadb37bbd9fecf0fd52_85.png)

![](img/171aa58ce67caaadb37bbd9fecf0fd52_87.png)

![](img/171aa58ce67caaadb37bbd9fecf0fd52_89.png)

通过 `dashboard` 或系统命令 `top` 观察，如果发现内存使用率持续上升（例如从22%增长到58%），且每次GC回收的内存很少，说明存在**内存泄漏**——有对象在持续创建且无法被回收。

![](img/171aa58ce67caaadb37bbd9fecf0fd52_91.png)

此时，我们需要知道是哪些对象占用了大量内存。这就需要用到 `jmap` 命令来导出堆内存的快照（Heap Dump）。

![](img/171aa58ce67caaadb37bbd9fecf0fd52_93.png)

![](img/171aa58ce67caaadb37bbd9fecf0fd52_95.png)

`jmap` 的基本用法如下：
```bash
jmap -dump:format=b,file=<filename.hprof> <pid>
```
*   `-dump:format=b`：指定导出格式为二进制。
*   `file=<filename.hprof>`：指定导出的文件路径和名称。
*   `<pid>`：目标Java进程的ID。

![](img/171aa58ce67caaadb37bbd9fecf0fd52_97.png)

![](img/171aa58ce67caaadb37bbd9fecf0fd52_99.png)

![](img/171aa58ce67caaadb37bbd9fecf0fd52_100.png)

![](img/171aa58ce67caaadb37bbd9fecf0fd52_101.png)

![](img/171aa58ce67caaadb37bbd9fecf0fd52_103.png)

导出的 `.hprof` 文件可以使用专业的分析工具（如 Eclipse MAT, JProfiler）进行离线分析，查看对象数量、引用关系，从而精确定位内存泄漏的根源。

![](img/171aa58ce67caaadb37bbd9fecf0fd52_105.png)

![](img/171aa58ce67caaadb37bbd9fecf0fd52_107.png)

![](img/171aa58ce67caaadb37bbd9fecf0fd52_108.png)

![](img/171aa58ce67caaadb37bbd9fecf0fd52_110.png)

---

## 总结 📝

![](img/171aa58ce67caaadb37bbd9fecf0fd52_112.png)

![](img/171aa58ce67caaadb37bbd9fecf0fd52_113.png)

![](img/171aa58ce67caaadb37bbd9fecf0fd52_115.png)

本节课我们一起学习了JVM问题排查的实战工具链：

![](img/171aa58ce67caaadb37bbd9fecf0fd52_117.png)

![](img/171aa58ce67caaadb37bbd9fecf0fd52_119.png)

![](img/171aa58ce67caaadb37bbd9fecf0fd52_120.png)

![](img/171aa58ce67caaadb37bbd9fecf0fd52_121.png)

![](img/171aa58ce67caaadb37bbd9fecf0fd52_123.png)

1.  掌握了基础命令行工具：`jps`, `jinfo`, `jstack`, `jmap`。
2.  理解了图形化工具的适用场景及其在生产环境中的局限性。
3.  重点学习了阿里开源诊断神器 **`Arthas`** 的常用命令：`dashboard`（监控概览与CPU定位）、`jvm`（信息查看）、`thread`（线程与死锁分析）。
4.  明确了内存泄漏和频繁FGC的排查思路，并学会了使用 **`jmap`** 命令导出内存转储文件，为后续的深度内存分析打下基础。

![](img/171aa58ce67caaadb37bbd9fecf0fd52_125.png)

![](img/171aa58ce67caaadb37bbd9fecf0fd52_126.png)

![](img/171aa58ce67caaadb37bbd9fecf0fd52_128.png)

记住，命令行工具是生产环境排查的利器，结合像`Arthas`这样的现代化工具，可以极大地提升问题定位的效率。