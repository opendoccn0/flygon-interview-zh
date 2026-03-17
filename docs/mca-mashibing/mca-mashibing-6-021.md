# 021：CPU乱序执行 🧠

![](img/0de54d73fcaad07acf8b491f558a04f4_0.png)

在本节课中，我们将要学习CPU乱序执行的概念。这是一种为了提升CPU运行效率而采用的技术，它允许CPU在特定条件下不严格按照程序代码的顺序执行指令。我们将通过理论讲解和实际代码演示，来理解乱序执行的原因、证明其存在的方式，以及它对高级编程（如Java单例模式）带来的影响和解决方案。

## 乱序执行的概念

![](img/0de54d73fcaad07acf8b491f558a04f4_2.png)

![](img/0de54d73fcaad07acf8b491f558a04f4_4.png)

上一节我们介绍了CPU与内存速度的巨大差异。本节中我们来看看CPU如何利用这种差异来优化执行效率。

![](img/0de54d73fcaad07acf8b491f558a04f4_6.png)

![](img/0de54d73fcaad07acf8b491f558a04f4_8.png)

![](img/0de54d73fcaad07acf8b491f558a04f4_10.png)

当我们编写程序时，通常会认为代码会按照书写的顺序逐行执行。例如，第一行代码先执行，第二行代码后执行。然而，在实际的CPU运行过程中，**在不破坏数据依赖关系的前提下**，后写的指令可能会先于先写的指令执行，这种现象被称为**乱序执行**。

![](img/0de54d73fcaad07acf8b491f558a04f4_12.png)

![](img/0de54d73fcaad07acf8b491f558a04f4_13.png)

![](img/0de54d73fcaad07acf8b491f558a04f4_15.png)

乱序执行的核心目的是提升效率。考虑以下场景：
*   第一条指令：`y = b` （从内存读取数据）
*   第二条指令：`x++` （简单的寄存器计算）

由于CPU速度远快于内存（约100倍），执行`y = b`时需要等待漫长的内存访问周期。如果CPU发现下一条指令`x++`与当前指令`y = b`没有数据依赖关系，它可能会**先执行`x++`**，从而避免空闲等待，提高整体吞吐量。

![](img/0de54d73fcaad07acf8b491f558a04f4_17.png)

## 证明乱序执行的存在

![](img/0de54d73fcaad07acf8b491f558a04f4_19.png)

理解了乱序执行的概念后，我们来看看如何用实际的程序证明它的存在。

以下是一个经典的、用于证明CPU存在乱序执行的小程序（该程序源自C语言项目，后改编为Java版本）。其逻辑推理如下：

![](img/0de54d73fcaad07acf8b491f558a04f4_21.png)

我们初始化四个变量，并启动两个线程循环执行特定操作，通过观察不可能出现的结果来反推乱序的发生。

**程序核心逻辑：**
```java
// 初始状态
int x = 0, y = 0, a = 0, b = 0;

![](img/0de54d73fcaad07acf8b491f558a04f4_23.png)

// 线程1执行
a = 1;
x = b;

![](img/0de54d73fcaad07acf8b491f558a04f4_25.png)

![](img/0de54d73fcaad07acf8b491f558a04f4_27.png)

![](img/0de54d73fcaad07acf8b491f558a04f4_29.png)

// 线程2执行
b = 1;
y = a;
```

![](img/0de54d73fcaad07acf8b491f558a04f4_31.png)

![](img/0de54d73fcaad07acf8b491f558a04f4_33.png)

**推理过程：**
1.  **假设不存在乱序执行**，即指令顺序严格保持：`a=1` 一定在 `x=b` 之前，`b=1` 一定在 `y=a` 之前。
2.  在此假设下，两个线程的指令交错执行，最终 `(x, y)` 的结果只可能是 `(0,1)`、`(1,0)` 或 `(1,1)`。
3.  **绝对不可能**出现 `(0, 0)` 这个结果。

**结论：**
如果在程序运行中，观察到了 `(x, y)` 为 `(0, 0)` 的情况，就**直接证明**了乱序执行的存在。因为只可能是：
*   线程1中 `x = b` 跑到了 `a = 1` 前面执行（此时`b`为0，`a`未赋值），导致 `x=0`, `y=0`。
*   或线程2中 `y = a` 跑到了 `b = 1` 前面执行。
*   或两者同时发生。

实际运行该程序，经过数万乃至数百万次循环后，确实可以观察到 `(0,0)` 结果的出现，这便证实了CPU乱序执行的存在。

![](img/0de54d73fcaad07acf8b491f558a04f4_35.png)

![](img/0de54d73fcaad07acf8b491f558a04f4_37.png)

![](img/0de54d73fcaad07acf8b491f558a04f4_39.png)

## 乱序执行带来的问题与DCL单例模式

既然证明了乱序执行确实存在，那么它会产生什么问题呢？本节我们将探讨一个经典案例：双重检查锁定（DCL）单例模式。

![](img/0de54d73fcaad07acf8b491f558a04f4_41.png)

