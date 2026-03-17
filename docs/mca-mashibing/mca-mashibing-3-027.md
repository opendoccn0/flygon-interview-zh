# 027：Volatile不能保证原子性 🔬

在本节课中，我们将要学习 `volatile` 关键字的一个重要特性：它虽然能保证线程可见性和禁止指令重排序，但**不能保证原子性**。我们将通过一个具体的代码示例来深入理解这一概念，并分析其背后的原因。

---

![](img/215a865940bea0ca4e11303484299f3c_1.png)

上一节我们介绍了 `volatile` 保证线程可见性的原理。本节中，我们来看看为什么 `volatile` 不能替代 `synchronized` 来保证操作的原子性。

请看以下程序：

![](img/215a865940bea0ca4e11303484299f3c_3.png)

```java
public class T {
    volatile int count = 0;
    void m() {
        for (int i = 0; i < 10000; i++) {
            count++;
        }
    }
    public static void main(String[] args) {
        T t = new T();
        List<Thread> threads = new ArrayList<>();
        for (int i = 0; i < 10; i++) {
            threads.add(new Thread(t::m));
        }
        threads.forEach(Thread::start);
        threads.forEach(thread -> {
            try {
                thread.join();
            } catch (InterruptedException e) {
                e.printStackTrace();
            }
        });
        System.out.println(t.count);
    }
}
```

![](img/215a865940bea0ca4e11303484299f3c_5.png)

![](img/215a865940bea0ca4e11303484299f3c_7.png)

在这个程序中，我们定义了一个 `volatile` 修饰的 `count` 变量。`m` 方法会循环 1 万次，执行 `count++` 操作。在 `main` 方法中，我们启动了 10 个线程，每个线程都执行 `m` 方法。理论上，最终 `count` 的值应该是 **10万**。

![](img/215a865940bea0ca4e11303484299f3c_9.png)

然而，实际运行多次，结果可能是不确定的，例如 78000、86000、65000 等，但**永远达不到 10万**。

![](img/215a865940bea0ca4e11303484299f3c_11.png)

---

![](img/215a865940bea0ca4e11303484299f3c_12.png)

## 原因分析

![](img/215a865940bea0ca4e11303484299f3c_14.png)

虽然 `volatile` 保证了 `count` 值的可见性（即一个线程修改后，其他线程能立即看到最新值），但问题出在 `count++` 这个操作本身。

`count++` 并非一个原子操作。在 Java 中，它至少会被分解为三条指令：
1.  读取当前 `count` 的值。
2.  将值加 1。
3.  将新值写回 `count`。

以下是可能发生的一种情况：
1.  线程 A 读取 `count` 值为 0。
2.  线程 B 也读取 `count` 值为 0（因为线程 A 还未写回）。
3.  线程 A 执行加 1 并写回，`count` 变为 1。
4.  线程 B 执行加 1 并写回，`count` 仍然变为 1（而不是 2）。

![](img/215a865940bea0ca4e11303484299f3c_16.png)

在这个过程中，两个线程都基于旧值 0 进行了加 1 操作，导致最终结果少加了一次。`volatile` 的可见性保证了线程 B 在写回前能读到线程 A 写回后的值 1，但线程 B 的**读取操作发生在写回之前**，它拿到的依然是旧值 0。

---

![](img/215a865940bea0ca4e11303484299f3c_18.png)

## 核心结论

以下是关于 `volatile` 与原子性的关键点总结：

![](img/215a865940bea0ca4e11303484299f3c_20.png)

![](img/215a865940bea0ca4e11303484299f3c_22.png)

*   `volatile` 关键字能保证**线程可见性**和**禁止指令重排序**。
*   `volatile` **不能保证复合操作（如 `count++`）的原子性**。
*   像 `count++` 这样的“读-改-写”操作，在多线程环境下必须使用 `synchronized` 或 `java.util.concurrent.atomic` 包下的原子类（如 `AtomicInteger`）来保证其原子性。
*   因此，`volatile` **不能替代** `synchronized`。

---

![](img/215a865940bea0ca4e11303484299f3c_24.png)

本节课中我们一起学习了 `volatile` 关键字的局限性。我们通过一个具体的例子，分析了即使变量被 `volatile` 修饰，像自增这样的复合操作在多线程环境下依然会导致数据不一致的问题。关键在于理解：**可见性不等于原子性**。在需要保证原子性的场景下，必须选择正确的同步工具。