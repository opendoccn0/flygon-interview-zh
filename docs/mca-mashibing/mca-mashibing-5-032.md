# 032：详解 Spring Bean 的生命周期

![](img/bbf99271bba22776956268faf2e53be6_1.png)

在本节课中，我们将要学习 Spring 框架中一个核心且高频的面试考点——Bean 的生命周期。我们将从实例化与初始化的区别开始，逐步拆解 Bean 从创建到销毁的完整流程，帮助你理解其背后的原理，而不仅仅是背诵步骤。

![](img/bbf99271bba22776956268faf2e53be6_3.png)

![](img/bbf99271bba22776956268faf2e53be6_5.png)

## 概述：实例化与初始化

在深入生命周期之前，我们需要明确两个核心概念：**实例化**和**初始化**。

*   **实例化**：指在内存的堆空间中为对象开辟内存。此时，对象的属性值为其数据类型的默认值（如 int 为 0，引用类型为 null）。
*   **初始化**：通常可以理解为为对象的属性进行赋值。但在 Spring 框架中，初始化的环节包含更多内容，我们将在后续详细展开。

简单来说，Bean 的创建遵循“先实例化，后初始化，再使用，最后销毁”的基本流程。这个完整的流程，就是我们所说的 **Bean 的生命周期**。

## 生命周期核心流程详解

![](img/bbf99271bba22776956268faf2e53be6_7.png)

![](img/bbf99271bba22776956268faf2e53be6_9.png)

上一节我们介绍了实例化与初始化的概念，本节中我们来看看 Spring Bean 生命周期的具体步骤。我们摒弃复杂的背诵，采用线性的、符合直觉的思维方式来理解它。

### 第一步：实例化

![](img/bbf99271bba22776956268faf2e53be6_11.png)

实例化是生命周期的起点，其核心是在堆内存中创建对象。Spring 通过反射机制来完成这一步。

![](img/bbf99271bba22776956268faf2e53be6_13.png)

以下是反射创建对象的核心代码逻辑：

![](img/bbf99271bba22776956268faf2e53be6_15.png)

```java
// 1. 获取Class对象
Class<?> clazz = Class.forName("com.example.YourClassName");
// 2. 获取构造器
Constructor<?> constructor = clazz.getDeclaredConstructor();
// 3. 创建实例
Object obj = constructor.newInstance();
```

![](img/bbf99271bba22776956268faf2e53be6_17.png)

在 Spring 源码中，这个过程对应 `createBeanInstance()` 方法。该方法内部会获取 Bean 的 Class 对象和构造器，最终通过 `BeanUtils.instantiateClass()` 工具类调用 `newInstance()` 完成对象的创建。

![](img/bbf99271bba22776956268faf2e53be6_19.png)

### 第二步：设置属性（依赖注入）

实例化完成后，对象属性均为默认值。接下来需要进行属性赋值，即依赖注入。

此步骤对应 Spring 中的 `populateBean()` 方法。它会解析 Bean 定义中的属性，并通过调用对象的 setter 方法完成赋值。

以下是设置属性的核心逻辑：
*   对于自定义属性（如 `private String name`），Spring 会调用对应的 `setName()` 方法。
*   对于容器内置属性（如 `BeanFactory`, `ApplicationContext`），则需要通过特定的接口来注入。

![](img/bbf99271bba22776956268faf2e53be6_21.png)

![](img/bbf99271bba22776956268faf2e53be6_23.png)

![](img/bbf99271bba22776956268faf2e53be6_25.png)

![](img/bbf99271bba22776956268faf2e53be6_27.png)

### 第三步：处理 Aware 接口

![](img/bbf99271bba22776956268faf2e53be6_29.png)

设置属性后，Spring 会检查 Bean 是否实现了各种 `Aware` 接口（如 `BeanNameAware`, `BeanFactoryAware`, `ApplicationContextAware`），如果实现了，则会调用对应的 `setXxx` 方法，将容器相关的对象注入到 Bean 中。

![](img/bbf99271bba22776956268faf2e53be6_31.png)

![](img/bbf99271bba22776956268faf2e53be6_33.png)

例如：
*   `BeanNameAware.setBeanName(String name)`：注入 Bean 的名称。
*   `ApplicationContextAware.setApplicationContext(ApplicationContext context)`：注入 ApplicationContext 容器本身。

