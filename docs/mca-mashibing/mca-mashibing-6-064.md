# 064：必知必会的13个Bean生命周期处理机制 🧬

![](img/5c4fea244d591c0d9b8a3f7dbeca39cd_1.png)

在本节课中，我们将深入探讨Spring框架中Bean生命周期的13个关键处理机制。理解这些机制是掌握Spring IoC容器如何创建、初始化和管理Bean对象的核心，也是理解AOP等高级特性的基础。

![](img/5c4fea244d591c0d9b8a3f7dbeca39cd_3.png)

---

![](img/5c4fea244d591c0d9b8a3f7dbeca39cd_5.png)

![](img/5c4fea244d591c0d9b8a3f7dbeca39cd_7.png)

## 概述：Bean生命周期的全景图

![](img/5c4fea244d591c0d9b8a3f7dbeca39cd_9.png)

上一节我们介绍了BeanFactoryPostProcessor和BeanPostProcessor的基本概念。本节中，我们来看看它们是如何嵌入到一个完整的Bean生命周期流程中的。整个Bean的创建过程可以概括为13个步骤，从实例化前到最终销毁。

下图展示了Bean生命周期的核心流程：

![](img/5c4fea244d591c0d9b8a3f7dbeca39cd_1.png)

![](img/5c4fea244d591c0d9b8a3f7dbeca39cd_11.png)

---

## 核心步骤详解

![](img/5c4fea244d591c0d9b8a3f7dbeca39cd_13.png)

### 1. 实例化前与BeanPostProcessor

AOP本质上是IoC容器的一个扩展实现。为什么不能先讲AOP？因为它的入口就隐藏在Bean生命周期的处理机制中。很多人问AOP的入口在哪里，如果不理解BeanPostProcessor，就无法找到这个入口。

![](img/5c4fea244d591c0d9b8a3f7dbeca39cd_15.png)

`BeanPostProcessor`接口是关键，它有一系列子类实现。以下是其核心作用：
*   它允许我们在Bean初始化前后进行干预。
*   自定义BeanPostProcessor可以满足特定需求。

![](img/5c4fea244d591c0d9b8a3f7dbeca39cd_17.png)

![](img/5c4fea244d591c0d9b8a3f7dbeca39cd_3.png)

### 2. 初始化阶段：执行初始化方法

![](img/5c4fea244d591c0d9b8a3f7dbeca39cd_19.png)

接下来进入初始化阶段。这个阶段更准确的叫法是“执行初始化调用方法”。

![](img/5c4fea244d591c0d9b8a3f7dbeca39cd_21.png)

![](img/5c4fea244d591c0d9b8a3f7dbeca39cd_23.png)

例如，在XML配置中定义一个Bean时，可以指定一个`init-method`属性。

```xml
<bean id="exampleBean" class="com.example.ExampleBean" init-method="init"/>
```

这个方法类似于Python中的`__init__`方法，用于完成对象属性的初始化。但在Spring中，属性赋值（依赖注入）通常在上一个阶段已经完成，所以这个`init-method`是可选的。

![](img/5c4fea244d591c0d9b8a3f7dbeca39cd_25.png)

### 3. InitializingBean接口与afterPropertiesSet

在调用`init-method`之前，Spring会做一个重要判断：检查当前Bean是否实现了`InitializingBean`接口。

![](img/5c4fea244d591c0d9b8a3f7dbeca39cd_27.png)

这个接口定义了一个方法：`afterPropertiesSet()`。它的作用是为开发者提供最后一次机会，在Bean的所有属性都被设置之后，进行自定义的赋值或调用操作。

```java
public class ExampleBean implements InitializingBean {
    private String name;
    // ... setter方法
    @Override
    public void afterPropertiesSet() throws Exception {
        // 这是进行最终干预的机会
        this.name = "张三";
    }
}
```

![](img/5c4fea244d591c0d9b8a3f7dbeca39cd_29.png)

如果Bean没有实现`InitializingBean`接口，则直接调用配置的`init-method`。

![](img/5c4fea244d591c0d9b8a3f7dbeca39cd_31.png)

![](img/5c4fea244d591c0d9b8a3f7dbeca39cd_13.png)

![](img/5c4fea244d591c0d9b8a3f7dbeca39cd_33.png)

### 4. 使用与销毁

当上述所有步骤执行完毕后，Bean就处于就绪状态，可以被应用程序使用。

对象使用完毕后，下一个步骤就是销毁。销毁通常发生在容器关闭时。对于Web应用，容器（如Tomcat）关闭时会触发Spring容器的关闭流程，从而调用Bean的销毁方法。在普通的Main方法测试中，如果未手动关闭容器，则不会触发销毁。

销毁阶段对应两个扩展点：`@PreDestroy`注解和`DisposableBean`接口的`destroy()`方法。

### 5. 注解（如@PostConstruct）是如何生效的？

一个重要的问题是：`@PostConstruct`和`@PreDestroy`这些注解是在生命周期的哪个环节被处理的？

