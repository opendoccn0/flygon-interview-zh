# 124：第二天课后总结 📚

![](img/da6c3b69663f6f58d69ede7ceba13dfb_0.png)

在本节课中，我们将回顾JVM第二天的核心知识点，包括双亲委派机制、类加载的触发条件、自定义类加载器的实现以及混合执行模式。内容将力求简单直白，便于初学者理解。

## 双亲委派机制回顾 🔄

![](img/da6c3b69663f6f58d69ede7ceba13dfb_2.png)

上一节我们介绍了类加载的基本概念，本节我们来详细回顾双亲委派机制。

双亲委派机制主要出于安全考虑。其过程是“向上查找，向下委托”。具体来说，当一个类加载器收到加载请求时，它首先不会自己尝试加载，而是将这个请求委托给父类加载器去完成。只有当父类加载器无法完成加载时，子加载器才会尝试自己去加载。

## 类加载的触发条件 📥

接下来，我们看看类在什么情况下会被加载。以下是触发类加载的5种情况，这些情况在《深入理解Java虚拟机》一书中有详细列出：

1.  遇到 `new`、`getstatic`、`putstatic` 或 `invokestatic` 这四条字节码指令时。
2.  使用 `java.lang.reflect` 包的方法对类进行反射调用时。
3.  当初始化一个类时，如果其父类还未初始化，则需要先触发其父类的初始化。
4.  虚拟机启动时，用户需要指定一个要执行的主类（包含 `main()` 方法的那个类），虚拟机会先初始化这个主类。
5.  当使用 JDK 7 及以后版本的语言特性（动态语言支持）时，如果一个 `java.lang.invoke.MethodHandle` 实例最后的解析结果为 `REF_getStatic`、`REF_putStatic`、`REF_invokeStatic` 的方法句柄，并且这个方法句柄对应的类没有进行过初始化，则需要先触发其初始化。

## 自定义类加载器实现 🛠️

理解了类加载的机制后，我们来看看如何实现一个自定义的类加载器。这需要理解 `ClassLoader` 的 `loadClass` 方法流程。

`loadClass` 方法的核心流程如下：
1.  首先调用 `findLoadedClass` 方法检查该类是否已被加载。
2.  如果未被加载，则调用父加载器的 `loadClass` 方法。
3.  如果父加载器无法加载，则调用本加载器的 `findClass` 方法去查找类。

![](img/da6c3b69663f6f58d69ede7ceba13dfb_4.png)

自定义类加载器最简单的方法是继承 `ClassLoader` 类，然后重写 `findClass` 方法。在该方法内部，通常会使用 `defineClass` 方法将二进制的字节流转换成为一个 `Class` 对象。

![](img/da6c3b69663f6f58d69ede7ceba13dfb_5.png)

使用自定义加载器可以实现类文件的加密，或者加载特定格式的类文件。

![](img/da6c3b69663f6f58d69ede7ceba13dfb_7.png)

**示例代码框架：**
```java
public class MyClassLoader extends ClassLoader {
    @Override
    protected Class<?> findClass(String name) throws ClassNotFoundException {
        // 1. 根据类名获取类的字节码数组（byte[]）
        // 2. 调用 defineClass(className, byteArray, 0, byteArray.length) 将字节数组转换为Class对象
        // 3. 返回Class对象
    }
}
```

## 混合执行模式 ⚙️

最后，我们探讨了JVM的混合执行模式，即解释执行与即时编译（JIT）编译执行相结合的方式。

解释执行是逐条读取并执行字节码。即时编译则是将热点代码（被频繁执行的代码）编译成本地机器码，以提高执行效率。

检测热点代码的参数是 `-XX:CompileThreshold`。其默认值通常是 **10000**，即一个方法被调用达到一定次数（如1万次）后，会被JIT编译器认定为热点代码并进行编译优化。

![](img/da6c3b69663f6f58d69ede7ceba13dfb_9.png)

---

本节课中我们一起学习了JVM类加载的核心机制。我们回顾了双亲委派模型的安全设计，明确了触发类加载的五种场景，掌握了通过重写 `findClass` 方法实现自定义类加载器的步骤，并了解了JVM通过混合执行模式来平衡启动速度与运行效率的策略。下节课我们将深入讲解类的链接（Linking）与初始化（Initializing）过程。