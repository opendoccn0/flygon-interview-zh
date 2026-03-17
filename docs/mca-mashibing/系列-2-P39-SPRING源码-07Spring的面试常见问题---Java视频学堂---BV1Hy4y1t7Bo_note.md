# Spring源码解析：07：Spring面试常见问题解析 🧠

在本节课中，我们将深入探讨Spring框架源码中的一个核心环节——Bean的实例化过程。我们将通过分析源码，理解Spring如何管理Bean的生命周期，特别是`BeanFactoryPostProcessor`和`BeanPostProcessor`的执行顺序与逻辑。内容将聚焦于源码中的关键方法，帮助初学者理清思路，理解Spring内部的工作原理。

---

## 概述 📋

Spring容器启动时，会经历一系列复杂的步骤来创建和管理Bean。其中，`BeanFactoryPostProcessor`和`BeanPostProcessor`是两个至关重要的扩展点。本节课我们将通过跟踪源码，详细解析这两个处理器是如何被调用和执行的，以及Bean实例化的具体时机。

---

## 核心流程解析 🔍

上一节我们介绍了Spring容器启动的整体脉络，本节中我们来看看`BeanFactoryPostProcessor`的具体处理逻辑。

### BeanFactoryPostProcessor 的处理

在`invokeBeanFactoryPostProcessors`方法中，Spring会处理所有注册的`BeanFactoryPostProcessor`。其核心逻辑是判断并执行这些处理器。

以下是处理`BeanFactoryPostProcessor`的关键步骤：

![](img/614ee71e3044d1cb986367f5a17e5759_1.png)

![](img/614ee71e3044d1cb986367f5a17e5759_3.png)

1.  **类型匹配**：Spring会检查当前类是否实现了`PriorityOrdered`接口。这通过`isTypeMatch`方法完成，其逻辑是判断类是否实现了指定接口。
    *   **公式/代码描述**：`boolean isMatch = beanClass.isAssignableFrom(PriorityOrdered.class);`

2.  **优先级排序**：如果实现了`PriorityOrdered`接口，则这些处理器会首先被收集起来，并进行排序。Spring内部使用一个列表（如`priorityOrderedPostProcessors`）来存放它们。

![](img/614ee71e3044d1cb986367f5a17e5759_5.png)

![](img/614ee71e3044d1cb986367f5a17e5759_7.png)

3.  **执行与注册**：排序完成后，这些处理器会被依次调用（`invokeBeanFactoryPostProcessors`），执行它们定义的后置处理逻辑。执行完毕后，它们会被标记为已处理，避免重复执行。

4.  **处理 Ordered 接口**：接下来，Spring会处理实现了`Ordered`接口（但未实现`PriorityOrdered`接口）的`BeanFactoryPostProcessor`。处理逻辑与上述类似：匹配、收集、排序、执行。

![](img/614ee71e3044d1cb986367f5a17e5759_9.png)

![](img/614ee71e3044d1cb986367f5a17e5759_11.png)

5.  **处理剩余的处理器**：最后，处理那些既没有实现`PriorityOrdered`也没有实现`Ordered`接口的常规`BeanFactoryPostProcessor`。

**过渡**：可以看到，处理`BeanFactoryPostProcessor`的逻辑有重复的模式，但针对不同的接口（`PriorityOrdered`和`Ordered`）进行了分层处理。这个环节执行完毕后，就为Bean的实例化做好了准备。

---

### BeanPostProcessor 的注册

处理完`BeanFactoryPostProcessor`之后，Spring开始注册`BeanPostProcessor`。这个过程在`registerBeanPostProcessors`方法中完成。

以下是注册`BeanPostProcessor`的步骤：

1.  **获取与分类**：Spring从BeanFactory中获取所有`BeanPostProcessor`的名称，并根据它们实现的接口（同样是`PriorityOrdered`、`Ordered`或无）进行分类。

2.  **排序与注册**：对每一类处理器进行排序，然后将它们注册到BeanFactory中（例如，添加到`beanPostProcessors`列表）。`@Order`注解就是在这里生效，用于指定同一类别内处理器的执行顺序。

**过渡**：`BeanPostProcessor`的注册逻辑与`BeanFactoryPostProcessor`的执行逻辑在结构上相似，都涉及优先级排序。但它们的执行时机和作用不同，前者在Bean实例化前后介入，后者在Bean定义加载后、实例化前介入。

---

### Bean 的实例化

当所有前置处理器都准备就绪后，Spring进入Bean实例化的核心阶段，即`finishBeanFactoryInitialization`方法。

以下是实例化单例Bean（非懒加载）的关键步骤：

1.  **获取Bean名称列表**：Spring获取所有需要实例化的Bean的名称（即非抽象、单例、非懒加载的Bean）。

2.  **循环创建**：遍历这个名称列表，对每个Bean执行创建逻辑。

3.  **核心创建方法**：实例化的核心发生在`getBean` -> `doGetBean` -> `createBean` -> `doCreateBean`这条调用链中。
    *   `createBean`：负责整体的创建流程安排。
    *   `doCreateBean`：**真正执行创建动作的方法**。其中会解决依赖，并调用`createBeanInstance`来实例化对象。

![](img/614ee71e3044d1cb986367f5a17e5759_13.png)

4.  **反射实例化**：在`createBeanInstance`方法中，最终会通过Java反射机制来创建对象实例。
    *   **代码描述**：关键代码类似于 `Constructor<?> constructor = beanClass.getDeclaredConstructor(); Object instance = constructor.newInstance();`
    *   Spring源码中，会先获取合适的构造器（`determineConstructorsFromBeanPostProcessors`），然后通过 `BeanUtils.instantiateClass(constructor)` 进行安全的反射调用，最终触发 `constructor.newInstance(args)`。

**过渡**：至此，我们看到了一个Bean如何从定义变成内存中一个真正的对象。这个过程集成了之前所有处理器的铺垫，是Spring IoC容器最核心的功能体现。

---

## 总结 🎯

本节课中我们一起学习了Spring源码中关于Bean处理与实例化的核心流程：

1.  **`BeanFactoryPostProcessor`** 首先执行，用于修改Bean的定义信息。其执行顺序受 `PriorityOrdered` 和 `Ordered` 接口控制。
2.  **`BeanPostProcessor`** 随后被注册，它们将在每个Bean的**实例化前后**被调用，用于定制化Bean的初始化过程。
3.  **Bean实例化** 是最后的步骤，通过 `getBean` -> `doCreateBean` 的调用链，利用**反射机制**最终创建出Bean的实例。

![](img/614ee71e3044d1cb986367f5a17e5759_15.png)

理解这三个阶段的顺序和分工，是掌握Spring生命周期和应对相关面试题的关键。虽然源码复杂，但抓住 `PostProcessor` 的执行顺序和 `反射实例化` 这个最终出口，就能理清主线思路。