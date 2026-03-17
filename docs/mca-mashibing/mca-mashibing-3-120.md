# 120：自定义类加载器实现详解 🔧

![](img/572ef9fe257efa5dd4bccbba1925a352_1.png)

![](img/572ef9fe257efa5dd4bccbba1925a352_3.png)

在本节课中，我们将学习如何实现一个自定义的类加载器。我们将从继承`ClassLoader`类开始，重点讲解如何重写`findClass`方法，并利用`defineClass`方法将二进制字节流转换为`Class`对象。通过一个具体的代码示例，你将清晰地理解自定义类加载器的工作流程和实际应用。

![](img/572ef9fe257efa5dd4bccbba1925a352_5.png)

---

![](img/572ef9fe257efa5dd4bccbba1925a352_7.png)

![](img/572ef9fe257efa5dd4bccbba1925a352_9.png)

## 自定义类加载器的实现方式

![](img/572ef9fe257efa5dd4bccbba1925a352_10.png)

![](img/572ef9fe257efa5dd4bccbba1925a352_12.png)

上一节我们介绍了类加载器的双亲委派机制，本节中我们来看看如何具体实现一个自定义的类加载器。

![](img/572ef9fe257efa5dd4bccbba1925a352_14.png)

![](img/572ef9fe257efa5dd4bccbba1925a352_16.png)

实现自定义类加载器有多种方式，最简单的一种是继承`ClassLoader`类。通过分析可知，你只需要做一件事：重写它的`findClass`方法即可。

![](img/572ef9fe257efa5dd4bccbba1925a352_18.png)

以下是实现自定义类加载器的核心步骤：

![](img/572ef9fe257efa5dd4bccbba1925a352_20.png)

1.  **继承`ClassLoader`类**：创建一个新的类，并让它继承自`java.lang.ClassLoader`。
2.  **重写`findClass`方法**：在这个方法中，你需要完成从指定位置（如文件系统）读取类字节码，并将其转换为`Class`对象的过程。
3.  **使用`defineClass`方法**：这是`ClassLoader`提供的一个辅助方法，用于将字节数组转换为`Class`类的对象。

## 代码实现解析

![](img/572ef9fe257efa5dd4bccbba1925a352_22.png)

![](img/572ef9fe257efa5dd4bccbba1925a352_24.png)

让我们通过一段示例代码来具体分析实现过程。

![](img/572ef9fe257efa5dd4bccbba1925a352_26.png)

```java
public class MyClassLoader extends ClassLoader {
    @Override
    protected Class<?> findClass(String name) throws ClassNotFoundException {
        // 1. 根据类名构造文件路径
        File f = new File("C:/test/", name.replace(".", "/").concat(".class"));
        
        try {
            // 2. 将.class文件读取为字节数组
            FileInputStream fis = new FileInputStream(f);
            ByteArrayOutputStream baos = new ByteArrayOutputStream();
            int b = 0;
            while ((b = fis.read()) != -1) {
                baos.write(b);
            }
            byte[] bytes = baos.toByteArray();
            fis.close();
            baos.close();
            
            // 3. 调用defineClass生成Class对象
            return defineClass(name, bytes, 0, bytes.length);
        } catch (Exception e) {
            throw new ClassNotFoundException("Failed to load class: " + name, e);
        }
    }
}
```

![](img/572ef9fe257efa5dd4bccbba1925a352_28.png)

![](img/572ef9fe257efa5dd4bccbba1925a352_30.png)

**代码逻辑分解：**

*   **路径构造**：`name.replace(".", "/").concat(".class")` 将类似 `com.mashibing.jvm.Hello` 的类名转换为文件系统路径 `com/mashibing/jvm/Hello.class`。
*   **读取字节码**：通过`FileInputStream`和`ByteArrayOutputStream`将`.class`文件内容完整读入一个字节数组`bytes`。
*   **定义类**：调用父类的`defineClass(String name, byte[] b, int off, int len)`方法。该方法接收类名、字节数组、起始偏移量和长度作为参数，在JVM内部创建并返回对应的`Class`对象。

![](img/572ef9fe257efa5dd4bccbba1925a352_32.png)

![](img/572ef9fe257efa5dd4bccbba1925a352_34.png)

## 如何使用自定义类加载器

![](img/572ef9fe257efa5dd4bccbba1925a352_36.png)

实现自定义类加载器后，以下是它的使用方法。

![](img/572ef9fe257efa5dd4bccbba1925a352_38.png)

```java
public class TestMyClassLoader {
    public static void main(String[] args) throws Exception {
        // 1. 实例化自定义类加载器
        MyClassLoader loader = new MyClassLoader();
        
        // 2. 使用它加载指定类
        Class<?> c = loader.loadClass("com.mashibing.jvm.Hello");
        
        // 3. 通过反射创建对象并调用方法
        Object obj = c.newInstance();
        Method m = c.getMethod("sayHello");
        m.invoke(obj); // 输出：Hello JVM
        
        // 4. 查看类加载器关系
        System.out.println(c.getClassLoader()); // 输出：MyClassLoader
        System.out.println(c.getClassLoader().getParent()); // 输出：AppClassLoader
    }
}
```

## 加载过程的双亲委派回顾

现在，让我们结合双亲委派模型，回顾一下上述代码中`loader.loadClass("com.mashibing.jvm.Hello")`的完整过程：

1.  **委派父加载器**：`MyClassLoader`首先将加载请求委派给它的父加载器（即`AppClassLoader`）。
2.  **父加载器尝试**：`AppClassLoader`会检查自己的加载路径（通常是classpath）。由于我们的`.class`文件在`C:/test/`下，不在classpath中，因此它找不到该类。
3.  **继续向上委派**：`AppClassLoader`继续将请求委派给它的父加载器`ExtClassLoader`，`ExtClassLoader`同样找不到，最终委派到`BootstrapClassLoader`。
4.  **父加载器失败**：`BootstrapClassLoader`也无法在其负责的`JRE/lib`等核心路径中找到该类，于是加载失败，将控制权返回给子加载器。
5.  **自定义加载器执行**：当所有父加载器都无法完成加载时，最初的`MyClassLoader`开始尝试。它调用自己的`findClass`方法。
6.  **`findClass`工作**：在我们的`findClass`方法中，程序成功在`C:/test/com/mashibing/jvm/Hello.class`路径下找到了字节码文件，读取后调用`defineClass`方法，成功创建了`Class`对象并返回。

这个过程完美体现了 **“双亲委派”** 和 **“自定义加载”** 的结合：优先由父加载器尝试，父加载器力所不及时，才由自定义加载器出手。

![](img/572ef9fe257efa5dd4bccbba1925a352_40.png)

![](img/572ef9fe257efa5dd4bccbba1925a352_42.png)

---

![](img/572ef9fe257efa5dd4bccbba1925a352_44.png)

## 总结

![](img/572ef9fe257efa5dd4bccbba1925a352_46.png)

![](img/572ef9fe257efa5dd4bccbba1925a352_47.png)

本节课中我们一起学习了如何实现一个自定义的类加载器。核心要点是继承`ClassLoader`并重写`findClass`方法，在该方法中完成从特定位置读取字节码并通过`defineClass`方法定义类的过程。我们还通过示例代码演示了其用法，并结合双亲委派模型回顾了其加载流程。自定义类加载器是许多框架（如Spring、Tomcat）实现模块化加载、热部署等功能的基础，理解其原理对深入掌握JVM至关重要。