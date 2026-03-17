# 041：Volatile保证线程可见性 🔍

![](img/b793eff9a1847de555d3ffb76ce0c7b8_1.png)

在本节课中，我们将要学习Java并发编程中的一个重要关键字：`volatile`。我们将通过一个简单的程序示例，理解`volatile`的核心作用，特别是它如何保证线程之间的可见性。

---

## 概述

![](img/b793eff9a1847de555d3ffb76ce0c7b8_3.png)

![](img/b793eff9a1847de555d3ffb76ce0c7b8_5.png)

`volatile`是Java语言提供的一种轻量级的同步机制。它主要有两大作用：**保证线程可见性**和**禁止指令重排序**。本节我们将重点探讨其如何保证线程可见性。

## 程序示例与分析

首先，我们来看一个没有使用`volatile`的程序。这个程序模拟了一个服务器持续运行，直到一个标志位被设置为`false`才停止的场景。

![](img/b793eff9a1847de555d3ffb76ce0c7b8_7.png)

```java
public class T {
    boolean running = true;

    void m() {
        System.out.println("m start");
        while(running) {
            // 模拟服务器持续工作
        }
        System.out.println("m end");
    }

    public static void main(String[] args) {
        T t = new T();
        new Thread(t::m, "t1").start();
        try {
            TimeUnit.SECONDS.sleep(1);
        } catch (InterruptedException e) {
            e.printStackTrace();
        }
        t.running = false; // 一秒钟后，试图停止线程
    }
}
```

![](img/b793eff9a1847de555d3ffb76ce0c7b8_8.png)

![](img/b793eff9a1847de555d3ffb76ce0c7b8_10.png)

运行这段代码，你会发现程序输出了“m start”，但即使一秒钟后主线程将`running`设置为`false`，`t1`线程中的循环也不会停止，不会输出“m end”。

---

## 引入Volatile

现在，我们仅仅在`running`变量的声明前加上`volatile`关键字。

```java
public class T {
    volatile boolean running = true; // 添加 volatile 关键字
    // ... 其余代码不变
}
```

再次运行程序，你会观察到不同的结果：程序输出“m start”，等待大约一秒钟后，成功输出“m end”，线程`t1`按预期停止了。

这个简单的对比实验清晰地展示了`volatile`关键字的作用：它使得一个线程对变量的修改，能够被其他线程**立刻看到**。

![](img/b793eff9a1847de555d3ffb76ce0c7b8_12.png)

---

## Volatile的作用：保证线程可见性

上一节我们通过实验看到了`volatile`的效果，本节中我们来深入理解其背后的原理——“保证线程可见性”。

在Java内存模型中，每个线程都有自己的工作内存（可以理解为CPU高速缓存），用于保存从主内存（共享内存）中拷贝的变量副本。线程对变量的操作首先在工作内存中进行，然后再同步回主内存。

以下是导致线程间不可见的典型流程：
1.  主内存中存在变量 `running = true`。
2.  线程`t1`启动，将`running`的值`true`拷贝到自己的工作内存。
3.  线程`t1`在自己的工作内存中判断`while(running)`，由于值为`true`，进入循环。
4.  **主线程**将主内存中的`running`修改为`false`。
5.  然而，线程`t1`并不知道主内存的值已改变，它依然使用自己工作内存中的旧值`true`进行循环判断，因此陷入死循环。

当变量被`volatile`修饰后：
*   任何线程对该变量的修改都会**立即被写回主内存**。
*   任何线程在读取该变量时，都会**强制从主内存中重新读取最新的值**。

这样就保证了当一个线程修改了`volatile`变量的值，新值对其他线程是立即可见的。

---

## Volatile的底层实现

`volatile`的可见性语义，其底层是通过**CPU的缓存一致性协议**（如MESI协议）来实现的。该协议确保了在多个CPU核心的缓存中，对于同一内存地址的数据，能保持一致性。当一个CPU核心修改了其缓存中的数据，会通过该协议通知其他核心，使它们对应的缓存行失效，从而迫使它们从主内存重新加载数据。

---

## 总结

本节课中我们一起学习了`volatile`关键字的核心作用之一：**保证线程可见性**。
1.  我们通过一个对比实验，直观展示了没有`volatile`时线程间数据同步的问题，以及使用`volatile`后的修正效果。
2.  我们分析了其原理：`volatile`通过强制线程从主内存读写变量，确保了多线程环境下变量的可见性。
3.  我们提到了其底层依赖于硬件的**缓存一致性协议**。

记住`volatile`的两大作用：**保证线程可见性**和**禁止指令重排序**（下节课内容）。它是理解Java并发编程的基石之一。