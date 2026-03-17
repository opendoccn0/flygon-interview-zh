# 042：图解说明AOP的运行流程 🧩

![](img/85aced41ab0a5c88cd28986cb3651254_1.png)

在本节课中，我们将通过图解和代码追踪的方式，深入理解Spring AOP中通知（Advice）的链式调用流程。我们将看到多个通知是如何像链条一样被组织起来，并按顺序执行的。

## 概述
AOP（面向切面编程）的核心在于将横切关注点（如日志、事务）模块化。在Spring中，当一个方法被多个通知（如@Around, @Before, @After）增强时，这些通知会形成一个调用链。理解这个链是如何被创建、传递和执行的，是掌握AOP运行机制的关键。

## 链式调用模型
上一节我们介绍了通知的基本概念，本节中我们来看看多个通知是如何协作的。想象一下，我们有一个目标对象，它被一个代理对象所包装。当调用代理对象的方法时，实际上会触发一个包含多个通知的调用链。

![](img/85aced41ab0a5c88cd28986cb3651254_3.png)

这个调用链被包装在一个名为 `MethodInvocation` 的对象中。为了能够依次调用链中的每一个通知，并且让每个通知都知道“下一个”该调用谁，Spring设计了一个精巧的链式推进机制。

以下是其核心工作原理的步骤分解：

1.  **初始化链条**：所有匹配的通知会被收集并排序，放入一个链（`List`）中。此外，链的**第0个位置**会被放入一个特殊的拦截器：`ExposeInvocationInterceptor`。
2.  **创建调用上下文**：Spring会创建一个 `ReflectiveMethodInvocation`（或 `CglibMethodInvocation`）对象。这个对象是调用链的“司机”，它持有通知链的引用和一个关键的索引：`currentInterceptorIndex`（初始值为-1）。
3.  **启动链条**：调用 `proceed()` 方法启动整个链式调用过程。

![](img/85aced41ab0a5c88cd28986cb3651254_5.png)

![](img/85aced41ab0a5c88cd28986cb3651254_7.png)

## 核心流程逐步分析
现在，让我们跟随代码，一步步拆解这个调用过程。

![](img/85aced41ab0a5c88cd28986cb3651254_9.png)

![](img/85aced41ab0a5c88cd28986cb3651254_11.png)

### 第一步：进入链条并获取第一个拦截器
当调用 `proceed()` 方法时，逻辑进入 `ReflectiveMethodInvocation.proceed()`。

![](img/85aced41ab0a5c88cd28986cb3651254_13.png)

![](img/85aced41ab0a5c88cd28986cb3651254_15.png)

```java
public Object proceed() throws Throwable {
    // 判断是否所有拦截器都已执行完毕
    if (this.currentInterceptorIndex == this.interceptorsAndDynamicMethodMatchers.size() - 1) {
        // 是，则调用原始目标方法
        return invokeJoinpoint();
    }
    // 索引加1，获取下一个要执行的拦截器
    Object interceptorOrInterceptionAdvice = this.interceptorsAndDynamicMethodMatchers.get(++this.currentInterceptorIndex);
    // ... 类型判断和转换 ...
    // 调用该拦截器的 `invoke` 方法
    return ((MethodInterceptor) interceptorOrInterceptionAdvice).invoke(this);
}
```
*   **初始状态**：`currentInterceptorIndex = -1`，链的长度为6（包含`ExposeInvocationInterceptor`和5个我们定义的通知）。
*   **第一次执行**：`++this.currentInterceptorIndex` 使其变为0。获取链中第0个元素，即 `ExposeInvocationInterceptor`，然后调用它的 `invoke(this)` 方法。这里的 `this` 就是当前的 `MethodInvocation` 对象，它包含了整个调用链。

![](img/85aced41ab0a5c88cd28986cb3651254_17.png)

### 第二步：执行 `ExposeInvocationInterceptor`
这个特殊拦截器的作用是将当前的 `MethodInvocation` 对象绑定到当前线程（ThreadLocal），以便链中后续的任何通知都能获取到它。然后，它继续调用 `mi.proceed()`。

![](img/85aced41ab0a5c88cd28986cb3651254_19.png)

```java
public Object invoke(MethodInvocation mi) throws Throwable {
    // 将当前 MethodInvocation 暴露给后续拦截器使用
    MethodInvocation oldInvocation = invocation.get();
    invocation.set(mi);
    try {
        // 继续执行链中的下一个拦截器
        return mi.proceed();
    }
    finally {
        invocation.set(oldInvocation);
    }
}
```
执行完毕后，流程再次回到 `ReflectiveMethodInvocation.proceed()`。

