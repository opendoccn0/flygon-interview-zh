# 043：Volatile不能保证原子性 🔬

在本节课中，我们将要学习 `volatile` 关键字的一个重要特性：它虽然能保证线程的可见性和禁止指令重排序，但**不能保证原子性**。我们将通过一个具体的代码示例来深入理解这一概念，并明确 `volatile` 与 `synchronized` 的区别。

## 概述 📋

上一节我们介绍了 `volatile` 如何保证线程可见性。本节中我们来看看 `volatile` 的局限性，即它无法保证操作的原子性。理解这一点对于正确使用并发工具至关重要。

![](img/03188fc387f674f2ed3e867acaedde43_1.png)

## 核心概念与示例代码

首先，我们来看一个演示程序。该程序旨在测试 `volatile` 关键字在多线程累加场景下的表现。

![](img/03188fc387f674f2ed3e867acaedde43_3.png)

```java
public class VolatileAtomicityDemo {
    volatile int count = 0; // 使用volatile修饰共享变量

    void m() {
        for (int i = 0; i < 10000; i++) {
            count++; // 非原子操作
        }
    }

    public static void main(String[] args) {
        VolatileAtomicityDemo demo = new VolatileAtomicityDemo();
        List<Thread> threads = new ArrayList<>();

        // 创建10个线程
        for (int i = 0; i < 10; i++) {
            threads.add(new Thread(demo::m));
        }

        // 启动所有线程
        threads.forEach(Thread::start);

        // 等待所有线程执行完毕
        threads.forEach(t -> {
            try {
                t.join();
            } catch (InterruptedException e) {
                e.printStackTrace();
            }
        });

        // 输出最终结果
        System.out.println(demo.count);
    }
}
```

![](img/03188fc387f674f2ed3e867acaedde43_5.png)

![](img/03188fc387f674f2ed3e867acaedde43_7.png)

## 问题分析：为什么结果不是10万？ 🤔

![](img/03188fc387f674f2ed3e867acaedde43_8.png)

运行上述程序，最终输出的 `count` 值往往小于预期的 100,000（10个线程 * 每个线程累加10,000次）。即使 `count` 变量被 `volatile` 修饰，结果依然如此。

![](img/03188fc387f674f2ed3e867acaedde43_10.png)

![](img/03188fc387f674f2ed3e867acaedde43_12.png)

以下是导致此问题的原因分析：

`volatile` 关键字确实保证了 `count` 变量的可见性。当一个线程修改了 `count` 的值，新值会立即被写回主内存，并使其他线程的工作内存中的缓存失效，从而强制它们从主内存重新读取最新值。

![](img/03188fc387f674f2ed3e867acaedde43_14.png)

然而，问题出在 `count++` 这个操作本身。它并非一个原子操作。在Java中，`count++` 实际上会被编译为多条字节码指令，其执行过程至少包含以下三步：
1.  读取当前 `count` 的值。
2.  将值加1。
3.  将新值写回 `count`。

## 并发执行场景模拟

假设两个线程（Thread-A和Thread-B）几乎同时执行 `count++`，初始 `count` 为0：

![](img/03188fc387f674f2ed3e867acaedde43_16.png)

1.  **Thread-A** 读取 `count` (值为0)。
2.  **Thread-B** 也读取 `count` (值仍为0，因为Thread-A还未写回)。
3.  **Thread-A** 执行加1操作，将结果1写回主内存。由于 `volatile` 的可见性，**Thread-B** 工作内存中的 `count` 缓存会失效。
4.  **Thread-B** 需要重新读取 `count`。**但是**，在它重新读取之前，它已经基于旧值0完成了加1操作（步骤2），得到了结果1。
5.  **Thread-B** 将结果1写回主内存。

最终，`count` 的结果是1，但两个线程各执行了一次 `count++`，理论上结果应为2。这就造成了数据丢失，即**少加了一次**。

## 关键结论 💡

![](img/03188fc387f674f2ed3e867acaedde43_18.png)

因此，我们可以得出明确结论：
*   `volatile` **能保证可见性**：一个线程的修改能立刻被其他线程看到。
*   `volatile` **不能保证原子性**：复合操作（如 `count++`）在并发环境下依然会被打断，导致最终结果不符合预期。

![](img/03188fc387f674f2ed3e867acaedde43_20.png)

这意味着 `volatile` **不能替代** `synchronized` 或 `Lock` 等真正的锁机制来保证复合操作的线程安全。`synchronized` 通过互斥锁，能确保其代码块内的所有操作作为一个不可分割的整体（原子操作）执行。

![](img/03188fc387f674f2ed3e867acaedde43_22.png)

## 总结 🎯

![](img/03188fc387f674f2ed3e867acaedde43_24.png)

本节课中我们一起学习了 `volatile` 关键字的一个重要限制。我们通过代码演示和步骤分解，清晰地看到 `volatile` 虽然解决了可见性问题，但无法解决由非原子操作引发的并发冲突。在需要保证“读-改-写”这类复合操作原子性的场景下，必须使用 `synchronized` 或 `java.util.concurrent.atomic` 包下的原子类（如 `AtomicInteger`）来实现正确的线程同步。