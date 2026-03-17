# Java面试精讲：P19：对象头详解 🧠

![](img/08eaedf45e493faef94a0904102acdd4_0.png)

![](img/08eaedf45e493faef94a0904102acdd4_2.png)

在本节课中，我们将要学习Java对象在内存中的一个核心组成部分——对象头。对象头是理解Java内存模型、并发编程和垃圾回收机制的基础。我们将详细拆解对象头的具体构成，并通过简单的演示帮助你直观理解其内部信息。

![](img/08eaedf45e493faef94a0904102acdd4_4.png)

![](img/08eaedf45e493faef94a0904102acdd4_6.png)

## 对象头的构成

对象头主要包括两部分：**Mark Word** 和 **Class Pointer**。

上一节我们介绍了对象头的整体概念，本节中我们来看看这两部分的具体含义。

![](img/08eaedf45e493faef94a0904102acdd4_8.png)

![](img/08eaedf45e493faef94a0904102acdd4_10.png)

**Class Pointer** 相对简单。它是指向该对象所属类的指针。例如，你创建了一个 `String` 对象，那么它的 Class Pointer 就指向 `String` 类。

**Mark Word** 是面试中的重点和难点。它记录了对象在运行时的多种状态信息。

## Mark Word 详解

Mark Word 内部结构较为复杂，但我们可以将其承载的信息归纳为三类。

以下是Mark Word包含的三种核心信息：

1.  **锁信息**：记录对象当前的锁状态。例如，对象处于无锁、偏向锁、轻量级锁（自旋锁）还是重量级锁状态。
2.  **GC信息**：在垃圾回收过程中，JVM使用“三色标记算法”来追踪对象。Mark Word 会记录对象当前处于白色、灰色还是黑色状态。
3.  **哈希码**：对象的 `hashCode()`。一旦计算过一次，其值就会存储在 Mark Word 中，后续调用可直接获取，无需重复计算。

为了让你更直观地理解，我们通过一个简单的代码示例来观察 Mark Word 的变化。

```java
public class ObjectHeaderDemo {
    public static void main(String[] args) {
        Object obj = new Object();

        // 1. 查看新创建对象的Mark Word (假设通过工具打印)
        printMarkWord(obj, "初始状态");

        // 2. 调用hashCode后，查看Mark Word
        int hashCode = obj.hashCode();
        printMarkWord(obj, "调用hashCode后");

        // 3. 对对象加锁后，查看Mark Word
        synchronized (obj) {
            printMarkWord(obj, "加锁状态");
        }

        // 4. 锁释放后，查看Mark Word
        printMarkWord(obj, "锁释放后");
    }

    // 此方法为示意，实际需要借助JOL等工具查看对象内存布局
    static void printMarkWord(Object o, String state) {
        System.out.println(state + "的Mark Word信息...");
    }
}
```

![](img/08eaedf45e493faef94a0904102acdd4_12.png)

通过上述演示，我们可以观察到：

![](img/08eaedf45e493faef94a0904102acdd4_14.png)

*   新创建的对象，其 Mark Word 处于一个初始状态。
*   调用 `hashCode()` 方法后，计算出的哈希值会被记录在 Mark Word 中。
*   当对象被用作 `synchronized` 锁时，Mark Word 会更新以反映锁状态（如指向锁记录的指针、锁标志位等）。
*   锁释放后，Mark Word 可能会恢复原状（取决于锁升级策略）。

因此，Mark Word 是对象运行时状态的“记录员”，动态地保存着锁、GC和哈希码等关键信息。

![](img/08eaedf45e493faef94a0904102acdd4_16.png)

![](img/08eaedf45e493faef94a0904102acdd4_18.png)

## 总结

![](img/08eaedf45e493faef94a0904102acdd4_20.png)

本节课中我们一起学习了Java对象头的具体构成。我们了解到，对象头由 **Mark Word** 和 **Class Pointer** 两部分组成。Class Pointer 用于定位对象的类元数据。而 Mark Word 则是一个动态区域，主要记录了对象的**锁状态信息**、**垃圾回收状态信息**以及**哈希码**。理解对象头是深入掌握Java并发、内存管理和JVM底层机制的重要一步。