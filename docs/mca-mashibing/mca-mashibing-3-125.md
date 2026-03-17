# 125：第三天课前复习与答疑 🧠

在本节课中，我们将回顾上一讲的核心内容，并针对同学们提出的问题进行详细解答。我们将重点探讨类加载器的双亲委派机制、如何自定义类加载器，以及如何打破双亲委派机制以实现热部署等高级概念。

![](img/cdce18a2bd15f6e8e59864aef5c7a41f_1.png)

![](img/cdce18a2bd15f6e8e59864aef5c7a41f_3.png)

## 课程回顾与衔接

![](img/cdce18a2bd15f6e8e59864aef5c7a41f_5.png)

![](img/cdce18a2bd15f6e8e59864aef5c7a41f_7.png)

上一节我们介绍了类加载到内存中的主要过程，并重点讲解了**双亲委派机制**。本节中，我们将首先回顾这些核心概念，然后深入探讨几个遗留问题。

![](img/cdce18a2bd15f6e8e59864aef5c7a41f_9.png)

![](img/cdce18a2bd15f6e8e59864aef5c7a41f_11.png)

![](img/cdce18a2bd15f6e8e59864aef5c7a41f_12.png)

![](img/cdce18a2bd15f6e8e59864aef5c7a41f_14.png)

![](img/cdce18a2bd15f6e8e59864aef5c7a41f_16.png)

![](img/cdce18a2bd15f6e8e59864aef5c7a41f_17.png)

一个类被加载到内存中，主要经历以下几个步骤：
1.  **Loading（加载）**
2.  **Linking（链接）**，此步骤又细分为：
    *   Verification（验证）
    *   Preparation（准备）
    *   Resolution（解析）
3.  **Initializing（初始化）**

![](img/cdce18a2bd15f6e8e59864aef5c7a41f_18.png)

![](img/cdce18a2bd15f6e8e59864aef5c7a41f_20.png)

![](img/cdce18a2bd15f6e8e59864aef5c7a41f_22.png)

![](img/cdce18a2bd15f6e8e59864aef5c7a41f_24.png)

![](img/cdce18a2bd15f6e8e59864aef5c7a41f_26.png)

![](img/cdce18a2bd15f6e8e59864aef5c7a41f_28.png)

上节课我们重点讲解了 **Loading** 阶段和 **类加载器（ClassLoader）**。

![](img/cdce18a2bd15f6e8e59864aef5c7a41f_30.png)

![](img/cdce18a2bd15f6e8e59864aef5c7a41f_32.png)

![](img/cdce18a2bd15f6e8e59864aef5c7a41f_34.png)

## 双亲委派机制回顾 🔄

![](img/cdce18a2bd15f6e8e59864aef5c7a41f_36.png)

![](img/cdce18a2bd15f6e8e59864aef5c7a41f_38.png)

![](img/cdce18a2bd15f6e8e59864aef5c7a41f_40.png)

![](img/cdce18a2bd15f6e8e59864aef5c7a41f_42.png)

**双亲委派机制** 是类加载器的默认工作模型。其核心流程如下：

![](img/cdce18a2bd15f6e8e59864aef5c7a41f_44.png)

![](img/cdce18a2bd15f6e8e59864aef5c7a41f_46.png)

![](img/cdce18a2bd15f6e8e59864aef5c7a41f_48.png)

![](img/cdce18a2bd15f6e8e59864aef5c7a41f_50.png)

![](img/cdce18a2bd15f6e8e59864aef5c7a41f_52.png)

1.  当一个类加载器收到加载类的请求时，它首先不会自己去加载，而是将这个请求**委托给父类加载器**去完成。
2.  这个“父”关系并非继承关系，而是每个 `ClassLoader` 对象内部维护的一个 `parent` 成员变量所指定的代理关系。
3.  如果父类加载器可以完成加载，则成功返回。如果父类加载器无法完成，则会继续向上委托，直至顶层的启动类加载器（Bootstrap ClassLoader）。
4.  如果所有父类加载器都无法加载，才会由自己尝试加载。如果自己也无法加载，则会抛出 `ClassNotFoundException`。

![](img/cdce18a2bd15f6e8e59864aef5c7a41f_54.png)

![](img/cdce18a2bd15f6e8e59864aef5c7a41f_56.png)

![](img/cdce18a2bd15f6e8e59864aef5c7a41f_58.png)

其核心逻辑体现在 `ClassLoader.loadClass()` 方法的源码中，该方法实现了“向上委托，向下查找”的链条。

## 自定义类加载器 💻

![](img/cdce18a2bd15f6e8e59864aef5c7a41f_60.png)

![](img/cdce18a2bd15f6e8e59864aef5c7a41f_62.png)

![](img/cdce18a2bd15f6e8e59864aef5c7a41f_64.png)

