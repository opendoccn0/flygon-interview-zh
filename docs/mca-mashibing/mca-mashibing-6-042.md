# 042：JVM调优实战（下） 🚀

![](img/f3a5e17741a61e841eeefa7f6362ede5_0.png)

![](img/f3a5e17741a61e841eeefa7f6362ede5_2.png)

![](img/f3a5e17741a61e841eeefa7f6362ede5_4.png)

![](img/f3a5e17741a61e841eeefa7f6362ede5_6.png)

![](img/f3a5e17741a61e841eeefa7f6362ede5_7.png)

![](img/f3a5e17741a61e841eeefa7f6362ede5_9.png)

![](img/f3a5e17741a61e841eeefa7f6362ede5_11.png)

![](img/f3a5e17741a61e841eeefa7f6362ede5_13.png)

![](img/f3a5e17741a61e841eeefa7f6362ede5_15.png)

![](img/f3a5e17741a61e841eeefa7f6362ede5_17.png)

在本节课中，我们将学习JVM调优实战中的高级诊断工具和技巧，特别是如何使用`jmap`命令生成堆转储文件，以及如何利用强大的在线诊断工具Arthas进行问题定位和性能分析。

![](img/f3a5e17741a61e841eeefa7f6362ede5_19.png)

![](img/f3a5e17741a61e841eeefa7f6362ede5_21.png)

![](img/f3a5e17741a61e841eeefa7f6362ede5_23.png)

![](img/f3a5e17741a61e841eeefa7f6362ede5_25.png)

![](img/f3a5e17741a61e841eeefa7f6362ede5_27.png)

---

![](img/f3a5e17741a61e841eeefa7f6362ede5_29.png)

![](img/f3a5e17741a61e841eeefa7f6362ede5_31.png)

![](img/f3a5e17741a61e841eeefa7f6362ede5_33.png)

![](img/f3a5e17741a61e841eeefa7f6362ede5_35.png)

![](img/f3a5e17741a61e841eeefa7f6362ede5_37.png)

![](img/f3a5e17741a61e841eeefa7f6362ede5_39.png)

![](img/f3a5e17741a61e841eeefa7f6362ede5_41.png)

![](img/f3a5e17741a61e841eeefa7f6362ede5_43.png)

## 生成堆转储文件 🔍

![](img/f3a5e17741a61e841eeefa7f6362ede5_45.png)

![](img/f3a5e17741a61e841eeefa7f6362ede5_47.png)

![](img/f3a5e17741a61e841eeefa7f6362ede5_49.png)

![](img/f3a5e17741a61e841eeefa7f6362ede5_51.png)

上一节我们介绍了`jmap`命令的基本用法，本节中我们来看看它的第二个核心功能：生成堆转储文件。

![](img/f3a5e17741a61e841eeefa7f6362ede5_53.png)

![](img/f3a5e17741a61e841eeefa7f6362ede5_55.png)

![](img/f3a5e17741a61e841eeefa7f6362ede5_57.png)

![](img/f3a5e17741a61e841eeefa7f6362ede5_59.png)

`jmap`的第二个作用是生成堆内存的二进制转储文件，命令格式如下：

![](img/f3a5e17741a61e841eeefa7f6362ede5_61.png)

![](img/f3a5e17741a61e841eeefa7f6362ede5_63.png)

![](img/f3a5e17741a61e841eeefa7f6362ede5_65.png)

![](img/f3a5e17741a61e841eeefa7f6362ede5_67.png)

![](img/f3a5e17741a61e841eeefa7f6362ede5_69.png)

![](img/f3a5e17741a61e841eeefa7f6362ede5_71.png)

![](img/f3a5e17741a61e841eeefa7f6362ede5_73.png)

![](img/f3a5e17741a61e841eeefa7f6362ede5_75.png)

```bash
jmap -dump:format=b,file=文件名.hprof 进程ID
```

![](img/f3a5e17741a61e841eeefa7f6362ede5_77.png)

