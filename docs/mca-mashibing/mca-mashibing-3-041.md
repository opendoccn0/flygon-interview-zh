# 041：Exchanger 🔄

![](img/b5cd94a86d62a40175750ddebb8440bb_0.png)

![](img/b5cd94a86d62a40175750ddebb8440bb_2.png)

在本节课中，我们将要学习 `Exchanger`（交换器），它是 Java 并发工具包中用于两个线程之间交换数据的一种同步工具。我们将通过一个简单的例子来理解它的工作原理和使用方式。

## 概述

![](img/b5cd94a86d62a40175750ddebb8440bb_4.png)

`Exchanger` 是一个用于两个线程之间交换数据的同步点。每个线程在到达交换点（即调用 `exchange` 方法）时，会阻塞等待另一个线程也到达此点。当两个线程都到达后，它们会互相交换各自持有的数据，然后继续执行后续操作。它主要用于线程间的配对和通信。

![](img/b5cd94a86d62a40175750ddebb8440bb_6.png)

上一节我们介绍了其他线程同步工具，本节中我们来看看专门用于两两交换数据的 `Exchanger`。

![](img/b5cd94a86d62a40175750ddebb8440bb_8.png)

![](img/b5cd94a86d62a40175750ddebb8440bb_10.png)

## Exchanger 的工作原理

![](img/b5cd94a86d62a40175750ddebb8440bb_12.png)

为了更好地理解，我们可以将 `Exchanger` 想象成一个容器，它有两个位置，分别对应两个线程要交换的数据。

![](img/b5cd94a86d62a40175750ddebb8440bb_14.png)

以下是 `Exchanger` 工作流程的核心步骤：

![](img/b5cd94a86d62a40175750ddebb8440bb_16.png)

![](img/b5cd94a86d62a40175750ddebb8440bb_18.png)

1.  线程 A 调用 `exchanger.exchange(valueA)` 方法，将自己的数据 `valueA` 放入交换器，然后线程 A 被阻塞。
2.  线程 B 调用 `exchanger.exchange(valueB)` 方法，将自己的数据 `valueB` 放入交换器。
3.  此时，两个线程都已到达交换点，`Exchanger` 会执行交换操作：线程 A 收到 `valueB`，线程 B 收到 `valueA`。
4.  交换完成后，两个线程同时被唤醒，并携带对方的数据继续执行。

![](img/b5cd94a86d62a40175750ddebb8440bb_20.png)

这个过程可以用一个简单的公式来描述交换的本质：
```
线程A数据 (valueA) <--> 线程B数据 (valueB)
```

![](img/b5cd94a86d62a40175750ddebb8440bb_22.png)

## 代码示例与分析

让我们通过一个具体的代码示例来观察 `Exchanger` 的行为。

![](img/b5cd94a86d62a40175750ddebb8440bb_24.png)

![](img/b5cd94a86d62a40175750ddebb8440bb_26.png)

```java
import java.util.concurrent.Exchanger;

public class ExchangerDemo {
    static Exchanger<String> exchanger = new Exchanger<>();

    public static void main(String[] args) {
        new Thread(() -> {
            String s = "T1"; // 线程T1的初始数据
            try {
                s = exchanger.exchange(s); // 交换点
                System.out.println(Thread.currentThread().getName() + " 交换后: " + s);
            } catch (InterruptedException e) {
                e.printStackTrace();
            }
        }, "线程T1").start();

        new Thread(() -> {
            String s = "T2"; // 线程T2的初始数据
            try {
                s = exchanger.exchange(s); // 交换点
                System.out.println(Thread.currentThread().getName() + " 交换后: " + s);
            } catch (InterruptedException e) {
                e.printStackTrace();
            }
        }, "线程T2").start();
    }
}
```

运行上述代码，输出结果将是：
```
线程T1 交换后: T2
线程T2 交换后: T1
```

可以看到，线程 T1 和线程 T2 成功交换了各自持有的字符串数据。

## 关键特性与注意事项

理解了基本用法后，我们来看看使用 `Exchanger` 时需要注意的几个关键点。

以下是关于 `Exchanger` 的一些重要特性：

*   **配对使用**：`Exchanger` 严格设计用于两个线程之间的数据交换。如果只有一个线程调用 `exchange()` 方法，它会无限期阻塞，直到另一个配对的线程也调用此方法。
*   **阻塞方法**：`exchange(V x)` 方法是一个阻塞调用。线程会在此处等待，直到与另一个线程成功交换数据。
*   **不支持多线程交换**：`Exchanger` 的核心机制是两两配对。对于三个或更多线程需要交换数据的场景，`Exchanger` 本身无法直接支持。开发者需要自行设计更复杂的同步逻辑（例如，通过多个 `Exchanger` 或其它同步机制组合）来实现多线程间的数据流转规则。

## 总结

本节课中我们一起学习了 `Exchanger` 交换器。我们了解到它是一个用于两个线程间进行数据交换的同步工具，其 `exchange()` 方法是阻塞的，必须成对出现才能完成交换。它简化了特定场景下线程间的通信，但仅限于两个线程的配对操作。对于更复杂的多线程数据交换需求，需要结合其他并发工具进行设计。