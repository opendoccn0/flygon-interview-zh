# 多线程与高并发：P29：内存屏障是如何解决代码乱序性问题的？

在本节课中，我们将要学习内存屏障如何解决代码乱序性问题。我们将从一个对象的创建过程开始，探讨“this逃逸”问题，并深入分析单例模式中双重检查锁（DCL）的潜在缺陷，最终引出内存屏障的概念及其解决方案。

## 对象创建过程回顾

上一节我们介绍了对象创建的基本流程，本节中我们再来明确一下这个顺序。

一个对象的创建过程包含以下步骤：
1.  为对象分配内存空间。
2.  将成员变量设置为默认值（例如0）。
3.  调用构造方法，将成员变量设置为初始值（例如8）。
4.  执行`astore`指令，建立引用关联。

**核心顺序公式**：`分配内存 -> 设默认值 -> 调用构造方法(设初始值) -> 建立关联`

理解这个顺序是分析后续问题的关键。

## this逃逸问题

理解了对象创建顺序后，我们来看看下面这段小程序有什么问题。这是一个著名的“this逃逸”问题。

```java
public class ThisEscape {
    private int value = 8;

    public ThisEscape() {
        new Thread(() -> System.out.println(this.value)).start(); // this在构造方法中“逃逸”
    }

    public static void main(String[] args) {
        new ThisEscape();
    }
}
```

以下是问题分析：
*   `this`是一个指向当前对象的指针。
*   在`main`方法中，除了引用`t`，`this`也指向这个对象。
*   构造方法中启动的新线程与主线程并发执行。
*   可能发生的情况是：当`this`指针已经建立关联并暴露给新线程时，对象的构造方法尚未执行完毕，成员变量`value`可能还是默认值0，而非初始值8。
*   新线程打印出的`value`值可能是0，这就是“this逃逸”问题——对象在未完全初始化时，其引用`this`就被发布出去了。

## 单例模式与双重检查锁（DCL）

“this逃逸”还不是最严重的问题。我们来看一个更深入的问题，它出现在单例模式的双重检查锁实现中。

单例模式确保一个类只有一个实例。最简单的实现是“饿汉式”：

```java
public class Singleton {
    private static final Singleton INSTANCE = new Singleton(); // 类加载时就初始化
    private Singleton() {} // 私有构造方法
    public static Singleton getInstance() {
        return INSTANCE; // 直接返回已创建实例
    }
}
```

这种写法简单安全，但可能造成资源浪费（实例未使用时也被创建）。因此引入了“懒汉式”，只在需要时创建实例：

```java
public class SingletonLazy {
    private static SingletonLazy instance;
    private SingletonLazy() {}
    public static SingletonLazy getInstance() {
        if (instance == null) { // 第一次检查
            instance = new SingletonLazy(); // 创建实例
        }
        return instance;
    }
}
```

然而，上述“懒汉式”在多线程环境下是不安全的，可能创建多个实例。为了解决这个问题，我们使用`synchronized`加锁：

```java
public static synchronized SingletonLazy getInstance() {
    if (instance == null) {
        instance = new SingletonLazy();
    }
    return instance;
}
```

但同步整个方法锁粒度太粗，影响性能。优化方案是仅在创建实例时加锁，于是诞生了“双重检查锁（DCL）”：

```java
public class SingletonDCL {
    private static SingletonDCL instance;
    private SingletonDCL() {}
    public static SingletonDCL getInstance() {
        if (instance == null) { // 第一次检查：避免不必要的加锁，提升性能
            synchronized (SingletonDCL.class) { // 加锁
                if (instance == null) { // 第二次检查：防止多次创建
                    instance = new SingletonDCL(); // 创建实例
                }
            }
        }
        return instance;
    }
}
```

**DCL代码逻辑**：
1.  外层`if (instance == null)`检查：为了提高性能。如果实例已存在，后续线程无需竞争锁，直接返回。
2.  `synchronized`加锁：确保只有一个线程能进入创建代码块。
3.  内层`if (instance == null)`检查：防止在加锁过程中，已有其他线程完成了实例创建。

