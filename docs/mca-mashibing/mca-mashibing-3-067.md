# 067：概念引入 🚀

![](img/ee712988233cc797e530448fc8e4558e_1.png)

![](img/ee712988233cc797e530448fc8e4558e_2.png)

在本节课程中，我们将开始学习SSM框架体系中的第三个核心框架——Spring MVC。我们将了解Spring MVC是什么，它解决了什么问题，以及它在整个Web应用架构中所处的位置。

---

![](img/ee712988233cc797e530448fc8e4558e_4.png)

## 什么是Spring MVC？🤔

Spring MVC是Spring Framework体系中的一个后续产品，它已经融合在Spring Web Flow中。这意味着要使用Spring MVC，我们依然需要依赖Spring的环境。

Spring MVC主要解决的是Web应用中的**控制层（Controller）**封装问题。为了更好地理解，我们先回顾一下经典的MVC设计模式。

### MVC模式回顾

MVC模式将软件架构分为三层：
*   **M (Model) - 模型层**：负责数据和业务逻辑。我们已经学习过的MyBatis框架或Spring的JdbcTemplate，就是用来封装这一层的数据操作（DAO）。
*   **V (View) - 视图层**：负责数据的展示。这通常涉及前端技术，如HTML、CSS、JavaScript、JSP等。
*   **C (Controller) - 控制层**：负责接收用户请求、调用模型处理、并决定返回哪个视图。在Java Web开发中，传统上我们使用**Servlet**技术来实现这一层。

**Spring MVC本质上就是对Servlet的封装和增强。** 我们之前可能需要直接编写Servlet，而现在可以使用Spring MVC框架来更优雅地处理。

---

## Spring MVC的核心优势 ✨

Spring MVC是Spring为展现层提供的一个基于MVC设计模式的优秀Web框架，也是目前主流的MVC框架。

以下是它的主要特点：

![](img/ee712988233cc797e530448fc8e4558e_6.png)

1.  **简化Controller开发**：Spring MVC提供了一套注解，可以让一个普通的Java类成为处理请求的Controller，而无需继承任何Servlet类（如`HttpServlet`）。这实现了代码与Servlet API的解耦。
    ```java
    // 示例：一个简单的Spring MVC Controller
    @Controller
    public class MyController {
        @RequestMapping("/hello")
        public String sayHello() {
            return "helloPage"; // 返回视图名称
        }
    }
    ```

![](img/ee712988233cc797e530448fc8e4558e_8.png)

2.  **支持REST风格URL**：它支持RESTful风格的URL设计，这可以提高URL的安全性，并减少参数的暴露。

![](img/ee712988233cc797e530448fc8e4558e_10.png)

3.  **灵活可扩展**：Spring MVC采用了松耦合、可插拔的组件结构，相比其他MVC框架（如Struts2）具有更好的扩展性和灵活性。

---

## 课程总结 📚

本节课我们一起学习了Spring MVC的基本概念。我们了解到：

*   Spring MVC是SSM框架中负责**控制层**的框架。
*   它基于MVC设计模式，是对传统**Servlet**技术的封装和增强。
*   它的主要优势包括：通过注解简化开发、支持RESTful API、以及拥有灵活可扩展的架构。

![](img/ee712988233cc797e530448fc8e4558e_12.png)

在接下来的课程中，我们将通过实际搭建一个Web项目，从传统的Servlet开发过渡到使用Spring MVC框架，让大家亲身体会Spring MVC带来的便利与强大。