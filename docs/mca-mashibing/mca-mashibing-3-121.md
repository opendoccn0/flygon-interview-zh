# 121：自定义类加载器与类加密 🔐

在本节课中，我们将要学习如何通过自定义类加载器来实现简单的类文件加密和解密。这是一个扩展性的趣味内容，旨在帮助你理解类加载器的灵活性，而非必须掌握的核心技能。

---

## 概述

Java的class文件很容易被反编译。如果你希望保护自己的代码，可以通过自定义类加载器来加载经过加密的class文件。本节将演示一个简单的加密和解密过程。

---

## 加密原理与实现

上一节我们介绍了类加载器的基本概念，本节中我们来看看如何利用它进行加密。

核心的加密和解密操作基于一个简单的二进制运算：**异或（XOR）**。其原理是，对同一个值进行两次异或运算，就能得到原始数据。

**公式**：`(data ^ seed) ^ seed = data`

以下是实现加密的步骤：
1.  读取原始class文件的每一个字节。
2.  将每个字节与一个预设的“种子”值进行异或运算。
3.  将运算后的字节写入一个新的文件（例如，后缀为 `.msbclass`）。

**代码示例（加密过程）**：
```java
// 假设 seed 是加密种子
byte seed = (byte) 0xb6; // 二进制 10110110
// 读取原始字节
byte originalByte = readFromFile();
// 进行异或加密
byte encryptedByte = (byte) (originalByte ^ seed);
// 写入加密文件
writeToFile(encryptedByte);
```

![](img/7a9c257f5ea688dcb2ae2db09af354d4_1.png)

通过这种方式，加密后的文件将不再是标准的、以 `cafebabe` 魔数开头的class文件，因此标准的类加载器无法直接加载它。

---

## 自定义类加载器进行解密

![](img/7a9c257f5ea688dcb2ae2db09af354d4_3.png)

既然标准类加载器无法加载加密文件，我们需要一个知道如何解密的类加载器。

以下是自定义类加载器的工作流程：
1.  在 `findClass` 方法中，定位到加密的 `.msbclass` 文件。
2.  读取该文件的每一个字节。
3.  使用相同的“种子”值对每个字节再次进行异或运算（即解密）。
4.  将解密后的字节数组传递给 `defineClass` 方法，从而定义出可用的Class对象。

**代码示例（解密过程）**：
```java
@Override
protected Class<?> findClass(String name) throws ClassNotFoundException {
    // 1. 根据类名找到加密文件
    File file = new File(classPath, name.replace(".", "/") + ".msbclass");
    // 2. 读取加密字节
    byte[] encryptedBytes = readFileToByteArray(file);
    // 3. 进行异或解密
    byte[] decryptedBytes = new byte[encryptedBytes.length];
    for (int i = 0; i < encryptedBytes.length; i++) {
        decryptedBytes[i] = (byte) (encryptedBytes[i] ^ seed);
    }
    // 4. 调用 defineClass 生成 Class 对象
    return defineClass(name, decryptedBytes, 0, decryptedBytes.length);
}
```

这样，只有知道加密种子和方法的自定义类加载器才能成功加载并运行这个类，从而在一定程度上保护了代码。

---

![](img/7a9c257f5ea688dcb2ae2db09af354d4_5.png)

## 总结

本节课中我们一起学习了如何利用自定义类加载器实现一个简单的类文件加密与解密方案。我们了解了异或运算在加解密中的应用，并看到了自定义类加载器如何读取加密文件、进行解密并最终加载类。虽然这是一个简单的演示（复杂的加密算法需要更严谨的实现），但它清晰地展示了类加载机制的扩展性和灵活性。