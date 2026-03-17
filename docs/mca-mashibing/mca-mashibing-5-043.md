# 043：AOP中的拦截器链是如何调用的？

![](img/e9a878686c2bf3962d4a30ffc60a6761_1.png)

![](img/e9a878686c2bf3962d4a30ffc60a6761_3.png)

![](img/e9a878686c2bf3962d4a30ffc60a6761_5.png)

在本节课中，我们将深入探讨Spring AOP框架中拦截器链的调用机制。我们将通过源码调试的方式，观察拦截器链的构建、排序以及执行流程，并理解其设计背后的原因。

## 拦截器链的构建与排序

![](img/e9a878686c2bf3962d4a30ffc60a6761_7.png)

上一节我们介绍了AOP代理的创建过程，本节中我们来看看拦截器链是如何被调用和执行的。

![](img/e9a878686c2bf3962d4a30ffc60a6761_9.png)

首先，程序会获取到当前方法对应的拦截器链。这个链的顺序并非固定不变，而是由Spring内部机制动态决定的。

![](img/e9a878686c2bf3962d4a30ffc60a6761_11.png)

![](img/e9a878686c2bf3962d4a30ffc60a6761_1.png)

为了验证这一点，我们可以进行一个实验。在注解配置方式下，即使我们移除了所有通知（Advice）上的 `@Order` 注解，拦截器链的顺序依然存在。

![](img/e9a878686c2bf3962d4a30ffc60a6761_3.png)

![](img/e9a878686c2bf3962d4a30ffc60a6761_13.png)

![](img/e9a878686c2bf3962d4a30ffc60a6761_15.png)

移除 `@Order` 注解后，重新启动程序并观察链的顺序。我们发现，顺序变为：`Around` -> `Before` -> `After` -> `AfterReturning` -> `AfterThrowing`。

![](img/e9a878686c2bf3962d4a30ffc60a6761_17.png)

![](img/e9a878686c2bf3962d4a30ffc60a6761_5.png)

这个顺序与基于XML配置文件方式得到的顺序可能不同。这说明顺序并非硬编码，而是由Spring动态计算得出的。

## 链式调用的核心：拓扑排序

那么，这个顺序是由什么决定的呢？关键在于源码中的一个方法：`sortAdvisors`。

![](img/e9a878686c2bf3962d4a30ffc60a6761_19.png)

```java
// 这是一个简化的示意代码，表示对通知进行排序
List<Advisor> sortedAdvisors = sortAdvisors(advisors);
```

![](img/e9a878686c2bf3962d4a30ffc60a6761_21.png)

`sortAdvisors` 方法内部使用了一种叫做“部分排序”或“拓扑排序”的算法。拓扑排序的结果可能不是唯一的。例如，对于有向图 A->B, A->C, B->D, C->D，可能的拓扑排序结果有 `A, B, C, D` 或 `A, C, B, D`。

![](img/e9a878686c2bf3962d4a30ffc60a6761_13.png)

Spring采用这种设计是为了支持更灵活的AOP配置。考虑以下情况：
*   `Around` 和 `Before` 通知谁先执行，对业务逻辑影响不大。
*   如果用户自定义了通知（Advice），硬编码的顺序将无法处理。
*   在实际工作中，我们可能只使用部分通知类型（如只用 `@Before` 和 `@AfterReturning`）。

因此，每次方法调用时，Spring都需要从当前链结构中获取最新排好序的下一个要执行的通知。链式结构（`MethodInvocation` 或 `ProxyChain`）正是为了维系和遍历这个动态顺序而存在的。它封装了公共的调用逻辑，使得每个通知无需关心下一个是谁，只需从链中获取即可，这是一种更优雅、更灵活的设计。

## 拦截器链的执行流程

理解了链的构建，我们来看它的执行过程。链的执行核心是递归或循环调用 `proceed()` 方法。

![](img/e9a878686c2bf3962d4a30ffc60a6761_23.png)

以下是链式调用的核心逻辑示意：

![](img/e9a878686c2bf3962d4a30ffc60a6761_25.png)

![](img/e9a878686c2bf3962d4a30ffc60a6761_27.png)