我们需要理解一个逻辑：是先有XML配置和标准的Bean生命周期流程，然后才有了注解。要让注解生效，必然是在现有的生命周期流程中寻找扩展点进行集成。

![](img/5c4fea244d591c0d9b8a3f7dbeca39cd_35.png)

这个扩展点就是`BeanPostProcessor`。

以下是查找注解处理逻辑的方法：
1.  找到`BeanPostProcessor`接口的实现类。
2.  寻找名称相关的类，例如处理`@Autowired`的`AutowiredAnnotationBeanPostProcessor`。
3.  同样，处理`@PostConstruct`和`@PreDestroy`的类是`InitDestroyAnnotationBeanPostProcessor`。

![](img/5c4fea244d591c0d9b8a3f7dbeca39cd_27.png)

![](img/5c4fea244d591c0d9b8a3f7dbeca39cd_37.png)

打开这个类，就能看到它确实处理了`@PostConstruct`和`@PreDestroy`注解。需要注意的是，`InitDestroyAnnotationBeanPostProcessor`继承了`BeanPostProcessor`的一个子接口`DestructionAwareBeanPostProcessor`，但归根结底它属于`BeanPostProcessor`家族。

`BeanPostProcessor`的继承体系比较复杂，包含`MergedBeanDefinitionPostProcessor`、`SmartInstantiationAwareBeanPostProcessor`等子接口。如果在子类中找不到逻辑，需要去父类中寻找。

---

![](img/5c4fea244d591c0d9b8a3f7dbeca39cd_39.png)

## BeanFactory与FactoryBean的对比

面试中常被问到`BeanFactory`和`FactoryBean`的区别。要聊区别，先聊共同点：**它们都是用来创建对象的**。

![](img/5c4fea244d591c0d9b8a3f7dbeca39cd_41.png)

不同点在于：
*   **BeanFactory**：是Spring IoC容器的顶层接口，它定义了完整的、标准化的Bean生命周期管理流程（即我们上面讨论的13个步骤）。这是一个“流水线”式的、复杂的标准流程。
*   **FactoryBean**：是一个特殊的Bean，它是一个能生产对象的工厂Bean。用户可以实现`FactoryBean`接口，在`getObject()`方法中**按照任意自定义的方式**（如new、反射、动态代理）来创建对象，**无需经过Spring那套完整的标准生命周期**。它是一个“私人定制”的创建方式。

![](img/5c4fea244d591c0d9b8a3f7dbeca39cd_43.png)

`FactoryBean`接口主要包含三个方法：
*   `boolean isSingleton()`: 判断是否是单例对象。
*   `T getObject()`: 返回由FactoryBean创建的对象实例。
*   `Class<?> getObjectType()`: 返回所创建对象的类型。

**如何使用FactoryBean？**
定义一个类实现`FactoryBean`接口即可。Spring容器在创建每个Bean时，都会判断其是否为`FactoryBean`类型。如果是，则会通过调用其`getObject()`方法来获取最终的对象，而不是直接返回FactoryBean本身。

```java
@Component
public class MyFactoryBean implements FactoryBean<Student> {
    @Override
    public Student getObject() throws Exception {
        // 自定义创建逻辑，例如使用反射
        // return Proxy.newProxyInstance(...);
        // 或者直接new
        return new Student();
    }
    @Override
    public Class<?> getObjectType() {
        return Student.class;
    }
    @Override
    public boolean isSingleton() {
        return true;
    }
}
```

![](img/5c4fea244d591c0d9b8a3f7dbeca39cd_45.png)

---

![](img/5c4fea244d591c0d9b8a3f7dbeca39cd_47.png)

## 总结与源码阅读方法论

本节课中我们一起学习了Spring Bean生命周期的13个关键步骤，理解了`BeanPostProcessor`的核心作用，并对比了`BeanFactory`与`FactoryBean`。

更重要的是，我们需要掌握阅读源码的方法论，而不仅仅是记住一个流程：

1.  **不要忽略源码中的注释**：Spring源码中的英文注释（非中文翻译）是关键思路的提示。
2.  **先梳理脉络，再扣细节**：不要一开始就深入每个方法。先画出像本节课开始那样的生命周期全景图，理解主干流程。
3.  **大胆猜测，小心验证**：Spring的方法命名非常规范，可以“见名知意”。先猜方法的作用，再通过调试或阅读来验证。
4.  **善用工具**：如果英文阅读有困难，可以使用IDE的翻译插件（如Translation）。
5.  **坚持与分解**：将庞大的源码分解成小目标。例如，今天看XML解析，明天看注解解析，后天看Bean创建。一天攻克一个点，循序渐进。
6.  **理解设计模式**：留意源码中使用的设计模式（如模板方法、工厂模式），这有助于理解代码结构。

![](img/5c4fea244d591c0d9b8a3f7dbeca39cd_49.png)

记住，阅读源码不需要特殊天赋，关键在于正确的方法和持续的练习。每个人对源码的理解可能不同，但只要能自圆其说并加深对框架的理解，就是成功的。