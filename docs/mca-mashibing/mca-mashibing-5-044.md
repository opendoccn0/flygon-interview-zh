# 044：AOP 的实现原理 🔍

在本节课中，我们将深入探讨 Spring AOP 的核心实现原理。我们将通过分析源码执行流程，理解通知链是如何被组织、递归调用，并最终执行目标方法的。同时，我们也会探讨这种设计带来的扩展性优势，并了解 Spring 自身（如事务管理）是如何利用这一机制实现复杂功能的。

## 通知链的递归执行流程 🔄

上一节我们介绍了 AOP 的基本概念，本节中我们来看看通知链是如何具体工作的。核心在于 `MethodInvocation.proceed()` 方法的递归调用。

它会调用链中的下一个通知执行。因此，在执行 `proceed()` 之后，流程会回到上级调用者，并获取下一个通知，例如 `AfterReturningAdvice`。

![](img/a3e1297b6d3f84d8d3d7dfe784ea0b11_1.png)

当执行完 `AfterReturningAdvice` 后，流程继续向下，再次调用 `proceed()`。这又会回到上级，获取下一个通知，例如 `AfterThrowingAdvice`。

流程继续向下，调用 `invoke` 方法后，最终会回到我们当前的目标方法调用链中。此时，所有前置通知的递归调用都已完成。

完成之后，流程继续。执行 `invokeJoinpoint()`，这会进入并执行目标对象的具体业务逻辑。

所以你会发现一个关键现象：只有在递归执行完所有前置通知链之后，才会执行具体的目标方法逻辑。而每次递归调用，都是为了将链中的执行逻辑排列清楚。

![](img/a3e1297b6d3f84d8d3d7dfe784ea0b11_1.png)

![](img/a3e1297b6d3f84d8d3d7dfe784ea0b11_3.png)

因此，通知排序和执行的最本质目的是：**只有当所有的通知执行完毕之后，才会调用实际的目标方法**。而之前调用的各种 `Advice`，只是为了确定通知的执行顺序，将链中的执行逻辑罗列清楚，并按照既定顺序进行返回操作。

![](img/a3e1297b6d3f84d8d3d7dfe784ea0b11_5.png)

由此我们可以得出一个结论：
*   `AfterReturningAdvice` 和 `AfterThrowingAdvice` 都是在实际的业务逻辑代码**之后**执行的。
*   而 `BeforeAdvice` 和 `AroundAdvice` 的前半部分，则是在具体的业务逻辑代码**之前**执行的。

所以，无论我们如何遍历这个调用链，都只是为了将前置和后置的这些方法逻辑排列清楚。

![](img/a3e1297b6d3f84d8d3d7dfe784ea0b11_7.png)

![](img/a3e1297b6d3f84d8d3d7dfe784ea0b11_3.png)

当目标方法执行完毕并返回后，流程开始原路返回。此时，第一个执行的后置通知是哪一个？是 `AfterThrowingAdvice` 吗？还是 `AroundAdvice` 的后半部分？

这个链的另一个目的就在于此：**组织返回路径**。执行逻辑在最后才发生，那么在原路返回时，会根据执行结果选择不同的路径。
*   如果目标方法抛出异常，则走 `AfterThrowingAdvice` 分支。
*   如果目标方法正常返回，则走 `AfterReturningAdvice` 分支。

![](img/a3e1297b6d3f84d8d3d7dfe784ea0b11_7.png)

让我们跟踪返回路径：返回，再返回。检查当前是哪个类？`AfterThrowingAdvice`。方法有异常吗？没有异常，所以直接跳过，继续返回。

再返回，到达 `AfterReturningAdvice`，执行其中的逻辑。执行完毕后，继续返回。

此时，具体业务逻辑（`Around` 环绕通知包裹的部分）已执行完毕。接下来是 `AfterReturningAdvice` 执行结束。

![](img/a3e1297b6d3f84d8d3d7dfe784ea0b11_9.png)

然后继续返回，下一个是谁？是 `AfterAdvice`。执行完 `AfterAdvice` 后，还需要执行 `BeforeAdvice` 吗？不需要了。

最后返回的是谁？是 `AroundAdvice` 的后半部分。执行完 `AroundAdvice` 的后半部分，整个调用链才真正执行结束。

最终结果再层层返回，得到结果（例如 `result = 2`），然后打印输出。

![](img/a3e1297b6d3f84d8d3d7dfe784ea0b11_11.png)

![](img/a3e1297b6d3f84d8d3d7dfe784ea0b11_9.png)

看明白了吗？整个机制的核心就是为了维护当前调用链的具体调用逻辑和调用关系。如果你把目标方法的执行放在 `BeforeAdvice` 后面，对吗？不对。它是在所有 `Advice` 都递归执行完成之后，在最后一步才被调用的。而前面的所有步骤，都只是为了捋清对应的执行顺序而已。

![](img/a3e1297b6d3f84d8d3d7dfe784ea0b11_11.png)

![](img/a3e1297b6d3f84d8d3d7dfe784ea0b11_13.png)

那么，完整的执行顺序是怎样的？
1.  `AroundAdvice` 前半部分
2.  `BeforeAdvice`
3.  目标方法
4.  `AfterAdvice`
5.  `AfterReturningAdvice` / `AfterThrowingAdvice`
6.  `AroundAdvice` 后半部分

即：`Around`（前） -> `Before` -> `Method` -> `After` -> `AfterReturning/Throwing` -> `Around`（后）。理解清楚这个顺序至关重要。