```java
// 伪代码，展示链式调用过程
public Object proceed() throws Throwable {
    if (this.currentInterceptorIndex == this.interceptorsAndDynamicMethodMatchers.size() - 1) {
        // 如果已经是链上的最后一个元素，则调用目标方法本身
        return invokeJoinpoint();
    }
    // 获取链上的下一个拦截器
    Object interceptorOrInterceptionAdvice = this.interceptorsAndDynamicMethodMatchers.get(++this.currentInterceptorIndex);
    // 如果是拦截器，则调用其invoke方法，并将自身（链）作为参数传入
    if (interceptorOrInterceptionAdvice instanceof MethodInterceptor) {
        MethodInterceptor mi = (MethodInterceptor) interceptorOrInterceptionAdvice;
        return mi.invoke(this);
    }
    // ... 其他处理
}
```

![](img/e9a878686c2bf3962d4a30ffc60a6761_29.png)

现在，让我们通过调试来观察 `Around` 和 `Before` 通知的执行，以及目标方法是在何时被调用的。

![](img/e9a878686c2bf3962d4a30ffc60a6761_31.png)

1.  程序首先获取链，并开始执行 `proceed()`。
2.  第一个执行的是 `ExposeInvocationInterceptor`（用于暴露调用上下文）。
3.  第二个执行的是 `Around` 通知。在 `Around` 通知的 `invoke` 方法中，它会调用 `proceed()`，从而触发链向下一个通知。
4.  第三个执行的是 `Before` 通知。`Before` 通知执行其增强逻辑后，同样会调用 `proceed()`。
5.  关键点来了：当链上的 `Before` 通知调用 `proceed()` 后，会获取到下一个通知。但在某个时刻（通常是所有“前置”处理完成后的那个通知内部），代码会判断是否已经到达需要调用目标方法的时机。这个调用发生在链的推进过程中，具体是由某个拦截器（通常是`MethodInterceptor`的某个实现）在适当的时机调用 `invokeJoinpoint()` 来完成的。

![](img/e9a878686c2bf3962d4a6761_40.png)

![](img/e9a878686c2bf3962d4a30ffc60a6761_33.png)

![](img/e9a878686c2bf3962d4a30ffc60a6761_34.png)

简单来说，目标方法的调用被封装在链的某个环节中。`Before` 通知执行后，链继续推进，最终会由一个特定的拦截器触发对原始目标方法的调用，然后结果再沿着链返回，从而执行 `AfterReturning`、`AfterThrowing` 或 `Around` 的后半部分逻辑。

![](img/e9a878686c2bf3962d4a30ffc60a6761_36.png)

## 如何实现自定义的AOP功能

![](img/e9a878686c2bf3962d4a30ffc60a6761_38.png)

了解了拦截器链的调用机制后，我们可以思考如何基于此实现自己的AOP功能，例如声明式事务。

![](img/e9a878686c2bf3962d4a30ffc60a6761_40.png)

其核心步骤如下：
1.  **定义通知（Advice）**：创建一个实现 `MethodInterceptor` 接口的类，在其中编写你的横切逻辑（如开启事务、提交/回滚事务）。
2.  **定义切点（Pointcut）**：指定你的通知在哪些类的哪些方法上生效。
3.  **组装顾问（Advisor）**：将通知和切点组合成一个 `Advisor`。
4.  **交给Spring管理**：通过注解或配置，将 `Advisor` 注册到Spring容器中。Spring在创建Bean的代理时，会自动将其加入拦截器链。

当目标方法被调用时，你的自定义拦截器就会按照链的顺序被执行，从而实现统一的横切功能。

## 总结

本节课中我们一起学习了Spring AOP拦截器链的调用原理。

*   **链的构建**：拦截器链的顺序由Spring通过拓扑排序动态生成，而非固定不变，这提供了极大的灵活性以支持各种通知组合和自定义扩展。
*   **链的执行**：通过一个链式对象（如 `MethodInvocation`）来递归调用 `proceed()` 方法，依次执行链上的每个拦截器，并在合适的时机调用原始目标方法。
*   **设计精髓**：将调用上下文封装在链对象中并传递，使得每个通知职责单一，无需知道链的全貌，只需从链中获取下一个执行项即可。这种设计模式是责任链模式在Spring中的经典应用。
*   **实践指导**：理解此机制是深度掌握Spring AOP和实现自定义切面功能的基础。通过实现 `MethodInterceptor` 并管理好调用链，我们可以创造出如 `@Transactional` 这样强大的企业级功能。

![](img/e9a878686c2bf3962d4a30ffc60a6761_42.png)

通过阅读和调试源码，我们不仅知道了AOP“如何工作”，更理解了其“为何这样设计”，这对于提升技术架构能力至关重要。