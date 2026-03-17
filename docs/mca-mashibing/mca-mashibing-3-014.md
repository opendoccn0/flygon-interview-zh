# 014：线程的启动方式 🚀

在本节课中，我们将要学习如何创建和启动一个线程。这是多线程编程的基础，理解不同的启动方式对于后续深入学习至关重要。

![](img/1cb37da7f4d1b15fb7b5dcd422d008c4_1.png)

编程是一门工程学科，作为实践者，我们无需用过于学术化的语言来描述概念。能够理解并用通俗的语言表达出来，就足够了。

上一节我们介绍了线程的基本概念，本节中我们来看看线程是如何被创建和运行的。创建线程主要有两种经典方式。

## 创建线程的两种经典方式

以下是创建线程的两种核心方法：

1.  **继承 `Thread` 类**
    *   定义一个类，让它继承自 `Thread` 类。
    *   在这个子类中重写 `run()` 方法，将需要在新线程中执行的代码放入其中。
    *   创建该子类的对象，并调用其 `start()` 方法来启动线程。

    ```java
    class MyThread extends Thread {
        @Override
        public void run() {
            // 线程要执行的任务
        }
    }
    // 启动线程
    new MyThread().start();
    ```

2.  **实现 `Runnable` 接口**
    *   定义一个类，实现 `Runnable` 接口。
    *   在这个类中实现 `run()` 方法。
    *   创建该类的对象，并将其作为参数传递给一个 `Thread` 对象的构造函数。
    *   最后调用这个 `Thread` 对象的 `start()` 方法来启动线程。

    ```java
    class MyRunnable implements Runnable {
        @Override
        public void run() {
            // 线程要执行的任务
        }
    }
    // 启动线程
    new Thread(new MyRunnable()).start();
    ```

![](img/1cb37da7f4d1b15fb7b5dcd422d008c4_3.png)

**关键点**：启动线程必须调用 `start()` 方法，而不是直接调用 `run()` 方法。直接调用 `run()` 只会像普通方法一样在当前线程中执行，而不会创建新线程。

![](img/1cb37da7f4d1b15fb7b5dcd422d008c4_5.png)

## 第三种方式：Lambda表达式（Java 8+）

随着Java 8的发布，我们可以使用Lambda表达式来更简洁地实现 `Runnable` 接口，这可以看作是第二种方式的语法糖。

以下是使用Lambda表达式创建线程的示例：

```java
new Thread(() -> {
    System.out.println("Hello, Lambda");
}).start();
```

这种方式代码更加简洁，特别适用于任务逻辑简单的场景。

## 关于“启动线程的三种方式”的讨论

在面试中，有时会被问到“启动线程的三种方式”。需要注意的是，这里通常期望的答案并非指语法层面的三种写法。

以下是常见的理解：

1.  继承 `Thread` 类。
2.  实现 `Runnable` 接口。
3.  通过**线程池（ExecutorService）**来启动线程，例如：`executorService.execute(...)`。

实际上，线程池内部启动线程时，使用的仍然是前两种方式之一（通常是实现 `Runnable` 接口或 `Callable` 接口）。因此，严格来说，创建线程的核心方式只有两种。如果被问及，可以先回答前两种，若面试官追问，则可以补充通过线程池执行的方式，以及使用Lambda表达式的写法。

![](img/1cb37da7f4d1b15fb7b5dcd422d008c4_7.png)

本节课中我们一起学习了启动线程的几种方式：继承 `Thread` 类、实现 `Runnable` 接口，以及使用Lambda表达式简化代码。同时，我们明确了必须通过 `start()` 方法来启动新线程，并讨论了面试中关于此问题的常见理解。掌握这些是步入多线程编程世界的第一步。