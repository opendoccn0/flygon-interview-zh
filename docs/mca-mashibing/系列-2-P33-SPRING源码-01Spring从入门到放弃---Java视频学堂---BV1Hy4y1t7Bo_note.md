# Spring源码解析：01：IOC底层实现机制与反射基础

![](img/1f44beac80578790363453f33457265b_1.png)

在本节课中，我们将要学习Spring框架中IOC（控制反转）的底层实现机制。我们将从最基础的Java反射开始，逐步理解Spring是如何通过反射来实现依赖注入的，并尝试自己模拟实现一个简单的依赖注入功能。

## 反射基础回顾

上一节我们介绍了IOC的核心思想，本节中我们来看看其底层实现的关键技术——反射。反射是Java语言提供的一种在运行时检查或修改类、方法、属性等程序结构的能力。

### 反射的基本操作

以下是使用反射获取类信息和操作对象的基本步骤：

1.  **获取Class对象**：有三种方式可以获取一个类的Class对象。
    *   `Class.forName("全限定类名")`
    *   `类名.class`
    *   `对象.getClass()`

2.  **获取类的成员**：通过Class对象可以获取类的构造器、方法和属性。
    *   `getDeclaredFields()`：获取所有声明的属性。
    *   `getDeclaredField(“属性名”)`：获取指定名称的属性。

3.  **访问私有成员**：默认情况下，反射无法访问私有成员。需要调用`setAccessible(true)`方法来开启访问权限。

4.  **通过反射调用方法**：获取到Method对象后，可以使用`invoke(对象, 参数...)`来调用方法。

### 一个简单的反射示例

让我们通过一个简单的例子来演示如何使用反射为对象的属性赋值。假设我们有一个`UserController`类，它依赖于`UserService`类。

```java
// UserService类
public class UserService {
    public void doSomething() {
        System.out.println("UserService is working...");
    }
}

// UserController类
public class UserController {
    private UserService userService; // 需要被注入的属性
    // ... 其他代码
}
```

现在，我们不使用`new`关键字，而是通过反射来为`userService`属性赋值：

```java
@Test
public void testReflectionInjection() throws Exception {
    // 1. 创建目标对象和依赖对象
    UserController userController = new UserController();
    UserService userService = new UserService();

    // 2. 获取UserController的Class对象
    Class<?> clazz = userController.getClass();

    // 3. 获取名为“userService”的属性
    Field userServiceField = clazz.getDeclaredField("userService");

    // 4. 因为属性是private的，需要设置可访问
    userServiceField.setAccessible(true);

    // 5. 通过反射为属性赋值
    userServiceField.set(userController, userService);

    // 6. 验证注入是否成功（此处仅为演示，实际Controller中应有getter方法）
    // 如果userController内部的userService不为null，则说明注入成功
    System.out.println("Injection completed.");
}
```

这段代码的核心逻辑是：**通过反射机制，绕过了正常的对象创建和属性赋值流程，在运行时动态地将一个对象（UserService）设置到另一个对象（UserController）的私有属性中**。这正是Spring IOC容器在背后为我们做的事情的简化版。

## 从反射到自定义注解

![](img/1f44beac80578790363453f33457265b_3.png)

![](img/1f44beac80578790363453f33457265b_5.png)

上一节我们使用原生反射完成了依赖注入，但在Spring中，我们通常使用`@Autowired`这样的注解。本节中我们来看看如何结合反射与自定义注解，模拟实现类似`@Autowired`的功能。

### 创建自定义注解

![](img/1f44beac80578790363453f33457265b_7.png)

首先，我们定义一个自己的`@MyAutowired`注解。

```java
import java.lang.annotation.ElementType;
import java.lang.annotation.Retention;
import java.lang.annotation.RetentionPolicy;
import java.lang.annotation.Target;

@Retention(RetentionPolicy.RUNTIME) // 注解在运行时保留
@Target(ElementType.FIELD) // 注解只能用在字段上
public @interface MyAutowired {
}
```

### 使用注解和反射实现依赖注入

接下来，我们修改`UserController`，使用自定义的注解。

```java
public class UserController {
    @MyAutowired // 使用我们自定义的注解
    private UserService userService;
    // ... 其他代码
}
```

然后，我们编写一个方法，来扫描带有`@MyAutowired`注解的属性并自动注入依赖。

![](img/1f44beac80578790363453f33457265b_9.png)

![](img/1f44beac80578790363453f33457265b_11.png)

![](img/1f44beac80578790363453f33457265b_13.png)

```java
@Test
public void testAnnotationInjection() throws Exception {
    // 1. 创建目标对象
    UserController userController = new UserController();

    // 2. 获取Class对象
    Class<?> clazz = userController.getClass();

    // 3. 遍历所有声明的属性
    Field[] declaredFields = clazz.getDeclaredFields();
    for (Field field : declaredFields) {
        // 4. 判断属性上是否有@MyAutowired注解
        if (field.isAnnotationPresent(MyAutowired.class)) {
            // 5. 开启私有属性访问权限
            field.setAccessible(true);
            // 6. 获取属性的类型（例如：UserService.class）
            Class<?> fieldType = field.getType();
            // 7. 创建该类型的实例（这里简单调用无参构造，Spring实际更复杂）
            Object fieldValue = fieldType.newInstance();
            // 8. 将创建好的实例注入到目标对象的属性中
            field.set(userController, fieldValue);
            System.out.println("Injected “" + field.getName() + "” with type: " + fieldType.getName());
        }
    }
    // 至此，userController的userService属性已被自动注入
}
```

这个示例演示了Spring框架实现自动装配的核心原理：
1.  **扫描**：通过反射获取类中的所有属性。
2.  **识别**：检查属性上是否标记了特定的注解（如`@Autowired`, `@Resource`）。
3.  **解析**：获取需要注入的依赖的类型。
4.  **创建与注入**：根据类型从容器中查找或创建Bean实例，并通过反射将其注入。

## 总结

本节课中我们一起学习了Spring IOC容器的底层实现基石——Java反射机制。

*   我们首先回顾了反射的基本概念和操作，包括获取Class对象、访问类成员以及调用方法。
*   接着，我们通过一个手动使用反射为对象属性赋值的例子，直观地理解了依赖注入在代码层面是如何发生的。
*   最后，我们结合自定义注解，模拟了Spring的`@Autowired`自动装配过程，揭示了Spring通过“扫描-识别-解析-注入”的流程来管理对象依赖关系的核心思想。

![](img/1f44beac80578790363453f33457265b_15.png)

理解反射是阅读Spring源码的重要前提。Spring源码虽然庞大复杂，但其最核心的IOC和AOP功能，都建立在反射这一Java基础特性之上。掌握了这个基础，我们就能更从容地深入探索Spring框架的内部世界。