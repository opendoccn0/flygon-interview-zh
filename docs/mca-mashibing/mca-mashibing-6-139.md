# 139：单例模式及其应用场景 🏗️

![](img/e05190571ec5437d7f7a881b1e1e0f3f_0.png)

在本节课中，我们将学习单例模式的定义、实现方式以及其常见的应用场景。单例模式是设计模式中最基础、最常用的一种，理解它对于构建健壮的软件系统至关重要。

## 定义与核心思想

单例模式要保证某个类在运行期间只有一个实例，并对外提供服务。这个类就被称作单例类。

![](img/e05190571ec5437d7f7a881b1e1e0f3f_2.png)

这种模式很好理解。例如，一个人一辈子只有一个真实的身份证号；一个国家只有一个中央政府。这类场景都属于单例模式。

使用单例模式需要完成两件事：
1.  保证一个类只有一个实例。
2.  为该实例提供一个全局的访问点。

为了实现这两点，在设计单例类时，我们需要遵循以下步骤：
*   提供一个私有的、静态的类实例。
*   私有化类的构造方法，防止外部通过 `new` 关键字创建实例。
*   提供一个公共的、静态的方法，用于获取这个唯一的实例。

## 实现方式

单例模式有多种实现方式，主要包括饿汉式、懒汉式、双重检测、静态内部类以及枚举方式。在面试中，可能会要求比较这些方式的区别，或者手写一种实现。通常，手写一个懒汉式或饿汉式即可满足要求。

![](img/e05190571ec5437d7f7a881b1e1e0f3f_4.png)

以下是几种关键实现方式的简要说明：

**1. 饿汉式**
在类加载时就初始化实例，线程安全，但可能造成资源浪费。
```java
public class Singleton {
    private static final Singleton INSTANCE = new Singleton();
    private Singleton() {}
    public static Singleton getInstance() {
        return INSTANCE;
    }
}
```

**2. 懒汉式（线程不安全）**
在第一次调用时才创建实例，节省资源，但多线程下可能创建多个实例。
```java
public class Singleton {
    private static Singleton instance;
    private Singleton() {}
    public static Singleton getInstance() {
        if (instance == null) {
            instance = new Singleton();
        }
        return instance;
    }
}
```

**3. 双重检测锁**
在懒汉式的基础上，通过加锁和双重判断来保证线程安全和性能。
```java
public class Singleton {
    private static volatile Singleton instance;
    private Singleton() {}
    public static Singleton getInstance() {
        if (instance == null) {
            synchronized (Singleton.class) {
                if (instance == null) {
                    instance = new Singleton();
                }
            }
        }
        return instance;
    }
}
```

## 应用场景

![](img/e05190571ec5437d7f7a881b1e1e0f3f_6.png)

了解了单例模式的实现后，我们来看看它的典型应用场景。

![](img/e05190571ec5437d7f7a881b1e1e0f3f_8.png)

以下是单例模式常见的两种应用场景：

1.  **资源共享场景**：避免由于资源操作导致的性能损耗。例如，日志文件管理器、应用配置类。这些资源在系统中只需要一份，多处共享。
2.  **控制资源场景**：方便资源之间的互相通信。例如，线程池、数据库连接池、缓存系统等。这些资源管理器需要统一调度和状态维护。

![](img/e05190571ec5437d7f7a881b1e1e0f3f_10.png)

## 总结

![](img/e05190571ec5437d7f7a881b1e1e0f3f_11.png)

本节课我们一起学习了单例模式。我们首先明确了它的定义——确保一个类只有一个实例并提供全局访问。然后，我们探讨了其核心实现步骤，并简要介绍了几种主要的实现方式及其特点。最后，我们分析了单例模式在资源共享和控制资源两类场景下的实际应用。掌握单例模式，是理解更复杂设计模式和提高代码设计能力的重要一步。