### 第三步：执行第一个用户通知（例如 @Around）
此时在 `proceed()` 方法中：
*   `currentInterceptorIndex` 的值是0（来自上一步 `ExposeInvocationInterceptor` 的调用）。
*   `++this.currentInterceptorIndex` 使其变为1。
*   获取链中第1个元素，假设是我们的第一个 `@Around` 通知对应的拦截器（`AspectJAroundAdvice`）。
*   调用它的 `invoke(this)` 方法。

![](img/85aced41ab0a5c88cd28986cb3651254_21.png)

![](img/85aced41ab0a5c88cd28986cb3651254_23.png)

在 `@Around` 通知的方法体内，我们拥有最大的控制权。**为了能让链条继续向下执行（例如去执行 `@Before` 通知），我们必须在代码中显式地调用 `proceed()`**。

```java
@Around(“execution(* com.example.service.*.*(..))“)
public Object aroundAdvice(ProceedingJoinPoint pjp) throws Throwable {
    System.out.println(“Around 前逻辑“);
    // 此处调用 proceed()，将执行权交还给调用链，去执行下一个通知（如 @Before）
    Object result = pjp.proceed();
    System.out.println(“Around 后逻辑“);
    return result;
}
```
当执行 `pjp.proceed()` 时，实际上又调用了 `MethodInvocation.proceed()`，从而推动索引前进，获取并执行下一个通知（例如 `@Before`）。

![](img/85aced41ab0a5c88cd28986cb3651254_25.png)

![](img/85aced41ab0a5c88cd28986cb3651254_27.png)

### 第四步：递归与回溯
这个过程会递归地进行：
1.  `@Around` 调用 `proceed()` -> 链索引+1，执行 `@Before`。
2.  `@Before` 执行自身逻辑后，通常也会调用 `proceed()` -> 链索引+1，执行 `@After`（注意：`@After` 通知的逻辑会在 `proceed()` 调用**之后**才执行）。
3.  以此类推，直到链中所有前置类型的通知（`@Around`, `@Before`）都通过调用 `proceed()` 将执行权传递下去。
4.  当 `currentInterceptorIndex` 指向链中最后一个元素时，`proceed()` 方法会调用 `invokeJoinpoint()`，**这才真正执行原始的目标方法**。
5.  目标方法执行完毕后，调用栈开始逐层返回。此时，后置通知（`@After`, `@AfterReturning`, `@AfterThrowing`）以及 `@Around` 中 `proceed()` 调用之后的代码，会按照调用栈相反的顺序依次执行。

**图解关键路径**：整个调用流程就像一个深度优先的递归遍历。`proceed()` 是“向下深入”的指令，而方法返回则是“向上回溯”。`@Around` 通知包裹了整个链条，`@Before` 在目标方法前执行，`@After`/`@AfterReturning`/`@AfterThrowing` 在目标方法后执行。

![](img/85aced41ab0a5c88cd28986cb3651254_29.png)

### 为什么需要链式结构？
你可能会问：为什么不直接硬编码执行顺序，比如先`@Around`，再`@Before`，最后`@After`？

![](img/85aced41ab0a5c88cd28986cb3651254_31.png)

链式结构的**核心优势在于灵活性**：
*   **顺序可配置**：通知的执行顺序可以通过 `@Order` 注解或实现 `Ordered` 接口来灵活调整，而不是固定的。
*   **动态适配**：链在运行时构建，可以方便地插入或移除拦截器。
*   **责任链模式**：这是经典的责任链设计模式的应用，每个通知只关注自己的逻辑和是否传递请求，使得结构清晰、耦合度低。

## 总结
本节课中我们一起学习了Spring AOP通知链的详细执行流程。我们了解到：
1.  多个通知被组织成一个有序的调用链，存储于 `MethodInvocation` 对象中。
2.  `ExposeInvocationInterceptor` 是一个特殊的起点，用于暴露调用上下文。
3.  通过 `currentInterceptorIndex` 索引的递增，来依次激活链中的每个通知拦截器。
4.  在 `@Around` 通知中**必须调用 `proceed()`** 来推动链条前进。
5.  整个执行过程是递归式的：`proceed()` 调用推动“深入”，方法返回触发“回溯”，从而完美实现了前置、环绕、后置通知的正确执行时序。

![](img/85aced41ab0a5c88cd28986cb3651254_33.png)

理解这个流程，对于编写正确的AOP代码和调试复杂的切面行为至关重要。