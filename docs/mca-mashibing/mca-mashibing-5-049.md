# 049：必知必会的13个Bean生命周期处理机制 🧬

![](img/e3885fb081fa7e29b5435aeefc2557bc_1.png)

![](img/e3885fb081fa7e29b5435aeefc2557bc_3.png)

在本节课中，我们将深入探讨Spring框架中Bean生命周期的13个关键处理机制。理解这些机制是掌握Spring IOC容器工作原理的核心，也是理解AOP等高级特性的基础。

## 概述：Bean生命周期的全景图

上一节我们介绍了IOC容器的核心实现原理，本节中我们来看看Bean从创建到销毁的完整旅程。Bean的生命周期并非一个简单的过程，它包含了一系列精心设计的步骤和扩展点，允许开发者在关键时刻介入。

![](img/e3885fb081fa7e29b5435aeefc2557bc_5.png)

## Bean生命周期的核心步骤

![](img/e3885fb081fa7e29b5435aeefc2557bc_7.png)

整个Bean的生命周期可以概括为13个关键步骤。以下是这些步骤的简要说明：

![](img/e3885fb081fa7e29b5435aeefc2557bc_9.png)

![](img/e3885fb081fa7e29b5435aeefc2557bc_11.png)

1.  **实例化Bean**：容器调用构造方法创建Bean的实例。
2.  **属性填充**：为Bean的属性注入值（依赖注入）。
3.  **BeanNameAware接口**：如果Bean实现了此接口，则调用`setBeanName`方法。
4.  **BeanFactoryAware接口**：如果Bean实现了此接口，则调用`setBeanFactory`方法。
5.  **ApplicationContextAware接口**：如果Bean实现了此接口，则调用`setApplicationContext`方法。
6.  **BeanPostProcessor前置处理**：调用所有`BeanPostProcessor`的`postProcessBeforeInitialization`方法。
7.  **InitializingBean接口**：如果Bean实现了此接口，则调用`afterPropertiesSet`方法。
8.  **自定义初始化方法**：调用Bean定义中指定的`init-method`方法。
9.  **BeanPostProcessor后置处理**：调用所有`BeanPostProcessor`的`postProcessAfterInitialization`方法。
10. **Bean准备就绪**：此时Bean已完全初始化，可以被应用程序使用。
11. **DisposableBean接口**：在容器关闭时，如果Bean实现了此接口，则调用`destroy`方法。
12. **自定义销毁方法**：在容器关闭时，调用Bean定义中指定的`destroy-method`方法。

## 关键扩展点详解

![](img/e3885fb081fa7e29b5435aeefc2557bc_13.png)

![](img/e3885fb081fa7e29b5435aeefc2557bc_15.png)

### BeanPostProcessor：Bean的“加工车间”

![](img/e3885fb081fa7e29b5435aeefc2557bc_17.png)

`BeanPostProcessor`是Spring提供的一个极其强大的扩展接口。AOP的动态代理功能正是基于此接口实现的。它允许在Bean初始化前后对其进行修改或包装。

![](img/e3885fb081fa7e29b5435aeefc2557bc_19.png)

**接口定义**：
```java
public interface BeanPostProcessor {
    Object postProcessBeforeInitialization(Object bean, String beanName);
    Object postProcessAfterInitialization(Object bean, String beanName);
}
```
在生命周期中，`BeanPostProcessor`的调用时机位于初始化方法（`afterPropertiesSet`和`init-method`）的前后。开发者可以通过实现此接口，在`postProcessAfterInitialization`方法中返回一个代理对象，从而实现AOP。

### InitializingBean与DisposableBean

这两个接口为Bean提供了初始化和销毁时的回调钩子。

![](img/e3885fb081fa7e29b5435aeefc2557bc_21.png)

*   **`InitializingBean`**：Bean属性设置完成后，容器会调用其`afterPropertiesSet`方法。这给了开发者最后一次机会在Bean完全初始化前进行自定义操作。
    ```java
    public interface InitializingBean {
        void afterPropertiesSet() throws Exception;
    }
    ```
*   **`DisposableBean`**：在Spring容器关闭时，会调用实现了此接口的Bean的`destroy`方法，用于执行资源清理等收尾工作。

### 注解驱动的生命周期

除了实现接口，Spring还支持使用注解来声明生命周期方法，这更为常用和便捷。

