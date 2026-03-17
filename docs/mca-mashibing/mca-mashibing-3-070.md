# 070：SpringMVC框架搭建2 🚀

![](img/8a9c626544c35d432d49023a5bb1c625_1.png)

在本节课中，我们将学习如何定义SpringMVC的控制器（Controller），并完成一个简单的请求处理流程。我们将创建一个控制器类，定义处理方法，并配置请求映射，最终实现从浏览器请求到页面跳转的完整过程。

![](img/8a9c626544c35d432d49023a5bb1c625_3.png)

---

## 定义控制器层

上一节我们介绍了SpringMVC框架的基本配置，本节中我们来看看如何编写控制器代码。

在Spring MVC框架下，我们不再需要自己继承`HttpServlet`类。取而代之的是使用特定的注解来标识一个类为控制器。

![](img/8a9c626544c35d432d49023a5bb1c625_5.png)

![](img/8a9c626544c35d432d49023a5bb1c625_7.png)

![](img/8a9c626544c35d432d49023a5bb1c625_9.png)

以下是定义控制器的步骤：

![](img/8a9c626544c35d432d49023a5bb1c625_11.png)

1.  **使用`@Controller`注解**：我们在类上添加`@Controller`注解。这个注解实际上是`@Component`注解的一个特化版本。`@Component`有三个常用的子注解：`@Repository`、`@Service`和`@Controller`。今天我们终于用到了`@Controller`。
    ```java
    @Controller
    public class MyController {
        // 类内容
    }
    ```
    这个注解的作用是：当Spring扫描到配置的包路径（例如`com.msb`）时，会发现这个类。由于它标记了`@Controller`，Spring容器会自动将其实例化为一个Bean，这与使用`@Service`实例化Service层组件是同样的道理。

![](img/8a9c626544c35d432d49023a5bb1c625_13.png)

2.  **定义处理方法**：接下来，我们需要在控制器类内部定义一个用于处理请求的方法。
    ```java
    public String firstController() {
        // 方法逻辑
    }
    ```
    *   **返回值**：这里我们将方法返回值定义为`String`。在Spring MVC中，返回`String`类型通常用于**表明请求处理后需要跳转的页面路径**。方法执行完毕后，框架会根据返回的字符串自动进行页面跳转。
    *   **参数**：与我们之前编写的Servlet不同（Servlet的`service`方法会自动获得`HttpServletRequest`和`HttpServletResponse`对象），在Spring MVC的控制器方法中，我们暂时不直接使用这些对象。接收参数和进行响应会有不同的方式，我们将在后续课程中学习。

3.  **添加请求映射**：我们需要告诉Spring MVC，当用户通过浏览器访问哪个URL时，应该调用上面定义的`firstController`方法。这通过`@RequestMapping`注解实现。
    ```java
    @RequestMapping("/firstController.do")
    public String firstController() {
        System.out.println("firstController executed.");
        return "first.jsp";
    }
    ```
    *   `@RequestMapping`：这个注解用于将HTTP请求映射到特定的处理方法上。我们在方法上添加`@RequestMapping(“/firstController.do”)`，意味着当用户访问`/firstController.do`这个路径时，就会执行`firstController`这个方法。
    *   **方法体**：我们在方法中打印了一句话用于测试，并返回字符串`”first.jsp”`，指示处理完成后跳转到`first.jsp`页面。

这种设计模式的一个优点是，我们可以在一个控制器类中定义多个处理方法，每个方法通过不同的`@RequestMapping`路径来区分。这样就避免了像纯Servlet开发那样，需要为每个功能都单独编写一个Servlet类的麻烦。

![](img/8a9c626544c35d432d49023a5bb1c625_15.png)

---

![](img/8a9c626544c35d432d49023a5bb1c625_17.png)

## 测试运行

![](img/8a9c626544c35d432d49023a5bb1c625_19.png)

![](img/8a9c626544c35d432d49023a5bb1c625_21.png)

![](img/8a9c626544c35d432d49023a5bb1c625_22.png)

控制器定义完成后，我们需要启动项目并进行测试。

![](img/8a9c626544c35d432d49023a5bb1c625_24.png)

![](img/8a9c626544c35d432d49023a5bb1c625_25.png)

![](img/8a9c626544c35d432d49023a5bb1c625_27.png)

1.  启动Tomcat服务器。
2.  打开浏览器，在地址栏输入项目的访问地址，并加上我们定义的映射路径：`http://localhost:8080/你的项目名/firstController.do`。
3.  按下回车后，你应该能观察到：
    *   浏览器的页面跳转并显示了`first.jsp`的内容（例如“This is first jsp”）。
    *   在IDE的控制台（Console）中，输出了我们预设的打印语句“firstController executed.”。

![](img/8a9c626544c35d432d49023a5bb1c625_29.png)

![](img/8a9c626544c35d432d49023a5bb1c625_31.png)

如果以上两点都符合，那么恭喜你，一个最简单的SpringMVC请求处理流程就成功运行了！

![](img/8a9c626544c35d432d49023a5bb1c625_33.png)

![](img/8a9c626544c35d432d49023a5bb1c625_35.png)

---

## 本章总结 🎯

![](img/8a9c626544c35d432d49023a5bb1c625_37.png)

![](img/8a9c626544c35d432d49023a5bb1c625_39.png)

本节课中我们一起学习了SpringMVC框架搭建的核心实践步骤。让我们快速回顾一下完成的工作：

![](img/8a9c626544c35d432d49023a5bb1c625_41.png)

![](img/8a9c626544c35d432d49023a5bb1c625_43.png)

1.  **导入依赖**：在`pom.xml`中引入了必要的依赖，主要包括Spring核心包、Spring MVC包以及Servlet/JSP API等。
2.  **配置前端控制器**：在`web.xml`中配置了`DispatcherServlet`（前端控制器），并指定了Spring MVC配置文件的位置。
3.  **编写Spring MVC配置**：在`springmvc.xml`配置文件中，设置了组件扫描的包路径，确保能发现带有`@Controller`注解的类。
4.  **开发控制器**：
    *   创建控制器类并使用`@Controller`注解标记。
    *   在类中定义处理方法，使用`@RequestMapping`注解绑定请求URL。
    *   方法返回视图（页面）名称，完成跳转。

![](img/8a9c626544c35d432d49023a5bb1c625_45.png)

至此，我们已经完成了SpringMVC应用程序从配置到编写基础代码的完整流程。这构成了后续所有复杂功能开发的基石。