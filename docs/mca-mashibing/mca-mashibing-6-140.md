# 140：代理模式的种类与区别 🎯

![](img/da895024c59ae707285bf4b597f655db_1.png)

在本节课中，我们将学习代理模式的种类及其核心区别。代理模式是一种结构型设计模式，它允许一个对象（代理）控制对另一个对象（目标）的访问。理解不同类型的代理及其适用场景，是高级开发工程师的必备技能。

## 静态代理

上一节我们介绍了代理模式的基本概念，本节中我们来看看第一种实现方式：静态代理。

![](img/da895024c59ae707285bf4b597f655db_3.png)

静态代理要求代理对象和目标对象实现相同的接口。其优点在于可以在不修改目标对象的前提下，扩展目标对象的功能。

以下是静态代理的主要缺点：

![](img/da895024c59ae707285bf4b597f655db_5.png)

*   **冗余**：由于代理对象需要实现与目标对象完全一致的接口，当接口方法众多时，会产生大量重复代码，可能导致产生过多的代理类。
*   **不易维护**：一旦接口增加或修改方法，目标对象和所有相关的代理对象都必须同步进行修改，增加了维护成本。

![](img/da895024c59ae707285bf4b597f655db_7.png)

## 动态代理

静态代理在编译时就已经确定，而动态代理则是在程序运行时动态生成的。动态代理是我们实际开发中使用最多的代理方式，它主要分为两种：JDK动态代理和CGLib动态代理。

### JDK动态代理

![](img/da895024c59ae707285bf4b597f655db_9.png)

JDK动态代理利用了Java标准库的API，在内存中动态构建代理对象，从而实现对目标对象的代理功能。

![](img/da895024c59ae707285bf4b597f655db_10.png)

其核心机制基于`java.lang.reflect.Proxy`类和`java.lang.reflect.InvocationHandler`接口。一个简单的代码示例如下：

```java
// 1. 定义接口
interface Subject {
    void request();
}
// 2. 实现目标类
class RealSubject implements Subject {
    public void request() {
        System.out.println("RealSubject handling request.");
    }
}
// 3. 实现调用处理器
class MyInvocationHandler implements InvocationHandler {
    private Object target;
    public MyInvocationHandler(Object target) {
        this.target = target;
    }
    public Object invoke(Object proxy, Method method, Object[] args) throws Throwable {
        System.out.println("Before method call.");
        Object result = method.invoke(target, args);
        System.out.println("After method call.");
        return result;
    }
}
// 4. 创建代理对象
public class Main {
    public static void main(String[] args) {
        RealSubject real = new RealSubject();
        InvocationHandler handler = new MyInvocationHandler(real);
        Subject proxy = (Subject) Proxy.newProxyInstance(
                real.getClass().getClassLoader(),
                real.getClass().getInterfaces(),
                handler);
        proxy.request(); // 通过代理调用方法
    }
}
```

![](img/da895024c59ae707285bf4b597f655db_12.png)

### CGLib动态代理

![](img/da895024c59ae707285bf4b597f655db_14.png)

CGLib是一个强大的第三方代码生成类库。它通过在运行时动态生成目标类的子类对象来实现代理，从而对目标对象进行功能扩展。

![](img/da895024c59ae707285bf4b597f655db_16.png)

CGLib的核心特点是**它为没有实现接口的类提供代理**，这弥补了JDK动态代理必须基于接口的局限性。其底层通过ASM字节码操作框架直接生成新的类字节码。

## 三种代理方式的对比

我们已经分别了解了静态代理、JDK动态代理和CGLib动态代理。现在我们来系统地对比它们之间的区别。

以下是JDK代理与CGLib代理的对比：

*   **实现原理**：JDK代理基于Java反射机制和接口；CGLib代理基于字节码技术，通过继承目标类生成子类。
*   **效率演变**：在JDK 1.6之前，CGLib的生成效率通常高于JDK代理。但从JDK 1.6、1.7到1.8，官方对JDK动态代理进行了持续优化，**在JDK 1.8及以后，JDK代理的效率已高于CGLib代理**。
*   **选择建议**：因此，**如果目标对象有实现接口，优先使用JDK动态代理；如果目标对象没有接口，则使用CGLib代理**。

以下是动态代理与静态代理的对比：

![](img/da895024c59ae707285bf4b597f655db_18.png)

*   **灵活性**：动态代理与静态代理相比，最大的优势在于，接口中声明的所有方法都会被转移到调用处理器（如`InvocationHandler.invoke`）的一个集中方法中进行处理。当接口方法数量很多时，可以更灵活地进行统一处理，而不需要像静态代理那样为每个方法都编写重复的代理逻辑。
*   **可维护性**：使用动态代理，在接口发生变化时，通常只需调整调用处理器中的逻辑，而无需修改大量代理类代码，显著提高了可维护性。

## 总结

![](img/da895024c59ae707285bf4b597f655db_20.png)

本节课中我们一起学习了代理模式的种类及其核心区别。

首先，代理模式主要分为**静态代理**和**动态代理**两大类。动态代理又包含了**JDK动态代理**和**CGLib动态代理**两种主流实现。

![](img/da895024c59ae707285bf4b597f655db_22.png)

它们的核心区别在于：
1.  **静态代理**在编译时生成，代码冗余，不易维护。
2.  **JDK动态代理**基于接口和反射，在运行时生成代理类，要求目标对象必须实现接口。
3.  **CGLib动态代理**基于字节码继承，在运行时生成目标类的子类，可以为没有接口的类提供代理。

![](img/da895024c59ae707285bf4b597f655db_24.png)

在实际应用中，应根据目标对象是否有接口来选择JDK代理或CGLib代理，并优先使用动态代理以获得更好的灵活性和可维护性。