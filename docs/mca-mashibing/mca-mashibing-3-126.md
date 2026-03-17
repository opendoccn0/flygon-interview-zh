# 126：初始化 🧠

在本节课中，我们将要学习JVM类加载过程中的Linking（链接）阶段，特别是其中的Verification（验证）、Preparation（准备）和Resolution（解析）步骤。我们会通过具体的代码示例，深入理解静态变量赋默认值与赋初始值的区别，以及对象实例化的类似过程。

---

![](img/86b398f72d5d80cf216cfcd381f4af33_1.png)

## 系列 3：P126：Linking阶段详解 🔗

![](img/86b398f72d5d80cf216cfcd381f4af33_2.png)

![](img/86b398f72d5d80cf216cfcd381f4af33_4.png)

上一节我们介绍了Loading（加载）阶段，本节中我们来看看Linking（链接）阶段。Linking阶段分为三个步骤。

![](img/86b398f72d5d80cf216cfcd381f4af33_6.png)

### Verification（验证）

![](img/86b398f72d5d80cf216cfcd381f4af33_8.png)

Verification这一步相对简单。它的作用是检验刚刚加载进内存的Class文件是否符合JVM规范。例如，检查文件开头的魔数（Magic Number）是否为`0xCAFEBABE`。如果文件格式不对或被篡改，JVM将停止后续处理。这一步在面试中很少被深入提问。

### Preparation（准备）与Initialization（初始化）

接下来是Preparation（准备）阶段，这是必须掌握的核心步骤。它的主要任务是：**为类的静态成员变量分配内存并设置默认初始值**。

以下是各种类型的默认值：
*   `int` -> `0`
*   `long` -> `0L`
*   `double` -> `0.0`
*   引用类型 -> `null`

请注意，Preparation阶段设置的是**默认值**，而非我们在代码中编写的**初始值**。为静态变量赋予代码中指定的初始值，是在下一个阶段——Initialization（初始化）中完成的。

Initialization阶段会执行类的初始化代码（即`<clinit>()`方法），为静态变量赋予我们定义的初始值。

![](img/86b398f72d5d80cf216cfcd381f4af33_10.png)

![](img/86b398f72d5d80cf216cfcd381f4af33_12.png)

为了清晰地区分这两个阶段，我们来看一道经典的面试题。

#### 示例分析：静态变量赋值顺序

以下代码演示了Preparation和Initialization的执行顺序。

![](img/86b398f72d5d80cf216cfcd381f4af33_14.png)

```java
public class T {
    private static int count = 2; // 初始值
    private static T t = new T(); // 初始值

    private T() {
        count++;
    }

    public static void main(String[] args) {
        System.out.println(T.count);
    }
}
```

**程序执行流程分析：**
1.  **Loading & Verification**: 加载并验证T.class。
2.  **Preparation**: 为静态变量分配内存并赋默认值。此时 `count = 0`, `t = null`。
3.  **Initialization**: 执行类初始化代码，按顺序为静态变量赋初始值。
    *   首先执行 `count = 2`，此时 `count` 变为 `2`。
    *   然后执行 `t = new T()`，这会调用构造方法，导致 `count++`。因此 `count` 最终变为 `3`。
    **程序输出结果为：3**

如果我们调换静态变量声明的顺序：

```java
public class T {
    private static T t = new T(); // 初始值
    private static int count = 2; // 初始值

    private T() {
        count++;
    }

    public static void main(String[] args) {
        System.out.println(T.count);
    }
}
```

**程序执行流程分析：**
1.  **Preparation**: 同样，`count = 0`, `t = null`。
2.  **Initialization**: 按顺序执行初始化代码。
    *   首先执行 `t = new T()`，调用构造方法。此时 `count` 的默认值是 `0`，`count++` 后变为 `1`。
    *   然后执行 `count = 2`，将 `count` 的值覆盖为 `2`。
    **程序输出结果变为：2**

这道题清晰地展示了 **Preparation（赋默认值）** 和 **Initialization（赋初始值）** 是两个独立的阶段，且初始化代码是按源码中的顺序执行的。

### Resolution（解析）

最后是Resolution（解析）阶段。它的作用是将常量池中的**符号引用（Symbolic References）**替换为**直接引用（Direct References）**。

简单来说，在Class文件的常量池中，类、方法、字段的名称都是以字符串形式（符号）存储的，例如 `java/lang/Object`。解析阶段就是根据这些字符串找到它们在内存中的实际地址，并将引用指向该地址。这个过程与多态、动态绑定等机制密切相关，但在面试中通常不会深入追问细节。

![](img/86b398f72d5d80cf216cfcd381f4af33_16.png)

---

![](img/86b398f72d5d80cf216cfcd381f4af33_18.png)

## 对象实例化的两步过程 🏗️

![](img/86b398f72d5d80cf216cfcd381f4af33_20.png)

理解了类的初始化过程后，我们来看看单个对象的实例化，它也有一个类似的两步过程。

对于一个包含实例变量的类：
```java
public class T {
    private int m = 8; // 实例变量初始值
}
```
当我们执行 `new T()` 时，过程如下：
1.  **申请内存并赋默认值**：JVM为对象分配内存，然后为所有实例变量赋予**默认值**（此时 `m = 0`）。
2.  **调用构造方法赋初始值**：执行构造方法（包括实例变量初始化语句和构造器代码），为变量赋予**代码中定义的初始值**（此时 `m = 8`）。

这与类的静态变量处理流程（先Preparation默认值，后Initialization初始值）在概念上是相似的。

---

## 核心概念总结 📝

本节课中我们一起学习了JVM链接（Linking）阶段的核心过程：

![](img/86b398f72d5d80cf216cfcd381f4af33_22.png)

1.  **Verification（验证）**：校验Class文件的格式和安全性。
2.  **Preparation（准备）**：为**静态变量**分配内存并设置**类型默认值**（如0、null）。
    *   公式：`static Type variable;` -> 在Preparation阶段被设为 `Type` 的默认值。
3.  **Initialization（初始化）**：执行 `<clinit>()` 方法，为**静态变量**赋予**代码中定义的初始值**。
    *   关键：初始化代码按源码顺序执行。
4.  **Resolution（解析）**：将常量池中的符号引用转换为直接引用。
5.  **对象实例化类比**：`new Object()` 也隐含两步——分配内存/赋默认值，然后调用构造方法/赋初始值。

![](img/86b398f72d5d80cf216cfcd381f4af33_24.png)

理解 **Preparation（默认值）** 和 **Initialization（初始值）** 的区别，是掌握JVM类加载机制的关键。虽然示例中的编码方式（在静态初始化中调用构造方法）并不符合良好的编程实践，但它能有效地揭示底层原理。