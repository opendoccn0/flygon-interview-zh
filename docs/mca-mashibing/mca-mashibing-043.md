# 043：对象头的三大作用你了解吗？ 🧠

![](img/321bb662c237661c1638faecc4d48a14_1.png)

在本节课中，我们将深入探讨Java对象在HotSpot虚拟机内存中的具体布局。你将了解到一个看似简单的`new Object()`在内存中究竟由哪几部分构成，以及每一部分的核心作用。这对于理解JVM底层机制、性能优化以及应对高级面试题至关重要。

## 对象由哪几部分构成？ 🧩

![](img/321bb662c237661c1638faecc4d48a14_3.png)

![](img/321bb662c237661c1638faecc4d48a14_5.png)

上一节我们提到了对象在内存中占据空间，本节中我们来看看这个空间内部的具体结构。

![](img/321bb662c237661c1638faecc4d48a14_7.png)

在HotSpot虚拟机中，一个普通的Java对象在内存中由四部分构成。

![](img/321bb662c237661c1638faecc4d48a14_9.png)

以下是这四部分的名称与简要说明：

![](img/321bb662c237661c1638faecc4d48a14_11.png)

1.  **Mark Word**：标记字，占8个字节。
2.  **Class Pointer**：类型指针，指向对象所属的Class，通常占4个字节。
3.  **Instance Data**：实例数据，用于存储对象的成员变量，大小不固定。
4.  **Padding**：对齐填充，确保对象总大小为8字节的整数倍。

![](img/321bb662c237661c1638faecc4d48a14_13.png)

为了更直观地理解，我们可以借助`JOL`（Java Object Layout）工具来查看一个对象真实的内存布局。

![](img/321bb662c237661c1638faecc4d48a14_15.png)

以下是使用JOL查看对象布局的示例代码：

```java
import org.openjdk.jol.info.ClassLayout;

![](img/321bb662c237661c1638faecc4d48a14_17.png)

![](img/321bb662c237661c1638faecc4d48a14_19.png)

public class T {
    public static void main(String[] args) {
        T t = new T();
        // 解析对象t的内存布局并打印
        System.out.println(ClassLayout.parseInstance(t).toPrintable());
    }
}
```

![](img/321bb662c237661c1638faecc4d48a14_21.png)

运行上述代码，你将看到类似以下的输出，它清晰地展示了对象`t`在内存中的字节构成：

```
T object internals:
OFF  SZ   TYPE DESCRIPTION               VALUE
  0   8        (object header: mark)     0x0000000000000001 (non-biasable; age: 0)
  8   4        (object header: class)    0xf800c143
 12   4        (alignment/padding gap)   
Instance size: 16 bytes
```

![](img/321bb662c237661c1638faecc4d48a14_23.png)

*   **0-7字节**：是`Mark Word`。
*   **8-11字节**：是`Class Pointer`，指向`T.class`。
*   **12-15字节**：由于前12字节（8+4）不能被8整除，因此需要`Padding` 4个字节进行对齐。
*   因为对象`T`没有成员变量，所以`Instance Data`部分大小为0。
*   最终，这个空对象的总大小为 **16字节**。

## 如何计算对象的大小？ 📏

理解了对象的基本构成后，本节我们来看看如何具体计算一个对象占用的内存大小。核心原则是：**对象头固定 + 实例数据 + 对齐填充**。

对象头（`Mark Word` + `Class Pointer`）在64位系统且开启指针压缩（默认）时，通常为 **12字节**。实例数据的大小取决于你定义的成员变量。最后，总大小需要通过填充调整为8字节的倍数。

让我们通过几个例子来练习：

**例1：包含一个`int`成员变量的对象**
```java
class T {
    int a;
}
```
*   计算：12字节（对象头） + 4字节（`int a`） = 16字节。
*   16已经是8的倍数，无需填充。总大小：**16字节**。

**例2：包含多种成员变量的对象**
```java
class T {
    int a;
    long b;
    boolean c;
    String d = “hello”;
}
```
*   计算：12字节（对象头） + 4字节（`int`） + 8字节（`long`） + 1字节（`boolean`） + 4字节（`String`引用） = 29字节。
*   29不是8的倍数，需要填充到32字节（29 + 3）。总大小：**32字节**。

![](img/321bb662c237661c1638faecc4d48a14_25.png)

![](img/321bb662c237661c1638faecc4d48a14_27.png)

**关于方法的存放位置**：对象内部并不存储方法代码。方法代码存在于Class文件中。当调用`t.method()`时，JVM通过对象的`Class Pointer`找到对应的Class信息，定位方法字节码，并将当前对象（`this`指针）作为参数传入执行。

## Mark Word的三大核心作用 ⚙️

对象头的第一部分`Mark Word`是真正的精华所在，它记录了对象运行时的多种关键状态信息。本节我们将详细拆解它的三大核心作用。

`Mark Word`的8个字节（64位）就像一个多功能的数据区，根据对象的状态，不同位被用来表示不同的含义。其主要作用包括：

以下是`Mark Word`负责记录的三大类信息：

1.  **锁状态信息**：这是`Mark Word`最为人熟知的作用。它用于存储与同步相关的信息，如：
    *   是否被锁定（轻量级锁、重量级锁）。
    *   偏向锁的线程ID、偏向时间戳。
    *   锁的标志位（`lock: 2-bit`）。
    *   这直接关系到`synchronized`关键字的底层实现效率。

2.  **垃圾回收信息**：`Mark Word`记录了对象存活相关的数据，辅助垃圾收集器工作。
    *   对象的**分代年龄**（`age: 4-bit`）。对象在Survivor区每熬过一次Minor GC，年龄就加1，超过阈值（默认15）则移入老年代。
    *   **哈希码**（`identity_hashcode: 31-bit`）：当调用`Object.hashCode()`方法后，计算结果会缓存在这里。

3.  **对象身份信息**：除了哈希码，还可能包含一些其他系统所需的信息。

由于空间有限，这些信息是**复用**存储空间的。例如，当一个对象未计算过哈希码且未被锁定时，这些位可能用于存储哈希码；当对象被锁定时，则覆盖部分位来存储锁指针。

## 总结 📚

本节课中我们一起深入学习了Java对象的内存布局。我们首先剖析了一个对象在HotSpot虚拟机中由**Mark Word、Class Pointer、Instance Data和Padding**四部分构成。接着，我们掌握了根据成员变量计算对象大小的方法。最后，我们重点解密了**Mark Word**的三大核心作用：**记录锁状态、存储GC信息（如分代年龄和哈希码）以及保存对象身份信息**。

![](img/321bb662c237661c1638faecc4d48a14_29.png)

理解这些内容，不仅能让你对“对象”有更深层次的认识，更是你理解JVM锁优化（如偏向锁、轻量级锁）、垃圾回收机制以及进行高性能调优的坚实基础。这也是迈向高级Java开发的必备知识。