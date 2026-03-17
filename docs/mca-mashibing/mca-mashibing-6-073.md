# 073：详解 Spring Bean 的生命周期

在本节课中，我们将要学习 Spring 框架中一个核心且常被面试问及的概念：Bean 的生命周期。我们将从实例化与初始化的区别开始，逐步拆解 Bean 从创建到销毁的完整流程，帮助你理解每个步骤背后的逻辑，而不仅仅是死记硬背。

![](img/a9a1f973ceb1b3f9e8b77cc4cadd1522_1.png)

![](img/a9a1f973ceb1b3f9e8b77cc4cadd1522_3.png)

## 实例化与初始化：生命周期的起点

上一节我们提到了 Bean 的创建过程，本节中我们来看看这个过程的两个核心环节：实例化与初始化。这是理解生命周期的第一步。

*   **实例化**：此步骤在内存的堆空间中为对象**开辟空间**。此时对象的属性值均为其数据类型的默认值（如 int 为 0，引用类型为 null）。Spring 主要通过反射机制完成此操作。
*   **初始化**：此步骤的核心是为对象**进行属性赋值**。在 Spring 框架中，初始化阶段包含的操作比简单的赋值更为丰富。

![](img/a9a1f973ceb1b3f9e8b77cc4cadd1522_5.png)

我们可以用以下伪代码来理解反射创建对象的过程，这也是 Spring 底层 `createBeanInstance` 方法的核心逻辑：

```java
// 1. 获取 Class 对象
Class clazz = Class.forName("com.example.YourBean");
// 2. 获取构造器
Constructor constructor = clazz.getDeclaredConstructor();
// 3. 实例化对象
Object bean = constructor.newInstance();
```

![](img/a9a1f973ceb1b3f9e8b77cc4cadd1522_7.png)

## Bean 生命周期的核心步骤详解

![](img/a9a1f973ceb1b3f9e8b77cc4cadd1522_9.png)

理解了起点之后，我们按照线性的思维来梳理 Bean 的完整生命周期。整个过程可以概括为：实例化 -> 设置属性 -> 执行 Aware 接口回调 -> 执行 BeanPostProcessor 前置处理 -> 调用初始化方法 -> 执行 BeanPostProcessor 后置处理 -> 放入容器 -> 使用 -> 销毁。

以下是每个步骤的详细说明：

![](img/a9a1f973ceb1b3f9e8b77cc4cadd1522_11.png)

### 第一步：实例化

![](img/a9a1f973ceb1b3f9e8b77cc4cadd1522_13.png)

![](img/a9a1f973ceb1b3f9e8b77cc4cadd1522_15.png)

此步骤对应 Spring 源码中的 `createBeanInstance()` 方法。其核心是通过反射调用构造器，在堆内存中创建 Bean 的原始对象。

### 第二步：设置属性（依赖注入）

实例化完成后，Spring 需要为对象的属性赋值。此步骤对应 `populateBean()` 方法。
*   对于普通的自定义属性（如 `private String name`），Spring 会调用对应的 setter 方法进行注入。
*   对于需要容器内置对象（如 `BeanFactory`、`ApplicationContext`）的属性，则通过下一节的 Aware 接口机制来处理。

### 第三步：Aware 接口回调（感知容器）

设置属性步骤中，有一类特殊的属性需要容器来注入，这就是 Aware 接口家族的作用。这一步对应 `invokeAwareMethods()` 方法。

![](img/a9a1f973ceb1b3f9e8b77cc4cadd1522_17.png)

![](img/a9a1f973ceb1b3f9e8b77cc4cadd1522_18.png)

![](img/a9a1f973ceb1b3f9e8b77cc4cadd1522_20.png)

![](img/a9a1f973ceb1b3f9e8b77cc4cadd1522_22.png)

Aware 接口是一个标记接口，其子接口（如 `BeanFactoryAware`、`ApplicationContextAware`）定义了 setter 方法。当 Bean 实现了这些接口，Spring 就会在初始化阶段回调对应的方法，将容器自身的组件（如 `BeanFactory`）注入给 Bean。