*   **`@PostConstruct`**：标注在方法上，该方法将在Bean的依赖注入完成后、初始化之前被调用。其功能等价于`InitializingBean.afterPropertiesSet()`或XML中的`init-method`。
*   **`@PreDestroy`**：标注在方法上，该方法将在Bean被容器销毁之前调用。其功能等价于`DisposableBean.destroy()`或XML中的`destroy-method`。

**那么，这些注解是如何被处理的呢？**

![](img/e3885fb081fa7e29b5435aeefc2557bc_23.png)

其原理依然是基于`BeanPostProcessor`的扩展机制。Spring容器中注册了特定的`BeanPostProcessor`实现类来扫描和处理这些注解。例如：
*   `CommonAnnotationBeanPostProcessor` 负责处理 `@PostConstruct` 和 `@PreDestroy` 注解。
*   `AutowiredAnnotationBeanPostProcessor` 负责处理 `@Autowired` 和 `@Value` 注解。

这完美印证了我们的观点：Spring通过可插拔的`BeanPostProcessor`机制来扩展功能，而不是修改核心的生命周期流程。

![](img/e3885fb081fa7e29b5435aeefc2557bc_25.png)

![](img/e3885fb081fa7e29b5435aeefc2557bc_27.png)

## BeanFactory与FactoryBean的对比

![](img/e3885fb081fa7e29b5435aeefc2557bc_29.png)

这是一个常见的面试题。首先明确它们的共同点：**两者都是用来创建对象的**。

不同点在于：
*   **`BeanFactory`**：是Spring IOC容器的顶级接口，它定义了一套完整的、标准的Bean创建与管理流程（即我们上面讨论的复杂生命周期）。它是一个“流水线工厂”。
*   **`FactoryBean`**：是一个特殊的Bean，它本身也是一个由IOC容器管理的对象。它的作用是**生产另一种对象**。开发者可以通过实现`FactoryBean`接口，在`getObject()`方法中完全自定义对象的创建过程（例如，直接new、使用动态代理等），从而绕过Spring那套标准的生命周期流程。它是一个“私人定制作坊”。

![](img/e3885fb081fa7e29b5435aeefc2557bc_31.png)

![](img/e3885fb081fa7e29b5435aeefc2557bc_33.png)

**`FactoryBean`接口核心方法**：
```java
public interface FactoryBean<T> {
    T getObject() throws Exception; // 返回自定义创建的对象
    Class<?> getObjectType(); // 返回创建对象的类型
    boolean isSingleton(); // 创建的对象是否是单例
}
```
当Spring容器遇到一个`FactoryBean`时，它会通过判断`BeanDefinition`的`isFactoryBean`属性来识别，并最终调用其`getObject()`方法来获取实际要使用的对象。

## 源码阅读方法论总结 🧠

![](img/e3885fb081fa7e29b5435aeefc2557bc_35.png)

本节课我们一起学习了Bean生命周期的复杂机制。更重要的是，我们应掌握阅读Spring源码的方法，而非死记硬背流程。

![](img/e3885fb081fa7e29b5435aeefc2557bc_37.png)

以下是阅读源码的几点建议：

1.  **重视源码注释**：Spring官方在关键代码处提供了详尽的英文注释，这是理解设计意图的第一手资料。
2.  **先梳理脉络，再抠细节**：不要一开始就深入每个方法。先画出主流程框图，理解整体结构，再针对感兴趣的部分深入。
3.  **大胆猜测，小心验证**：根据方法名、参数名猜测其功能，然后通过调试或查阅资料验证。Spring的命名非常规范。
4.  **善用工具**：使用IDE的翻译插件（如Translation）帮助阅读英文注释和命名。
5.  **理解设计模式**：Spring大量使用了模板方法、工厂模式、策略模式等，识别这些模式有助于理解代码结构。
6.  **持之以恒**：源码阅读是一个渐进的过程。制定计划，每天攻克一个小模块，积少成多。

![](img/e3885fb081fa7e29b5435aeefc2557bc_39.png)

**本节课中我们一起学习了**：Spring Bean生命周期的13个关键步骤、`BeanPostProcessor`和*Aware接口等核心扩展点的作用、生命周期注解的处理原理，以及`BeanFactory`和`FactoryBean`的本质区别。掌握这些机制，你就能真正理解Spring IOC容器是如何运作的，并为学习AOP等高级特性打下坚实基础。