![](img/cdce18a2bd15f6e8e59864aef5c7a41f_66.png)

![](img/cdce18a2bd15f6e8e59864aef5c7a41f_68.png)

![](img/cdce18a2bd15f6e8e59864aef5c7a41f_70.png)

![](img/cdce18a2bd15f6e8e59864aef5c7a41f_71.png)

上一节我们还学习了如何自定义类加载器。自定义类加载器通常遵循以下步骤：

![](img/cdce18a2bd15f6e8e59864aef5c7a41f_73.png)

![](img/cdce18a2bd15f6e8e59864aef5c7a41f_75.png)

![](img/cdce18a2bd15f6e8e59864aef5c7a41f_77.png)

![](img/cdce18a2bd15f6e8e59864aef5c7a41f_79.png)

以下是自定义类加载器的关键点：
*   继承 `java.lang.ClassLoader` 类或其子类。
*   重写 `findClass(String name)` 方法。这是模板方法设计模式的应用，`loadClass` 方法会调用 `findClass`。
*   在 `findClass` 方法中，实现从特定位置（如文件系统、网络）读取类字节码的逻辑，并调用 `defineClass` 方法将其转换为 `Class` 对象。

![](img/cdce18a2bd15f6e8e59864aef5c7a41f_81.png)

![](img/cdce18a2bd15f6e8e59864aef5c7a41f_82.png)

![](img/cdce18a2bd15f6e8e59864aef5c7a41f_84.png)

![](img/cdce18a2bd15f6e8e59864aef5c7a41f_86.png)

![](img/cdce18a2bd15f6e8e59864aef5c7a41f_88.png)

![](img/cdce18a2bd15f6e8e59864aef5c7a41f_89.png)

通过这种方式自定义的类加载器，**不会打破双亲委派机制**，因为其核心委托逻辑仍在父类的 `loadClass` 方法中。

![](img/cdce18a2bd15f6e8e59864aef5c7a41f_91.png)

![](img/cdce18a2bd15f6e8e59864aef5c7a41f_93.png)

![](img/cdce18a2bd15f6e8e59864aef5c7a41f_95.png)

## 问题解答：如何指定父加载器？ 🎯

![](img/cdce18a2bd15f6e8e59864aef5c7a41f_97.png)

![](img/cdce18a2bd15f6e8e59864aef5c7a41f_99.png)

有同学提问：类加载器的 `parent` 是如何指定的？

实际上，指定方式非常简单。每个 `ClassLoader` 都有一个 `parent` 成员变量。在自定义类加载器时，可以通过其构造方法来指定父加载器。

![](img/cdce18a2bd15f6e8e59864aef5c7a41f_101.png)

![](img/cdce18a2bd15f6e8e59864aef5c7a41f_103.png)

![](img/cdce18a2bd15f6e8e59864aef5c7a41f_104.png)

![](img/cdce18a2bd15f6e8e59864aef5c7a41f_106.png)

**示例代码：**
```java
public class MyClassLoader extends ClassLoader {
    // 指定父加载器为自定义的 MSBClassLoader
    public MyClassLoader() {
        super(new MSBClassLoader()); // 调用父类构造方法，传入指定的父加载器
    }
    // ... 其他代码
}
```

![](img/cdce18a2bd15f6e8e59864aef5c7a41f_107.png)

![](img/cdce18a2bd15f6e8e59864aef5c7a41f_109.png)

![](img/cdce18a2bd15f6e8e59864aef5c7a41f_111.png)

![](img/cdce18a2bd15f6e8e59864aef5c7a41f_113.png)

如果创建自定义类加载器时没有显式指定 `parent`，那么它的父加载器默认是**系统类加载器（AppClassLoader）**。这可以在 `ClassLoader` 的无参构造方法源码中得到验证，其内部调用了 `getSystemClassLoader()` 方法。

![](img/cdce18a2bd15f6e8e59864aef5c7a41f_114.png)

![](img/cdce18a2bd15f6e8e59864aef5c7a41f_116.png)

![](img/cdce18a2bd15f6e8e59864aef5c7a41f_118.png)

## 问题深入：打破双亲委派机制 ⚡

![](img/cdce18a2bd15f6e8e59864aef5c7a41f_120.png)

双亲委派机制并非不可打破。在某些特定场景下，需要绕过这个机制。

**如何打破？**
由于双亲委派逻辑固化在 `ClassLoader.loadClass()` 方法中，因此要打破它，就必须**重写 `loadClass()` 方法**，而不是仅仅重写 `findClass()`。在新的 `loadClass` 实现中，可以改变“先委托父加载器”的默认行为。

**为何要打破？**
在周志明老师的《深入理解Java虚拟机》一书中提到了几种情况，其中一种典型场景是**Web容器（如Tomcat）的热部署**。

![](img/cdce18a2bd15f6e8e59864aef5c7a41f_122.png)