例如，如果 Bean 实现了 `ApplicationContextAware`，Spring 就会调用 `setApplicationContext()` 方法。源码中的逻辑类似于：

![](img/a9a1f973ceb1b3f9e8b77cc4cadd1522_24.png)

```java
if (bean instanceof ApplicationContextAware) {
    ((ApplicationContextAware) bean).setApplicationContext(this.applicationContext);
}
```

![](img/a9a1f973ceb1b3f9e8b77cc4cadd1522_26.png)

**因此，“检查 Aware 相关接口并设置相关依赖”这一步，本质上也是属性设置的一部分，专门用于注入容器级别的依赖。**

![](img/a9a1f973ceb1b3f9e8b77cc4cadd1522_28.png)

### 第四步与第六步：BeanPostProcessor 扩展点

![](img/a9a1f973ceb1b3f9e8b77cc4cadd1522_30.png)

在初始化方法调用前后，Spring 提供了强大的扩展点：`BeanPostProcessor` 接口。它包含两个方法：
*   `postProcessBeforeInitialization`：**初始化方法之前**执行。
*   `postProcessAfterInitialization`：**初始化方法之后**执行。

开发者可以实现此接口，在这两个时间点对 Bean 进行自定义处理。**Spring AOP 创建动态代理对象的核心逻辑，就是在 `postProcessAfterInitialization` 方法中完成的**。框架会判断当前 Bean 是否需要被代理，如果需要，则在此处使用 JDK 动态代理或 CGLIB 生成代理对象并返回。

![](img/a9a1f973ceb1b3f9e8b77cc4cadd1522_32.png)

### 第五步：初始化方法调用

![](img/a9a1f973ceb1b3f9e8b77cc4cadd1522_34.png)

此步骤对应 `invokeInitMethods()` 方法，用于执行用户自定义的初始化逻辑。
*   一种方式是在 Bean 配置中指定 `init-method`。
*   另一种更重要的方式是让 Bean 实现 `InitializingBean` 接口，并实现其 `afterPropertiesSet()` 方法。Spring 会在此阶段调用该方法。

### 第七步：注册完成，投入使用

经过上述所有步骤，一个完整的 Bean 已经准备就绪。Spring 会将其放入容器的一级缓存（`singletonObjects`）中，标志着它正式被容器管理，可以被其他 Bean 依赖或通过上下文获取使用了。

### 第八步：销毁

当 Spring 容器关闭（例如调用 `applicationContext.close()`）时，会触发 Bean 的销毁流程。如果 Bean 实现了 `DisposableBean` 接口或配置了 `destroy-method`，则对应的方法会被调用。不过在实际开发和面试中，此环节关注度相对较低。

![](img/a9a1f973ceb1b3f9e8b77cc4cadd1522_36.png)

## 总结与回顾

本节课中我们一起学习了 Spring Bean 的完整生命周期。我们首先区分了**实例化**（分配内存）和**初始化**（属性赋值与扩展）的概念。然后，我们按照一个清晰的线性流程梳理了每个核心步骤：

![](img/a9a1f973ceb1b3f9e8b77cc4cadd1522_38.png)

1.  **实例化**：通过反射创建对象。
2.  **设置属性**：注入自定义属性和通过 Aware 接口注入容器属性。
3.  **BeanPostProcessor 前置处理**：初始化前的扩展点。
4.  **执行初始化方法**：调用 `InitializingBean.afterPropertiesSet()` 或自定义 `init-method`。
5.  **BeanPostProcessor 后置处理**：初始化后的扩展点，**AOP 代理在此生成**。
6.  **注册入容器**：放入一级缓存，可供使用。
7.  **销毁**：容器关闭时执行清理。

![](img/a9a1f973ceb1b3f9e8b77cc4cadd1522_40.png)

![](img/a9a1f973ceb1b3f9e8b77cc4cadd1522_42.png)

理解这个流程的关键在于把握其**线性顺序**和**核心扩展点**（Aware接口、BeanPostProcessor、InitializingBean），而不是死记硬背复杂的步骤图。通过这种方式，你不仅能回答面试问题，更能真正理解 Spring 框架管理 Bean 的精细设计。