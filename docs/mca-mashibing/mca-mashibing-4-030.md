# 030：线程的启动方式 🚀

在本节课中，我们将学习在Java中创建和启动线程的几种核心方式。理解这些基础方法是掌握多线程编程的第一步。

![](img/adca5df7b6ebe1c0523733b0d6610563_1.png)

## 线程的基本概念

编程是一门工程学科，对于实际使用者而言，能够用通俗易懂的语言理解并表述概念，比使用晦涩的术语更为重要。

## 创建线程的两种核心方式

上一节我们介绍了线程的基本概念，本节中我们来看看如何具体创建一个线程并让它运行起来。创建线程主要有两种经典方式。

第一种方式是继承 `Thread` 类。

```java
class MyThread extends Thread {
    @Override
    public void run() {
        // 线程要执行的任务
    }
}
```

继承 `Thread` 类后，需要重写其 `run` 方法。启动线程时，直接调用该线程对象的 `start()` 方法即可。

第二种方式是实现 `Runnable` 接口。

![](img/adca5df7b6ebe1c0523733b0d6610563_3.png)

```java
class MyRunnable implements Runnable {
    @Override
    public void run() {
        // 线程要执行的任务
    }
}
```

![](img/adca5df7b6ebe1c0523733b0d6610563_5.png)

实现 `Runnable` 接口后，同样需要重写 `run` 方法。但启动线程时，需要将 `Runnable` 实现类的对象作为参数传递给 `Thread` 的构造函数，然后再调用 `start()` 方法。

以下是两种方式启动线程的关键区别：
*   **继承Thread类**：创建线程对象后，可直接调用 `myThread.start()`。
*   **实现Runnable接口**：需要 `new Thread(new MyRunnable()).start()`。

**需要特别注意：启动线程必须调用 `start()` 方法，而不是直接调用 `run()` 方法。** 直接调用 `run()` 只会像普通方法一样在当前线程执行，而不会启动新线程。

## 使用Lambda表达式启动线程

除了上述两种经典方式，自JDK 8以后，我们可以使用Lambda表达式这一更简洁的语法来创建线程，这本质上是实现 `Runnable` 接口的一种便捷形式。

```java
new Thread(() -> {
    System.out.println("Hello Lambda");
}).start();
```

上面的代码创建并启动了一个新线程，其任务是通过Lambda表达式定义的。

## 关于“三种启动方式”的讨论

在面试中，有时会被问到“启动线程的三种方式”。除了上述两种，常见的第三种答案是：**通过线程池（ExecutorService）来启动线程**。

```java
ExecutorService executor = Executors.newCachedThreadPool();
executor.execute(() -> {
    // 线程任务
});
```

实际上，线程池内部启动线程时，使用的仍然是实现 `Runnable` 接口或 `Callable` 接口的方式。因此，严格来说，创建线程任务的核心方式依然是继承 `Thread` 类或实现 `Runnable` 接口。了解“线程池启动”作为第三种答案，有助于应对相关的面试问题。

如果有人问及，你可以首先回答 `Thread` 和 `Runnable`。如果对方不满意，再补充说明通过 `Executors` 工具类创建的线程池也可以启动线程任务。

---

![](img/adca5df7b6ebe1c0523733b0d6610563_7.png)

本节课中我们一起学习了Java中启动线程的几种方式：**继承Thread类**、**实现Runnable接口**，以及其衍生的**Lambda表达式**写法。同时，我们也了解了在更广泛的语境下，**通过线程池启动**也被视为一种重要的方式。理解这些基础是进一步学习线程同步、通信和线程池管理等高级主题的基石。