## DCL的隐患与指令重排

尽管DCL看起来完美，但它存在一个隐蔽的缺陷，根源在于**指令重排序**。

对象创建语句 `instance = new SingletonDCL();` 并非一个原子操作。在JVM中，它可能被分解为以下步骤：
1.  为对象分配内存。
2.  调用构造方法初始化成员变量（设初始值）。
3.  将引用`instance`指向分配好的内存地址（建立关联）。

然而，JVM和CPU为了优化性能，可能会对步骤2和步骤3进行**重排序**。可能的执行顺序变成：
1.  分配内存。
2.  将引用`instance`指向内存地址（此时对象还未初始化）。
3.  调用构造方法初始化。

考虑以下并发场景：
*   线程A进入同步块，开始执行`instance = new SingletonDCL();`。
*   由于指令重排，线程A先执行了步骤1和步骤3（分配内存并建立引用关联），但尚未执行步骤2（初始化）。此时`instance`已不为`null`，但指向的是一个未初始化的“半成品”对象。
*   线程B执行外层检查，发现`instance != null`，于是直接返回了这个未完全初始化的对象并使用，导致程序出错。

## 解决方案：内存屏障（Memory Barrier）与volatile

为了解决指令重排带来的问题，我们需要**内存屏障**。内存屏障是一种CPU指令，它能阻止屏障两侧的指令进行重排序，并确保写操作的结果对其他线程立即可见。

在Java中，使用`volatile`关键字可以实现内存屏障的效果。`volatile`有两层语义：
1.  **保证可见性**：对一个`volatile`变量的写操作，会立即刷新到主内存；读操作会从主内存读取。
2.  **禁止指令重排序**：通过插入内存屏障，防止`volatile`写操作之前的指令被重排序到写之后，也防止`volatile`读操作之后的指令被重排序到读之前。

因此，修复DCL缺陷的正确写法是：

```java
public class SingletonDCL {
    private static volatile SingletonDCL instance; // 使用volatile修饰
    private SingletonDCL() {}
    public static SingletonDCL getInstance() {
        if (instance == null) {
            synchronized (SingletonDCL.class) {
                if (instance == null) {
                    instance = new SingletonDCL(); // volatile禁止了此处的指令重排
                }
            }
        }
        return instance;
    }
}
```

为`instance`变量加上`volatile`关键字后：
*   在`instance = new SingletonDCL();`写入操作时，`volatile`写屏障会确保该写操作之前的指令（对象初始化）一定先于写操作本身完成。
*   其他线程读取`instance`时，`volatile`读屏障会确保从主内存获取最新值，并防止后续操作重排序到读操作之前。
*   这保证了线程B看到的`instance`引用时，其指向的对象一定是被线程A完全初始化好的。

![](img/0db731602e1bc1e59414cf6c2fce0163_1.png)

![](img/0db731602e1bc1e59414cf6c2fce0163_3.png)

## 总结

![](img/0db731602e1bc1e59414cf6c2fce0163_5.png)

本节课中我们一起学习了：
1.  **对象创建顺序**：分配内存 -> 设默认值 -> 调用构造方法 -> 建立关联。
2.  **this逃逸问题**：对象未完全初始化前，其引用`this`被发布出去，可能导致其他线程访问到未初始化的状态。
3.  **单例模式与DCL**：双重检查锁是一种兼顾性能与线程安全的单例实现方式。
4.  **DCL的隐患**：由于JVM和CPU的指令重排序优化，可能导致其他线程获取到未初始化的“半成品”对象。
5.  **内存屏障与volatile**：`volatile`关键字通过插入内存屏障，禁止了指令重排序，并保证了变量的可见性，从而完美解决了DCL的缺陷。

![](img/0db731602e1bc1e59414cf6c2fce0163_7.png)

![](img/0db731602e1bc1e59414cf6c2fce0163_9.png)

理解内存屏障和`volatile`的原理，对于编写正确、高效的多线程程序至关重要。