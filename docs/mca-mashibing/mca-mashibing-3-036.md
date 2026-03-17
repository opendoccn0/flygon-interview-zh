# 036：CountDownLatch 🚪

在本节课中，我们将要学习 Java 并发编程中的一个重要工具——`CountDownLatch`。我们将了解它的基本概念、工作原理以及典型的使用场景，并通过简单的示例帮助你理解其用法。

---

## 概述

`CountDownLatch` 是一个同步辅助工具，它允许一个或多个线程等待其他线程完成操作。其核心思想是“倒数门栓”：初始化一个计数器，线程完成任务时调用 `countDown()` 使计数器减一，而调用 `await()` 的线程会阻塞，直到计数器减到零。

![](img/38488fd2311e55d716619912561068dd_1.png)

上一节我们介绍了多线程的基本概念，本节中我们来看看如何使用 `CountDownLatch` 来协调多个线程的执行顺序。

![](img/38488fd2311e55d716619912561068dd_3.png)

---

## 核心概念与工作原理

![](img/38488fd2311e55d716619912561068dd_5.png)

`CountDownLatch` 可以理解为一个带有计数器的门栓。其构造函数需要指定一个初始计数值。

![](img/38488fd2311e55d716619912561068dd_7.png)

**核心方法**：
*   `CountDownLatch(int count)`：构造函数，设置初始计数值。
*   `void await()`：调用此方法的线程会被阻塞，直到计数器减到零。
*   `void countDown()`：将计数器减一。如果计数器达到零，则释放所有等待的线程。

![](img/38488fd2311e55d716619912561068dd_9.png)

**工作原理公式化描述**：
1.  初始化：`latch = new CountDownLatch(N)`，计数器 `count = N`。
2.  工作线程完成任务后执行 `latch.countDown()`，使 `count--`。
3.  主线程（或等待线程）执行 `latch.await()`，当 `count == 0` 时，等待线程被唤醒并继续执行。

---

## 代码示例解析

我们通过一个简单的程序来演示 `CountDownLatch` 的用法。

```java
import java.util.concurrent.CountDownLatch;

public class UsingCountDownLatch {
    public static void main(String[] args) {
        Thread[] threads = new Thread[100]; // 创建100个线程
        CountDownLatch latch = new CountDownLatch(threads.length); // 门栓计数器初始为100

        for(int i=0; i<threads.length; i++) {
            threads[i] = new Thread(()->{
                // 模拟线程执行任务
                System.out.println(Thread.currentThread().getName() + " finished work.");
                latch.countDown(); // 每个线程结束时，计数器减一
            });
        }

        // 启动所有线程
        for (Thread t : threads) {
            t.start();
        }

        try {
            latch.await(); // 主线程在此等待，直到计数器归零
        } catch (InterruptedException e) {
            e.printStackTrace();
        }

        System.out.println("All threads have finished. Main thread continues.");
    }
}
```

以下是代码执行流程的详细说明：

1.  **创建门栓**：`CountDownLatch latch = new CountDownLatch(100);` 创建了一个初始计数为100的门栓。
2.  **线程工作与计数**：每个线程在完成其任务后，都会调用 `latch.countDown()`。这个方法会将门栓的计数器减一。
3.  **主线程等待**：主线程调用 `latch.await()`。此时，门栓会将主线程“拴住”（阻塞），使其暂停执行。
4.  **门栓开启**：当100个工作线程全部执行完毕，即 `countDown()` 被调用了100次后，计数器变为零。这时，门栓“打开”，主线程的 `await()` 方法返回，程序继续向下执行。

---

## CountDownLatch 与 Join 的对比

你可能会想到，等待线程结束也可以使用 `Thread.join()` 方法。那么，`CountDownLatch` 有什么不同或优势呢？

以下是两者的主要区别：

*   **控制灵活性**：`CountDownLatch` 的计数器可以由**任何线程**在任何时候调用 `countDown()` 来减少。这意味着，你甚至可以在一个线程里多次调用它，从而更灵活地控制“完成”的时机。而 `join()` 方法必须等待被调用的**那个特定线程**完全结束才能返回。
*   **应用场景**：`CountDownLatch` 适用于一种“坐满发车”或“万事俱备”的场景——不关心是哪个线程完成了任务，只关心预定数量的任务是否已完成。`join()` 则更适用于需要等待一个特定线程执行完毕的线性场景。
*   **可复用性**：`CountDownLatch` 的计数器减到零后，状态就固定了，无法重置。而 `join()` 是线程对象的方法。

简单来说，`CountDownLatch` 提供了一种更通用、更解耦的线程等待机制。

---

## 性能考量

有同学可能会关心 `CountDownLatch` 的性能。需要明确的是，`CountDownLatch.await()` 是一个**阻塞**操作。它的“性能”主要取决于你所等待的那些线程执行任务需要多长时间。工具本身的设计目标是**正确性**和**协调性**，而非极致的性能。在需要等待的场景下，使用它或 `join()` 都是合理的，选择哪个取决于具体的协调需求，而非性能差异。

---

## 总结

本节课中我们一起学习了 `CountDownLatch` 这个重要的并发工具。
*   我们理解了它的核心是一个**倒数计数器**，用于协调多个线程的执行。
*   我们掌握了其两个关键方法：`await()` 用于等待，`countDown()` 用于发出完成信号。
*   我们通过代码示例直观地看到了它的工作流程。
*   最后，我们对比了它与 `Thread.join()` 的区别，认识到 `CountDownLatch` 在控制灵活性和适用场景上更具优势。

![](img/38488fd2311e55d716619912561068dd_11.png)

`CountDownLatch` 是实现“等待所有前置条件满足后再继续执行”模式的简洁而有效的工具，在多线程协作开发中非常实用。