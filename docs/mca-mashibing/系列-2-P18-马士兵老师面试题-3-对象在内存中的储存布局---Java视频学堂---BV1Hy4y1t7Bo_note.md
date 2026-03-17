# Java面试精讲：P18：对象在内存中的存储布局 🧠

在本节课中，我们将要学习Java对象在内存中的具体存储布局。这是面试中的高频考点，理解它对于掌握Java底层原理至关重要。我们将从普通对象和数组对象两种情况入手，详细拆解其组成部分，并通过实验进行验证。

## 普通对象的内存布局

上一节我们介绍了学习对象内存布局的重要性，本节中我们来看看普通对象的具体结构。普通对象在内存中的布局可以分为四个部分。

以下是普通对象内存布局的四个组成部分：

1.  **Mark Word**
    这部分占8个字节。它包含了对象的运行时数据，如哈希码、GC分代年龄、锁状态标志等。

2.  **Class Pointer（类型指针）**
    这部分指向对象所属的类（Class）元数据。在开启指针压缩（默认）的情况下，它占4个字节；关闭压缩时，占8个字节。例如，`new T()` 创建的对象，其Class Pointer指向 `T.class`。

3.  **Instance Data（实例数据）**
    这部分存储对象中定义的各种类型的成员变量（字段）。例如，类中有一个 `int age` 成员，其值就存储在这里。

4.  **Padding（对齐填充）**
    这部分不是必然存在的。HotSpot虚拟机要求对象起始地址必须是8字节的整数倍。因此，当对象前三个部分的总大小不是8的倍数时，就需要通过对齐填充来补全。

**对象大小计算公式（简化版）**：
`对象大小 ≈ Mark Word (8) + Class Pointer (4/8) + ∑(成员变量大小) + Padding`

## 使用JOL工具查看对象布局

理解了理论结构后，我们来看看如何实际观察一个对象在内存中的布局。我们可以借助OpenJDK提供的工具库JOL（Java Object Layout）。

以下是使用JOL查看对象布局的示例代码：

```java
// 引入JOL库后，可以这样使用
public class TestLayout {
    public static void main(String[] args) {
        T t = new T();
        // 解析并打印对象t的内存布局
        String layout = ClassLayout.parseInstance(t).toPrintable();
        System.out.println(layout);
    }
}
```

运行上述代码，会输出类似以下内容，清晰地展示了对象的各个部分（Mark Word, Class Pointer等）及其占用空间。

## 经典面试题解析

掌握了基本结构后，我们现在可以解答一些常见的面试题。

**问题一：`Object o = new Object();` 在内存中占多少字节？**

根据内存布局分析：
*   Mark Word: 8字节
*   Class Pointer（默认压缩开启）: 4字节
*   Instance Data: `Object`类无实例变量，0字节
*   前两部分总和为12字节，不是8的倍数，需要Padding 4字节。

因此，总大小为 **16字节**。

**问题二：如果类`T`中包含 `int a, int b, boolean flag, String s = “hello”;` 成员，其对象占多少字节？**

我们来逐步计算（默认开启压缩）：
1.  Mark Word: 8字节
2.  Class Pointer: 4字节
3.  Instance Data:
    *   `int a`: 4字节
    *   `int b`: 4字节
    *   `boolean flag`: 本身占1字节，但会进行内部对齐，通常按4字节计算
    *   `String s`: 这是一个引用（指针），压缩下占4字节
    *   实例数据小计：4 + 4 + 4 + 4 = 16字节
4.  前三个部分总和：8 + 4 + 16 = 28字节。
5.  28不是8的倍数，需要Padding 4字节，达到32字节。

因此，总大小为 **32字节**。需要特别注意，`String s` 存储的是指向常量池中`”hello”`字符串对象的引用（指针），而非字符串内容本身。

## 指针压缩详解

在刚才的计算中，我们反复提到了“指针压缩”。这是一个重要的优化特性。

**为什么需要指针压缩？**
在64位JVM上，一个原生指针本应占用8字节（64位）。但大多数应用并不需要那么大的寻址空间。为了节省内存，JDK默认开启了指针压缩（Compressed OOPs）。

![](img/a4e5da0733bbef32c72ff4bedebd3c7e_1.png)

**指针压缩影响哪些部分？**
1.  **Class Pointer**： 压缩后从8字节变为4字节。
2.  **对象引用字段**： 例如上面例子中的 `String s` 这类成员变量，压缩后引用占4字节。

![](img/a4e5da0733bbef32c72ff4bedebd3c7e_3.png)

我们可以通过JVM参数控制指针压缩：
*   `-XX:+UseCompressedOops`： 开启压缩（默认）。
*   `-XX:-UseCompressedOops`： 关闭压缩。

关闭压缩后，Class Pointer和普通对象引用都将占用8字节，对象整体大小会显著增加。

## 数组对象的内存布局

上一节我们详细分析了普通对象，本节中我们来看看数组对象的布局有何不同。数组对象在内存中有一个额外的部分用于存储数组长度。

以下是数组对象的内存布局：

![](img/a4e5da0733bbef32c72ff4bedebd3c7e_5.png)

1.  **Mark Word**： 与普通对象相同，8字节。
2.  **Class Pointer**： 与普通对象相同，4或8字节。
3.  **Array Length（数组长度）**： 占4字节，存储数组的长度值。
4.  **Array Data（数组数据）**： 存储数组的实际元素，长度由数组长度和元素类型决定。
5.  **Padding（对齐填充）**： 与普通对象规则相同，保证整体大小为8的倍数。

例如，一个 `new int[3]` 的数组，在开启压缩的情况下，其大小计算为：8(Mark Word) + 4(Class Pointer) + 4(Array Length) + 3*4(Array Data) = 28字节。由于28不是8的倍数，需要填充4字节，最终大小为 **32字节**。

## 总结

本节课中我们一起学习了Java对象在内存中的存储布局。关键点总结如下：
*   普通对象由 **Mark Word、Class Pointer、Instance Data、Padding** 四部分组成。
*   数组对象相比普通对象多了一个 **Array Length** 部分。
*   **指针压缩（Compressed OOPs）** 是JVM为节省内存做的优化，默认开启，它影响Class Pointer和对象引用字段的大小。
*   对象的大小必须满足 **8字节对齐**，不足部分由Padding补全。
*   可以使用 **JOL（Java Object Layout）** 工具库来实际查看和分析对象的内存布局。

![](img/a4e5da0733bbef32c72ff4bedebd3c7e_7.png)

![](img/a4e5da0733bbef32c72ff4bedebd3c7e_9.png)

理解这些底层细节，不仅能帮助你应对面试中关于对象内存占用的题目，更能加深对Java虚拟机内存管理的认识。