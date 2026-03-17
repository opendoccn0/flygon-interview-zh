# JVM面试精讲：P39：美团面试JVM七连问：4.对象的创建过程 🧱

在本节课中，我们将要学习Java中一个对象的完整创建过程。这个过程不仅是面试中的高频考点，也是理解Java内存模型和并发编程的基础。我们将从简单的字节码指令入手，逐步深入到复杂的双重检查锁（DCL）单例模式及其潜在问题。

## 对象的创建三步曲 🔄

上一节我们介绍了JVM的基本概念，本节中我们来看看一个对象是如何被具体创建出来的。对象的创建过程可以清晰地分为三个步骤。

![](img/321e32eef6ff5c1f9e790dbe437e8ed0_1.png)

我们通过一个简单的Java语句来观察其背后的字节码指令：
```java
Object o = new Object();
```
使用`jclasslib`等插件查看生成的字节码，在`main`方法的代码区域，可以看到核心的指令序列。

以下是构成对象创建过程的核心指令：

1.  **`new`**：这条指令负责在堆内存中为对象申请一块空间。
2.  **`invokespecial`**：这条指令负责调用对象的构造方法（`<init>`）。
3.  **`astore`**：这条指令负责将堆中创建好的对象的引用，与栈帧中的局部变量（如这里的`o`）建立关联。

所以，对象创建的标准三步是：**申请内存并设置默认值 -> 调用构造方法设置初始值 -> 建立引用关联**。

## 深入第一步：`new`指令与默认值 🆕

上一节我们介绍了创建过程的三条核心指令，本节中我们来看看第一步`new`指令的特别之处。

当执行`new`指令时，JVM会在堆中分配内存。这里有一个关键点：成员变量在此时会被赋予**类型默认值**，而不是代码中显式赋予的初始值。

![](img/321e32eef6ff5c1f9e790dbe437e8ed0_3.png)

例如，对于以下类：
```java
class T {
    int m = 8; // 显式初始值
}
```
执行`new T()`时，在`new`指令完成后、构造方法调用前，成员变量`m`的值是`int`的默认值`0`，而不是`8`。这是Java语言为了保证安全性而做的设计，避免了像C/C++中可能出现的“脏数据”（即遗留值）问题。调用构造方法（`invokespecial`）后，`m`的值才会被赋值为`8`。

## 指令重排序与可见性 ⚡

理解了对象的原子创建步骤后，我们需要了解一个会影响多线程环境下对象状态的底层概念：指令重排序。

程序代码的执行顺序，并不一定等同于CPU和编译器最终执行的指令顺序。为了提高效率，只要保证**单线程下的最终一致性**，处理器和编译器可以对没有数据依赖关系的指令进行重新排序。

例如：
```java
int x = 1; // 语句A
int y = 2; // 语句B
```
语句A和B没有依赖关系，实际执行时可能先执行B，再执行A，但最终结果`x=1, y=2`是不变的。

然而，这种优化在单线程下无害，在多线程共享数据时却可能引发问题，因为一个线程可能看到另一个线程中“半初始化”的对象。

![](img/321e32eef6ff5c1f9e790dbe437e8ed0_5.png)

![](img/321e32eef6ff5c1f9e790dbe437e8ed0_7.png)

## “this逃逸”问题 🚨

基于指令重排序和对象创建的多步性，我们可以理解一个经典的并发问题：“this逃逸”（this escape）。

请看以下代码：
```java
public class T03 {
    private int number = 8;
    public T03() {
        new Thread(() -> System.out.println(this.number)).start();
    }
    public static void main(String[] args) {
        new T03();
    }
}
```
这段代码存在理论上的风险。对象创建步骤可能被重排序为：1.分配内存，2.将引用`this`暴露给新线程，3.执行构造方法初始化`number=8`。如果步骤2发生在步骤3之前，新线程读取到的`number`将是默认值`0`，而非预期的`8`。这就是“this逃逸”：一个尚未完全构造好的对象被其他线程访问。

## 单例模式与双重检查锁（DCL）模式 🛡️

上一节我们看到了对象未完全初始化就被访问的风险，本节中我们来看一个在实际开发中试图解决并发问题，却又可能引入新问题的经典模式：双重检查锁（DCL）。