![](img/a3e1297b6d3f84d8d3d7dfe784ea0b11_13.png)

## 设计复杂性与扩展性 ⚙️

理解清楚执行流程后，我们来看下面这个问题，这也是本节课的核心之一。我们需要思考：如果源码设计得过于简单，会在哪个方面有缺失？

毫无疑问，是**扩展性**。Spring 框架中的所有代码，即使看起来复杂、抽象出了大量接口，其最主要的目的之一就是为了提供强大的扩展能力。请永远记住，Spring 框架是 Spring 全家桶的基石和底层支撑。如果它的扩展性不好，那么我们现在使用的 Spring Boot、Spring Cloud 都将不复存在。

不可能每次推出新框架或功能，都进行一次历史性的变革、重写所有代码。Spring 的设计允许在原有基础上平稳地扩展和集成新功能。

与我们通常对“拦截器链”的简单理解（一个接一个地顺序调用）不同，Spring AOP 通过 `MethodInvocation` 和递归机制，在外层提供了一个更灵活、更强大的组织空间。这种设计虽然理解起来稍复杂，但带来了巨大的灵活性。

## 实践：如何实现统一事务管理 💡

最后，我们来讨论一个实际问题：如果要通过 AOP 的方式自己实现一个统一的事务管理功能，应该怎么做？

首先，分析事务处理的核心逻辑，它与简单的日志处理不同：

以下是事务处理的基本步骤：
1.  **开启阶段**：打开数据库连接，准备事务对象。
2.  **执行阶段**：执行具体的数据库操作（业务逻辑）。
3.  **结束阶段（分两种情况）**：
    *   **成功**：提交事务。
    *   **失败（异常）**：回滚事务。

如果让我们自己用 AOP 实现，需要选择对应的通知类型：
*   **开启事务**：使用 `BeforeAdvice`。
*   **提交事务**：使用 `AfterReturningAdvice`。
*   **回滚事务**：使用 `AfterThrowingAdvice`。

那么，能否用一个通知搞定所有事情？可以，使用 `AroundAdvice`（环绕通知）。在 `AroundAdvice` 内部，我们可以手动嵌入开启、提交/回滚的逻辑。

事实上，Spring 正是这么做的。我们来看 `TransactionInterceptor` 这个类。

![](img/a3e1297b6d3f84d8d3d7dfe784ea0b11_15.png)

![](img/a3e1297b6d3f84d8d3d7dfe784ea0b11_15.png)

在 `TransactionInterceptor` 中，核心方法是 `invoke`。我们知道每个通知最终都会调用 `invoke` 方法。在其内部，会调用 `invokeWithinTransaction` 方法。

进入该方法，可以看到清晰的逻辑：
1.  在 `proceedWithInvocation`（执行目标业务逻辑）**之前**，是准备事务对象、打开连接等操作。
2.  在执行具体逻辑的 `try-catch` 块中：
    *   如果捕获到异常，则调用 `completeTransactionAfterThrowing` 进行回滚。
    *   如果正常执行，则调用 `commitTransactionAfterReturning` 进行提交。

![](img/a3e1297b6d3f84d8d3d7dfe784ea0b11_17.png)

这不正是我们前面分析的三个步骤吗？Spring 将其融合在一个 `AroundAdvice`（具体是 `MethodInterceptor`）中实现了。

这揭示了一个重要理念：Spring 原生提供的五种通知类型（Before, After, Around, AfterReturning, AfterThrowing）只是一种内置支持模板。

![](img/a3e1297b6d3f84d8d3d7dfe784ea0b11_17.png)

![](img/a3e1297b6d3f84d8d3d7dfe784ea0b11_19.png)

开发者或 Spring 自身在实现复杂功能（如事务）时，**并不被强制要求严格使用这五种模板**。例如，`TransactionInterceptor` 就只实现了 `MethodInterceptor` 接口（即 `Around` 通知的底层接口），而没有直接实现 `Before` 或 `After` 接口。

![](img/a3e1297b6d3f84d8d3d7dfe784ea0b11_21.png)

![](img/a3e1297b6d3f84d8d3d7dfe784ea0b11_19.png)

框架提供原生支持，但更牛的地方在于其允许并鼓励这种灵活的扩展。你可以借鉴各种通知的模式，编写最适合自己需求的拦截逻辑，而不必拘泥于固定的形式。这就是 Spring 框架强大扩展性和生命力的体现。

![](img/a3e1297b6d3f84d8d3d7dfe784ea0b11_23.png)

## 总结 📝

![](img/a3e1297b6d3f84d8d3d7dfe784ea0b11_21.png)

本节课中我们一起深入学习了 Spring AOP 的实现原理。
1.  我们剖析了通知链通过 `MethodInvocation.proceed()` 进行递归调用的完整流程，理解了“所有前置通知执行完毕后才执行目标方法”的核心机制。
2.  我们探讨了 Spring 源码复杂设计背后的目的——为了极致的扩展性，这是整个 Spring 生态繁荣的基石。
3.  我们以事务管理为例，看到了 Spring 如何灵活运用 AOP 机制（不局限于原生通知模板）来实现复杂的企业级功能，这为我们设计自己的切面提供了重要思路。

![](img/a3e1297b6d3f84d8d3d7dfe784ea0b11_23.png)

通过本课的学习，你不仅应该明白 AOP 如何工作，更应体会到框架设计中对扩展性和灵活性的深刻考量。