考虑以下场景：一个Tomcat服务器中部署了两个Web应用（WebApp A和WebApp B）。它们都使用了同一个类库的不同版本（例如，A用 `commons-lang 2.0`，B用 `commons-lang 3.0`）。如果使用标准的双亲委派机制，先加载的版本会被所有应用共享，后加载的同名类将被忽略，这无法满足隔离需求。

![](img/cdce18a2bd15f6e8e59864aef5c7a41f_124.png)

![](img/cdce18a2bd15f6e8e59864aef5c7a41f_126.png)

因此，Tomcat为**每个Web应用都创建了独立的类加载器（WebAppClassLoader）**。这些类加载器重写了 `loadClass` 方法，在加载自己Web应用目录下的类时，会优先自己加载，而不是先委托给父加载器（SharedClassLoader），从而实现了应用的类隔离。当需要热更新时，Tomcat会直接丢弃整个Web应用的类加载器实例，然后创建一个新的并重新加载所有类。

![](img/cdce18a2bd15f6e8e59864aef5c7a41f_128.png)

![](img/cdce18a2bd15f6e8e59864aef5c7a41f_130.png)

![](img/cdce18a2bd15f6e8e59864aef5c7a41f_132.png)

![](img/cdce18a2bd15f6e8e59864aef5c7a41f_134.png)

**代码演示概念：**
以下是一个简化示例，展示了通过重写 `loadClass` 实现“每次加载都是新类”的效果，这是热加载的基本思想。

![](img/cdce18a2bd15f6e8e59864aef5c7a41f_136.png)

![](img/cdce18a2bd15f6e8e59864aef5c7a41f_137.png)

![](img/cdce18a2bd15f6e8e59864aef5c7a41f_139.png)

```java
public class MyClassLoader extends ClassLoader {
    @Override
    protected Class<?> loadClass(String name, boolean resolve) throws ClassNotFoundException {
        // 1. 自定义查找类字节码的逻辑（例如，从特定文件夹）
        File f = new File("path/to/classes/", name.replace(".", "/").concat(".class"));
        if (!f.exists()) {
            // 2. 如果找不到，再委托给父加载器
            return super.loadClass(name, resolve);
        }
        try {
            // 3. 找到则自己加载，不检查是否已加载过
            byte[] bytes = Files.readAllBytes(f.toPath());
            return defineClass(name, bytes, 0, bytes.length);
        } catch (IOException e) {
            throw new ClassNotFoundException("Failed to load class: " + name, e);
        }
    }
}

![](img/cdce18a2bd15f6e8e59864aef5c7a41f_141.png)

![](img/cdce18a2bd15f6e8e59864aef5c7a41f_143.png)

![](img/cdce18a2bd15f6e8e59864aef5c7a41f_144.png)

![](img/cdce18a2bd15f6e8e59864aef5c7a41f_146.png)

![](img/cdce18a2bd15f6e8e59864aef5c7a41f_148.png)

// 使用方式
public class TestHotLoad {
    public static void main(String[] args) throws Exception {
        MyClassLoader loader1 = new MyClassLoader();
        Class<?> c1 = loader1.loadClass("com.example.Hello");
        
        // 模拟更新后，使用全新的类加载器实例
        MyClassLoader loader2 = new MyClassLoader();
        Class<?> c2 = loader2.loadClass("com.example.Hello");
        
        System.out.println(c1 == c2); // 输出 false，说明是两个不同的Class对象
        // 如果Hello类的代码被修改过，c2就是新版本
    }
}
```

![](img/cdce18a2bd15f6e8e59864aef5c7a41f_150.png)

![](img/cdce18a2bd15f6e8e59864aef5c7a41f_152.png)

## 总结 📚

![](img/cdce18a2bd15f6e8e59864aef5c7a41f_154.png)

![](img/cdce18a2bd15f6e8e59864aef5c7a41f_156.png)

本节课中我们一起学习了：
1.  **回顾了类加载过程**和**双亲委派机制**的核心原理。
2.  解答了如何通过构造方法**指定类加载器的父加载器**。
3.  深入探讨了**打破双亲委派机制**的必要性和方法，即通过重写 `loadClass()` 方法。
4.  以 **Tomcat的Web应用隔离和热部署** 为例，说明了打破双亲委派机制的实际应用场景，并通过简化代码演示了其基本实现思路。

![](img/cdce18a2bd15f6e8e59864aef5c7a41f_158.png)

![](img/cdce18a2bd15f6e8e59864aef5c7a41f_160.png)

理解这些内容，有助于我们更深入地把握JVM的类加载模型，并为理解复杂框架（如Tomcat、OSGi）的工作原理打下基础。对于初学者，掌握双亲委派和自定义类加载器是重点，打破双亲委派可作为扩展知识了解。