![](img/f3a5e17741a61e841eeefa7f6362ede5_79.png)

![](img/f3a5e17741a61e841eeefa7f6362ede5_81.png)

![](img/f3a5e17741a61e841eeefa7f6362ede5_83.png)

![](img/f3a5e17741a61e841eeefa7f6362ede5_85.png)

![](img/f3a5e17741a61e841eeefa7f6362ede5_87.png)

![](img/f3a5e17741a61e841eeefa7f6362ede5_89.png)

例如，执行以下命令：

![](img/f3a5e17741a61e841eeefa7f6362ede5_91.png)

![](img/f3a5e17741a61e841eeefa7f6362ede5_93.png)

![](img/f3a5e17741a61e841eeefa7f6362ede5_95.png)

![](img/f3a5e17741a61e841eeefa7f6362ede5_97.png)

![](img/f3a5e17741a61e841eeefa7f6362ede5_98.png)

![](img/f3a5e17741a61e841eeefa7f6362ede5_100.png)

![](img/f3a5e17741a61e841eeefa7f6362ede5_102.png)

![](img/f3a5e17741a61e841eeefa7f6362ede5_104.png)

```bash
jmap -dump:format=b,file=20200922.hprof 11988
```

![](img/f3a5e17741a61e841eeefa7f6362ede5_106.png)

![](img/f3a5e17741a61e841eeefa7f6362ede5_108.png)

![](img/f3a5e17741a61e841eeefa7f6362ede5_110.png)

![](img/f3a5e17741a61e841eeefa7f6362ede5_112.png)

![](img/f3a5e17741a61e841eeefa7f6362ede5_114.png)

![](img/f3a5e17741a61e841eeefa7f6362ede5_116.png)

这个命令会将JVM的整个堆内存导出为一个文件。这个文件包含了堆中所有对象的快照，可以用于后续的离线分析。

![](img/f3a5e17741a61e841eeefa7f6362ede5_118.png)

![](img/f3a5e17741a61e841eeefa7f6362ede5_120.png)

![](img/f3a5e17741a61e841eeefa7f6362ede5_122.png)

![](img/f3a5e17741a61e841eeefa7f6362ede5_124.png)

![](img/f3a5e17741a61e841eeefa7f6362ede5_126.png)

---

![](img/f3a5e17741a61e841eeefa7f6362ede5_128.png)

![](img/f3a5e17741a61e841eeefa7f6362ede5_130.png)

![](img/f3a5e17741a61e841eeefa7f6362ede5_132.png)

![](img/f3a5e17741a61e841eeefa7f6362ede5_134.png)

![](img/f3a5e17741a61e841eeefa7f6362ede5_136.png)

## 分析堆转储文件 📊

![](img/f3a5e17741a61e841eeefa7f6362ede5_138.png)

![](img/f3a5e17741a61e841eeefa7f6362ede5_140.png)

![](img/f3a5e17741a61e841eeefa7f6362ede5_142.png)

![](img/f3a5e17741a61e841eeefa7f6362ede5_144.png)

生成堆转储文件后，我们可以使用各种图形化工具对其进行分析。

![](img/f3a5e17741a61e841eeefa7f6362ede5_146.png)

![](img/f3a5e17741a61e841eeefa7f6362ede5_148.png)

![](img/f3a5e17741a61e841eeefa7f6362ede5_150.png)

![](img/f3a5e17741a61e841eeefa7f6362ede5_152.png)

![](img/f3a5e17741a61e841eeefa7f6362ede5_154.png)

![](img/f3a5e17741a61e841eeefa7f6362ede5_156.png)

![](img/f3a5e17741a61e841eeefa7f6362ede5_158.png)

以下是几种常用的分析工具：
*   **jvisualvm**：这是JDK自带的图形化工具。你可以通过“文件”->“装入”菜单，将生成的`.hprof`文件加载进来。然后，在“内存”->“抽样”视图中，可以直观地看到哪些类的对象占用了最多的内存。
*   **Eclipse MAT**：这是一个功能强大的内存分析器，可以深入分析内存泄漏和对象引用关系。
*   **其他第三方工具**：市面上还有许多其他优秀的分析工具可供选择。