单例模式确保一个类只有一个实例。其“懒汉式”实现为了兼顾效率和线程安全，演变出了DCL（Double-Check Locking）写法。

![](img/0de54d73fcaad07acf8b491f558a04f4_43.png)

**DCL单例模式示例：**
```java
public class Singleton {
    private static Singleton INSTANCE;

    private Singleton() {}

    public static Singleton getInstance() {
        // 第一重检查
        if (INSTANCE == null) {
            synchronized (Singleton.class) {
                // 第二重检查
                if (INSTANCE == null) {
                    INSTANCE = new Singleton(); // 问题所在！
                }
            }
        }
        return INSTANCE;
    }
}
```
这段代码看起来完美：避免了每次调用都加锁，只在实例未创建时进行同步，且通过双重检查确保了线程安全。

![](img/0de54d73fcaad07acf8b491f558a04f4_45.png)

![](img/0de54d73fcaad07acf8b491f558a04f4_47.png)

然而，**问题就出在 `INSTANCE = new Singleton();` 这行代码上**。这并非一个原子操作。

![](img/0de54d73fcaad07acf8b491f558a04f4_49.png)

## 对象创建过程与指令重排

![](img/0de54d73fcaad07acf8b491f558a04f4_51.png)

![](img/0de54d73fcaad07acf8b491f558a04f4_53.png)

要理解DCL的问题，我们需要深入对象创建的过程。上一节我们看到了DCL的代码隐患，本节中我们来分析其根本原因。

![](img/0de54d73fcaad07acf8b491f558a04f4_55.png)

![](img/0de54d73fcaad07acf8b491f558a04f4_56.png)

![](img/0de54d73fcaad07acf8b491f558a04f4_58.png)

使用字节码工具查看 `new Singleton()` 操作，会发现它大致包含以下关键步骤：
1.  **NEW**：在堆内存中分配对象所需空间。
2.  **INVOKESPECIAL**：调用构造方法，初始化对象。
3.  **ASTORE**：将堆内存中对象的引用地址，赋值给变量 `INSTANCE`。

![](img/0de54d73fcaad07acf8b491f558a04f4_60.png)

由于乱序执行的存在，步骤2和步骤3的顺序**可能被颠倒**。即可能先执行了ASTORE（将引用地址赋给`INSTANCE`），然后再执行INVOKESPECIAL（初始化对象）。

![](img/0de54d73fcaad07acf8b491f558a04f4_62.png)

![](img/0de54d73fcaad07acf8b491f558a04f4_64.png)

## volatile关键字的作用

分析了对象创建的底层步骤后，我们终于可以解答DCL单例模式是否需要`volatile`关键字的问题了。

![](img/0de54d73fcaad07acf8b491f558a04f4_66.png)

考虑如下重排序发生时的场景：
1.  线程A进入同步块，执行`new Singleton()`。
2.  CPU将指令重排序：先分配内存并将引用地址赋值给`INSTANCE`（此时`INSTANCE`不为null），但**对象尚未初始化**。
3.  此时线程B执行第一重检查 `if (INSTANCE == null)`，发现`INSTANCE`不为null，于是直接返回了这个**尚未初始化完成**的对象实例并使用，从而导致程序出错。

![](img/0de54d73fcaad07acf8b491f558a04f4_68.png)

![](img/0de54d73fcaad07acf8b491f558a04f4_70.png)

![](img/0de54d73fcaad07acf8b491f558a04f4_72.png)

**解决方案**：使用`volatile`关键字修饰`INSTANCE`变量。
```java
private static volatile Singleton INSTANCE;
```
`volatile`关键字有两个核心作用：
1.  **保证可见性**：一个线程修改`INSTANCE`后，新值立即对其他线程可见。
2.  **禁止指令重排序**：围绕`volatile`变量的读写操作，会插入内存屏障（Memory Barrier），确保`new Singleton()`过程中的步骤2（初始化）和步骤3（赋值）不会重排序。

![](img/0de54d73fcaad07acf8b491f558a04f4_74.png)

![](img/0de54d73fcaad07acf8b491f558a04f4_76.png)

因此，**DCL单例模式中的`INSTANCE`变量必须用`volatile`修饰**，以防止因指令重排序导致的线程获取到未初始化完全的对象。

![](img/0de54d73fcaad07acf8b491f558a04f4_78.png)

## 总结

![](img/0de54d73fcaad07acf8b491f558a04f4_80.png)

![](img/0de54d73fcaad07acf8b491f558a04f4_82.png)

本节课中我们一起学习了CPU乱序执行的核心知识。我们从提升效率的角度理解了乱序执行的必要性，并通过一个精巧的程序证明了它的客观存在。随后，我们探讨了乱序执行在高级编程中引发的实际问题，以经典的DCL单例模式为例，深入剖析了对象创建过程的字节码步骤，以及指令重排序如何导致线程安全隐患。最终，我们明确了`volatile`关键字通过禁止重排序来解决这一问题的关键作用。理解这些底层机制，对于编写正确、高效的多线程程序至关重要。