首先，我们回顾单例模式的演进：

1.  **饿汉式**：类加载时就初始化实例。简单安全，但可能造成资源浪费。
    ```java
    public class Singleton {
        private static final Singleton INSTANCE = new Singleton();
        private Singleton() {}
        public static Singleton getInstance() { return INSTANCE; }
    }
    ```

2.  **懒汉式（基础版）**：调用`getInstance()`时才创建实例。但在多线程下会创建多个实例，违反单例。
    ```java
    public class Singleton {
        private static Singleton instance;
        private Singleton() {}
        public static Singleton getInstance() {
            if (instance == null) { // 多个线程可能同时进入
                instance = new Singleton();
            }
            return instance;
        }
    }
    ```

3.  **懒汉式（同步方法版）**：给整个`getInstance()`方法加锁（`synchronized`）。保证了线程安全，但每次调用都同步，性能开销大。

4.  **双重检查锁（DCL）**：为了减少同步开销，诞生了DCL模式。
    ```java
    public class Singleton {
        private static Singleton instance; // 注意，这里没有volatile
        private Singleton() {}
        public static Singleton getInstance() {
            if (instance == null) { // 第一次检查：避免不必要的同步
                synchronized (Singleton.class) {
                    if (instance == null) { // 第二次检查：确保唯一性
                        instance = new Singleton(); // 问题所在！
                    }
                }
            }
            return instance;
        }
    }
    ```
    外层`if`判断避免了实例已创建后所有线程仍要争抢锁的开销。内层`synchronized`块和内层`if`判断共同保证了只会创建一个实例。

## DCL的隐患与`volatile`的救赎 💡

上一节我们介绍了看似完美的DCL模式，但其中隐藏着一个由指令重排序导致的严重隐患，这正是美团面试题的核心。

问题出在`instance = new Singleton();`这行代码。它并非一个原子操作，实际包含了我们之前学的三步：
1.  为对象分配内存，设置默认值（`0`/`null`等）。
2.  调用构造方法，设置初始值（完成初始化）。
3.  将堆内存地址赋值给`instance`引用。

由于指令重排序，步骤2和步骤3的顺序可能被交换。可能变成：
1.  分配内存，设置默认值。
2.  **将内存地址赋值给`instance`引用（此时`instance`不为`null`，但对象未初始化！）**。
3.  调用构造方法，初始化对象。

考虑以下场景：
-   线程A执行到DCL的创建步骤，发生了上述重排序，刚执行完步骤2（`instance`已指向一块默认值内存）。
-   此时线程B执行外层`if (instance == null)`判断，发现`instance`不为`null`，于是直接返回了这个**尚未执行构造方法、处于半初始化状态**的对象给程序使用，导致错误。

![](img/321e32eef6ff5c1f9e790dbe437e8ed0_9.png)

![](img/321e32eef6ff5c1f9e790dbe437e8ed0_10.png)

解决方案就是使用`volatile`关键字修饰`instance`变量：
```java
private static volatile Singleton instance;
```
`volatile`关键字有两个核心作用：
1.  **禁止指令重排序**：它会在此变量的写操作之前和之后插入内存屏障（Memory Barrier），确保`new Singleton()`的三个步骤（尤其是写引用和初始化对象）不会被重排序。
2.  **保证可见性**：确保一个线程修改`instance`后，新值能立即对其他线程可见。

因此，**DCL单例模式必须为实例变量添加`volatile`修饰符**，才能在多线程环境下既保持高效，又绝对安全。

---

![](img/321e32eef6ff5c1f9e790dbe437e8ed0_12.png)

本节课中我们一起学习了Java对象的创建过程，从字节码层面理解了`new`、`invokespecial`、`astore`三条指令的分工。我们探讨了指令重排序这一底层优化机制，并分析了由此引发的“this逃逸”问题。最后，我们深入剖析了单例模式的演进，重点讲解了双重检查锁（DCL）模式为何存在隐患，以及必须借助`volatile`关键字来禁止重排序、保证线程安全的根本原因。理解这些内容，是掌握Java并发编程和JVM内存模型的重要基石。