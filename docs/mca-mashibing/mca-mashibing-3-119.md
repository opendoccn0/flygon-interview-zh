# 119：自定义类加载器_1 🧠

在本节课中，我们将要学习如何自定义一个类加载器。理解自定义类加载器的关键在于阅读 `ClassLoader` 的源码，并掌握其核心方法 `loadClass` 和 `findClass` 的执行逻辑。通过本节课的学习，你将明白为何无法轻易改变类加载的委派机制，以及如何通过重写 `findClass` 方法来实现自定义的类加载逻辑。

## 加载类的基本方法

上一节我们介绍了类加载器的基本概念，本节中我们来看看如何使用现有的类加载器加载一个类。

想要将一个类加载到内存中，可以调用 `ClassLoader` 的 `loadClass` 方法。这个方法会从硬盘上找到对应的 `.class` 文件，将其加载到内存，并生成一个 `Class` 类的对象返回。

以下是加载类的一个小例子：

```java
ClassLoader loader = T05LoadClassByHand.class.getClassLoader();
Class clazz = loader.loadClass("com.mashibing.jvm.c2.T002ClassLoaderLevel");
System.out.println(clazz.getName());
```

这段代码首先获取了当前类的类加载器（通常是 `AppClassLoader`），然后调用其 `loadClass` 方法加载指定的类 `T002ClassLoaderLevel`。加载成功后，会返回该类的 `Class` 对象，通过 `getName()` 方法可以验证类名。

`ClassLoader` 不仅能加载类，还能加载其他资源，例如在项目中加载图片或配置文件。反射机制正是基于 `Class` 对象来访问类的二进制信息的。

## 何时需要自定义类加载器

理解了基本加载过程后，一个自然的问题是：我们什么时候需要自己去加载一个类呢？

以下是几个常见的需要自定义类加载器的场景：

*   **框架动态生成类**：例如 Spring 框架在生成动态代理类时，会使用自定义的类加载器将新生成的类加载到内存中。
*   **实现热部署**：在应用不重启的情况下替换类文件，需要自定义类加载器来重新加载修改后的类。
*   **加载非标准路径的类**：例如从网络、数据库或加密文件中加载类。
*   **实现类隔离**：在某些容器（如 Tomcat）中，为了隔离不同 Web 应用，每个应用会使用独立的类加载器。

## 深入 `loadClass` 方法源码

要理解如何自定义，我们必须先理解 `ClassLoader` 中 `loadClass` 方法的默认执行逻辑。这个方法实现了双亲委派模型。

`loadClass` 方法的执行步骤如下：

![](img/2e5c60c1a0c25cfbad36182704ed4195_1.png)

![](img/2e5c60c1a0c25cfbad36182704ed4195_2.png)

1.  **检查是否已加载**：首先，调用 `findLoadedClass(name)` 方法检查该类是否已经被加载过。如果已加载，则直接返回缓存的 `Class` 对象。
2.  **委派父加载器**：如果未被加载，且父加载器（`parent`）不为空，则递归调用父加载器的 `loadClass` 方法。这是一个自底向上的委派过程。
3.  **自行加载**：如果父加载器都无法加载（返回 `null`），则调用自身的 `findClass(name)` 方法来尝试加载。

这个流程的关键在于，`parent` 属性在 `ClassLoader` 中是 `final` 的，无法在运行时修改，从而保证了双亲委派机制的基础结构不可被破坏。

![](img/2e5c60c1a0c25cfbad36182704ed4195_4.png)

## 自定义类加载器的关键：`findClass` 方法

![](img/2e5c60c1a0c25cfbad36182704ed4195_6.png)

![](img/2e5c60c1a0c25cfbad36182704ed4195_8.png)

上一节我们介绍了 `loadClass` 的委派逻辑，本节中我们来看看实现自定义加载的核心——`findClass` 方法。

![](img/2e5c60c1a0c25cfbad36182704ed4195_9.png)

![](img/2e5c60c1a0c25cfbad36182704ed4195_11.png)

当 `loadClass` 方法执行到需要由自身加载时，它会调用 `findClass(String name)` 方法。在 `ClassLoader` 基类中，这个方法的默认实现仅仅是抛出一个 `ClassNotFoundException`。

```java
protected Class<?> findClass(String name) throws ClassNotFoundException {
    throw new ClassNotFoundException(name);
}
```

这个方法被声明为 `protected`，意味着它专为子类重写而设计。`URLClassLoader`、`ExtClassLoader` 和 `AppClassLoader` 都重写了这个方法，以实现从特定路径（如文件系统、JAR 包、网络）查找并定义类。

因此，**自定义一个类加载器，本质上就是继承 `ClassLoader` 类并重写其 `findClass` 方法**。你无需也不应该去重写已经固化双亲委派逻辑的 `loadClass` 方法。

![](img/2e5c60c1a0c25cfbad36182704ed4195_13.png)

## 总结

![](img/2e5c60c1a0c25cfbad36182704ed4195_15.png)

本节课中我们一起学习了自定义类加载器的基本原理。我们首先回顾了使用 `ClassLoader.loadClass()` 加载类的标准方式。然后，通过阅读源码，我们深入理解了 `loadClass` 方法内部实现的双亲委派机制，以及 `parent` 属性的不可变性。最后，我们找到了自定义类加载器的突破口：重写 `protected` 的 `findClass` 方法。在下一节课中，我们将动手实践，编写一个属于自己的类加载器。