![](img/f3a5e17741a61e841eeefa7f6362ede5_160.png)

![](img/f3a5e17741a61e841eeefa7f6362ede5_162.png)

![](img/f3a5e17741a61e841eeefa7f6362ede5_164.png)

![](img/f3a5e17741a61e841eeefa7f6362ede5_166.png)

使用这些工具，你可以快速定位到内存占用异常的对象，例如，可能会发现是某个`CatInfo`类的实例过多导致了内存问题。

![](img/f3a5e17741a61e841eeefa7f6362ede5_168.png)

![](img/f3a5e17741a61e841eeefa7f6362ede5_170.png)

![](img/f3a5e17741a61e841eeefa7f6362ede5_172.png)

---

![](img/f3a5e17741a61e841eeefa7f6362ede5_174.png)

![](img/f3a5e17741a61e841eeefa7f6362ede5_176.png)

![](img/f3a5e17741a61e841eeefa7f6362ede5_178.png)

![](img/f3a5e17741a61e841eeefa7f6362ede5_180.png)

![](img/f3a5e17741a61e841eeefa7f6362ede5_182.png)

![](img/f3a5e17741a61e841eeefa7f6362ede5_184.png)

## 生产环境调优策略 ⚙️

![](img/f3a5e17741a61e841eeefa7f6362ede5_186.png)

![](img/f3a5e17741a61e841eeefa7f6362ede5_188.png)

![](img/f3a5e17741a61e841eeefa7f6362ede5_190.png)

![](img/f3a5e17741a61e841eeefa7f6362ede5_192.png)

![](img/f3a5e17741a61e841eeefa7f6362ede5_194.png)

然而，在实际生产环境中，直接使用`jmap`命令导出堆转储文件存在风险。

![](img/f3a5e17741a61e841eeefa7f6362ede5_196.png)

![](img/f3a5e17741a61e841eeefa7f6362ede5_198.png)

直接执行`jmap -dump`命令可能会导致JVM进程暂停（STW），从而影响线上服务的可用性。因此，在生产环境中，我们通常采用以下策略：

![](img/f3a5e17741a61e841eeefa7f6362ede5_200.png)

![](img/f3a5e17741a61e841eeefa7f6362ede5_202.png)

![](img/f3a5e17741a61e841eeefa7f6362ede5_204.png)

![](img/f3a5e17741a61e841eeefa7f6362ede5_206.png)

1.  **设置JVM启动参数**：在应用启动时，添加参数 `-XX:+HeapDumpOnOutOfMemoryError`。这样，当应用发生内存溢出（OOM）时，JVM会自动生成堆转储文件，而不会影响正常服务。
2.  **在非生产环境分析**：尽量避免在生产服务器上直接进行分析操作。以下是几种可行的方案：
    *   **压测环境复现**：在独立的压测环境中模拟问题，然后使用工具进行分析。
    *   **从负载均衡摘机**：如果服务是多实例部署，可以将有问题的实例从负载均衡中摘除，然后在其上进行离线分析。
    *   **流量复制**：使用如`tcpdump`或`tcpcopy`等工具，将生产环境的真实流量复制一份到测试环境，在测试环境上进行分析和调优。

---

![](img/f3a5e17741a61e841eeefa7f6362ede5_208.png)

## 强大的在线诊断工具：Arthas 🛠️

除了传统的JDK命令，阿里开源的Arthas是一个功能强大且对生产环境友好的在线诊断工具。它不需要重启应用，对性能影响较小。

![](img/f3a5e17741a61e841eeefa7f6362ede5_210.png)

### 安装与连接

![](img/f3a5e17741a61e841eeefa7f6362ede5_212.png)

![](img/f3a5e17741a61e841eeefa7f6362ede5_213.png)