![](img/bbf99271bba22776956268faf2e53be6_35.png)

**理解关键**：此步骤本质上也是“设置属性”，只不过设置的是容器自身的属性，而非用户自定义的属性。它确保了 Bean 能够感知到它所处的容器环境。

### 第四步：BeanPostProcessor 前置处理

![](img/bbf99271bba22776956268faf2e53be6_37.png)

![](img/bbf99271bba22776956268faf2e53be6_39.png)

属性设置全部完成后，Bean 基本就绪。但 Spring 作为一个框架，提供了扩展点允许我们对 Bean 进行定制化加工。

此时，会执行 `BeanPostProcessor` 接口的 **前置处理方法**：`postProcessBeforeInitialization()`。

![](img/bbf99271bba22776956268faf2e53be6_41.png)

### 第五步：执行初始化方法

紧接着，Spring 会执行 Bean 的初始化方法。这主要包含两部分：
1.  **调用自定义的 init-method**：如果在 Bean 配置中指定了 `init-method`，则在此处调用。
2.  **执行 `InitializingBean.afterPropertiesSet()`**：如果 Bean 实现了 `InitializingBean` 接口，Spring 会调用其 `afterPropertiesSet()` 方法。这是一个重要的生命周期回调方法。

![](img/bbf99271bba22776956268faf2e53be6_43.png)

### 第六步：BeanPostProcessor 后置处理

![](img/bbf99271bba22776956268faf2e53be6_45.png)

![](img/bbf99271bba22776956268faf2e53be6_47.png)

初始化方法执行完毕后，会执行 `BeanPostProcessor` 接口的 **后置处理方法**：`postProcessAfterInitialization()`。

![](img/bbf99271bba22776956268faf2e53be6_49.png)

![](img/bbf99271bba22776956268faf2e53be6_51.png)

**这是 Spring AOP 动态代理创建的关键入口**。例如，`AbstractAutoProxyCreator` 这个后置处理器就会在此方法中判断当前 Bean 是否需要被代理，并根据条件使用 JDK 动态代理或 CGLIB 创建代理对象，并返回这个代理对象替代原始 Bean。

![](img/bbf99271bba22776956268faf2e53be6_53.png)

### 第七步：Bean 就绪，存入容器

![](img/bbf99271bba22776956268faf2e53be6_55.png)

![](img/bbf99271bba22776956268faf2e53be6_57.png)

经过上述所有步骤，一个完整的 Spring Bean 就创建好了。Spring 会将其放入容器（通常是“一级缓存” `singletonObjects`）中进行管理，此时应用代码就可以通过 `getBean()` 方法获取并使用它了。

![](img/bbf99271bba22776956268faf2e53be6_59.png)

![](img/bbf99271bba22776956268faf2e53be6_61.png)

![](img/bbf99271bba22776956268faf2e53be6_63.png)

### 第八步：销毁

![](img/bbf99271bba22776956268faf2e53be6_65.png)

![](img/bbf99271bba22776956268faf2e53be6_67.png)

当 Spring 容器关闭时（例如调用了 `ApplicationContext.close()` 方法），对于实现了 `DisposableBean` 接口或配置了 `destroy-method` 的 Bean，Spring 会调用其销毁方法，进行资源清理等工作。但在日常开发和大多数面试中，此环节较少被深入追问。

![](img/bbf99271bba22776956268faf2e53be6_69.png)

## 总结

本节课中我们一起学习了 Spring Bean 的完整生命周期。我们将其梳理为以下核心阶段：

1.  **实例化**：通过反射在堆内存创建对象。
2.  **属性赋值**：注入自定义属性和容器属性（通过 `Aware` 接口）。
3.  **BeanPostProcessor 前置处理**：提供第一个扩展点。
4.  **初始化**：执行 `InitializingBean.afterPropertiesSet()` 和自定义 `init-method`。
5.  **BeanPostProcessor 后置处理**：提供第二个扩展点，**AOP 代理在此生成**。
6.  **投入使用**：Bean 放入容器缓存，可供使用。
7.  **销毁**：容器关闭时执行清理。

![](img/bbf99271bba22776956268faf2e53be6_71.png)

理解这个流程的关键在于把握其线性顺序和核心扩展点（`Aware`, `BeanPostProcessor`, `InitializingBean`），这远比死记硬背十几个步骤的名称更有价值。