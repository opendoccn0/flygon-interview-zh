# 038：38、debug循环依赖的前置准备 🛠️

![](img/6a94a91872bcedb8947de816a5f7c510_1.png)

![](img/6a94a91872bcedb8947de816a5f7c510_3.png)

在本节课中，我们将要学习如何为调试Spring框架中的循环依赖问题做准备。我们将深入理解Spring容器中用于解决循环依赖的三个核心缓存结构，并明确后续调试过程中需要关注的关键方法。

## 缓存结构解析

![](img/6a94a91872bcedb8947de816a5f7c510_5.png)

上一节我们介绍了循环依赖的基本概念，本节中我们来看看Spring内部用于管理Bean的三个核心缓存。

在Spring源码的`DefaultSingletonBeanRegistry`类中，定义了三个关键的Map结构。以下是这三个缓存的具体说明：

*   **一级缓存 (`singletonObjects`)**：这是一个`ConcurrentHashMap`，用于存放已经完全初始化好的单例Bean对象。
*   **二级缓存 (`earlySingletonObjects`)**：这是一个`HashMap`，用于存放早期的Bean对象引用，这些对象已经实例化但尚未完成属性填充等初始化工作。
*   **三级缓存 (`singletonFactories`)**：这是一个`HashMap`，用于存放`ObjectFactory`对象。`ObjectFactory`是一个函数式接口，其核心方法是`getObject()`，用于在需要时生成目标对象的代理或早期引用。

这三个缓存的主要区别如下：
1.  **存放内容不同**：一级和二级缓存存放的是`Object`对象实例，而三级缓存存放的是能产生对象的`ObjectFactory`工厂。
2.  **线程安全性**：一级和二级缓存使用`ConcurrentHashMap`以保证线程安全；三级缓存使用`HashMap`，因为对其的操作在同步代码块内进行。
3.  **容量**：一级缓存初始容量为256，二级和三级缓存初始容量为16，这反映了完全初始化的Bean是主要存储目标。

> `ObjectFactory`是一个函数式接口，其定义类似于：`T getObject() throws BeansException;`。它的意义在于延迟执行：当将一个Lambda表达式作为`ObjectFactory`参数传入时，表达式不会立即执行，只有在调用其`getObject()`方法时才会执行其中的逻辑。这是解决循环依赖时实现**延迟注入**和**AOP代理**的关键机制。

## 对象流转与调试准备

理解了三个缓存后，我们需要模拟A、B两个相互依赖的对象在创建过程中，是如何在这三个缓存间流转的。为了方便理解，我们可以想象三个方框分别代表一、二、三级缓存，初始状态均为空。

接下来，我们将通过Debug来跟踪这个过程。在开始Debug之前，需要记住Bean创建生命周期中六个非常关键的方法名。以下是这六个核心方法：

1.  `getBean(String name)`
2.  `doGetBean(String name, Class<T> requiredType, Object[] args, boolean typeCheckOnly)`
3.  `createBean(String beanName, RootBeanDefinition mbd, Object[] args)`
4.  `doCreateBean(String beanName, RootBeanDefinition mbd, Object[] args)`
5.  `createBeanInstance(String beanName, RootBeanDefinition mbd, Object[] args)`
6.  `populateBean(String beanName, RootBeanDefinition mbd, BeanWrapper bw)`

在后续的调试过程中，你不需要逐行阅读所有代码，只需重点关注这六个方法的执行顺序和跳转。源码中可能存在“套娃”式的递归调用，这是处理循环依赖时的正常现象。

## 示例代码与环境

为了进行调试，我们需要一个明确的循环依赖示例。以下是一个简单的配置：

*   **A类**：包含一个类型为B的属性`b`。
    ```java
    public class A {
        private B b;
        // 省略setter/getter和toString方法
    }
    ```
*   **B类**：包含一个类型为A的属性`a`。
    ```java
    public class B {
        private A a;
        // 省略setter/getter和toString方法
    }
    ```
*   **XML配置**：定义A和B的Bean，并建立它们之间的属性引用，从而构成循环依赖。
    ```xml
    <bean id="a" class="com.example.A">
        <property name="b" ref="b"/>
    </bean>
    <bean id="b" class="com.example.B">
        <property name="a" ref="a"/>
    </bean>
    ```

运行此应用程序，Spring容器将尝试解析并创建这两个Bean，我们便可以在此基础上开始调试。

![](img/6a94a91872bcedb8947de816a5f7c510_7.png)

---

本节课中我们一起学习了Spring解决循环依赖所依赖的三个核心缓存（一级、二级、三级缓存）及其区别，明确了调试过程中需要追踪的六个关键方法，并准备好了包含循环依赖的示例代码。这些是深入调试和理解Spring循环依赖解决机制的重要前置知识。