![](img/f3a5e17741a61e841eeefa7f6362ede5_215.png)

![](img/f3a5e17741a61e841eeefa7f6362ede5_217.png)

![](img/f3a5e17741a61e841eeefa7f6362ede5_219.png)

下载并解压Arthas后，进入其目录，执行以下命令启动并连接到目标Java进程：

![](img/f3a5e17741a61e841eeefa7f6362ede5_221.png)

```bash
java -jar arthas-boot.jar
```
启动后，Arthas会列出当前机器上的Java进程，输入序号即可附加。

![](img/f3a5e17741a61e841eeefa7f6362ede5_223.png)

### 核心命令介绍

![](img/f3a5e17741a61e841eeefa7f6362ede5_225.png)

成功连接后，你将进入Arthas的命令行界面。以下是几个最常用的命令：

![](img/f3a5e17741a61e841eeefa7f6362ede5_227.png)

![](img/f3a5e17741a61e841eeefa7f6362ede5_229.png)

![](img/f3a5e17741a61e841eeefa7f6362ede5_231.png)

![](img/f3a5e17741a61e841eeefa7f6362ede5_233.png)

![](img/f3a5e17741a61e841eeefa7f6362ede5_235.png)

![](img/f3a5e17741a61e841eeefa7f6362ede5_237.png)

![](img/f3a5e17741a61e841eeefa7f6362ede5_239.png)

*   **dashboard**：仪表盘命令。它综合了`top`、`top -Hp`和`jstat`等命令的信息，可以实时查看线程CPU占用、堆内存各区域使用情况等，非常直观。
*   **thread**：线程分析命令。
    *   输入`thread`可以列出所有线程及其状态。
    *   输入`thread -b`可以快速查找死锁（blocking thread）。
*   **jvm**：查看JVM信息命令。可以查看JVM的启动参数、使用的垃圾回收器等。
*   **jad**：反编译命令。例如，`jad com.example.YourClass` 可以**在线反编译**指定类的字节码为Java源代码。这在排查依赖版本错误或线上代码与预期不符时非常有用。
*   **redefine**：热更新类命令。这是一个“救命”功能。你可以修改本地Java文件，编译成`.class`文件后，通过`redefine /path/to/YourClass.class`命令**在线替换**JVM中已加载的类，而无需重启应用。适用于紧急修复线上小Bug。
*   **trace**：方法调用链路追踪命令。例如，`trace com.example.YourClass yourMethod` 可以追踪该方法的内部调用路径，并统计每一层的执行耗时，帮助快速定位性能瓶颈所在的方法。

![](img/f3a5e17741a61e841eeefa7f6362ede5_241.png)

![](img/f3a5e17741a61e841eeefa7f6362ede5_243.png)

![](img/f3a5e17741a61e841eeefa7f6362ede5_245.png)

![](img/f3a5e17741a61e841eeefa7f6362ede5_247.png)

![](img/f3a5e17741a61e841eeefa7f6362ede5_249.png)

![](img/f3a5e17741a61e841eeefa7f6362ede5_251.png)

![](img/f3a5e17741a61e841eeefa7f6362ede5_253.png)

![](img/f3a5e17741a61e841eeefa7f6362ede5_254.png)

---

![](img/f3a5e17741a61e841eeefa7f6362ede5_256.png)

![](img/f3a5e17741a61e841eeefa7f6362ede5_258.png)

![](img/f3a5e17741a61e841eeefa7f6362ede5_260.png)

![](img/f3a5e17741a61e841eeefa7f6362ede5_262.png)

![](img/f3a5e17741a61e841eeefa7f6362ede5_264.png)

本节课中我们一起学习了JVM调优的实战技巧。我们了解了如何安全地生成和分析堆转储文件，掌握了在生产环境中进行问题诊断的正确姿势，并深入体验了Arthas这款强大的在线诊断工具的核心功能。这些工具和策略的结合使用，能够帮助你在面对复杂的线上性能问题时，做到快速定位、安全分析和有效解决。