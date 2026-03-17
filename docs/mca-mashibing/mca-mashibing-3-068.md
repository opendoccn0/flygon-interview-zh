# 068：创建并运行War项目 🚀

在本节课中，我们将学习如何使用Maven骨架（Archetype）创建一个标准的Web项目（War项目），并配置运行环境，为后续集成SpringMVC框架打下基础。

![](img/4aae7f9b12a2481ee9ddc79bcc707ac4_1.png)

![](img/4aae7f9b12a2481ee9ddc79bcc707ac4_3.png)

## 项目初始化与环境配置

![](img/4aae7f9b12a2481ee9ddc79bcc707ac4_5.png)

![](img/4aae7f9b12a2481ee9ddc79bcc707ac4_6.png)

上一节我们介绍了SpringMVC的基本概念，本节中我们来看看如何搭建一个基础的Web项目。首先，我们需要创建一个空项目作为工作空间。

![](img/4aae7f9b12a2481ee9ddc79bcc707ac4_8.png)

1.  在IDE中创建新的空项目（Empty Project），命名为 `spring_mvc`。
2.  关闭并重新打开项目，以正确显示项目根目录。

![](img/4aae7f9b12a2481ee9ddc79bcc707ac4_9.png)

![](img/4aae7f9b12a2481ee9ddc79bcc707ac4_11.png)

![](img/4aae7f9b12a2481ee9ddc79bcc707ac4_13.png)

空项目准备好之后，我们需要为项目配置Maven和Lombok插件，以确保依赖管理和代码生成功能正常工作。

以下是配置步骤：
*   进入 `File -> Settings`，在 `Build, Execution, Deployment -> Build Tools -> Maven` 中，指定本地Maven的安装路径和配置文件（`settings.xml`）。
*   在 `Settings -> Build, Execution, Deployment -> Compiler -> Annotation Processors` 中，勾选 `Enable annotation processing` 以启用Lombok注解支持。

## 使用Maven骨架创建Web模块

![](img/4aae7f9b12a2481ee9ddc79bcc707ac4_15.png)

![](img/4aae7f9b12a2481ee9ddc79bcc707ac4_17.png)

![](img/4aae7f9b12a2481ee9ddc79bcc707ac4_19.png)

配置好环境后，我们将在项目中创建一个Maven Web模块。这里我们使用 `maven-archetype-webapp` 骨架来快速生成Web项目的基本结构。

创建模块的步骤如下：
*   在项目根目录上右键，选择 `New -> Module`。
*   选择 `Maven`，并勾选 `Create from archetype`。
*   在骨架列表中，选择 `org.apache.maven.archetypes:maven-archetype-webapp`（注意不要选错）。
*   设置 `GroupId` 为 `com.msb`，`ArtifactId` 为 `spring_mvc_01`，完成创建。

![](img/4aae7f9b12a2481ee9ddc79bcc707ac4_21.png)

![](img/4aae7f9b12a2481ee9ddc79bcc707ac4_22.png)

模块创建后，IDE会自动导入。我们需要清理 `pom.xml` 文件中骨架生成的多余配置（从 `<packaging>` 标签之后到结尾的部分可以删除），然后重新点击 `Import Changes`。

![](img/4aae7f9b12a2481ee9ddc79bcc707ac4_24.png)

![](img/4aae7f9b12a2481ee9ddc79bcc707ac4_25.png)

## 完善项目目录结构

使用骨架创建的项目目录并不完整，我们需要手动补充Java源代码、资源文件及测试代码的目录。

以下是需要创建的目录及其标记方式：
*   `src/main/java`：标记为 `Sources Root`（源代码根目录）。
*   `src/main/resources`：标记为 `Resources Root`（资源文件根目录）。
*   `src/test/java`：标记为 `Test Sources Root`（测试源代码根目录）。

## 更新Web部署描述符

![](img/4aae7f9b12a2481ee9ddc79bcc707ac4_27.png)

骨架生成的 `web.xml` 版本较低。我们需要将其更新为Servlet 4.0规范的标准版本。

![](img/4aae7f9b12a2481ee9ddc79bcc707ac4_29.png)

![](img/4aae7f9b12a2481ee9ddc79bcc707ac4_31.png)

操作方法是：临时创建一个新的Java EE模块，将其中的 `web.xml` 内容复制过来，替换掉原有文件的内容，然后删除临时模块即可。更新后的 `web.xml` 头部约束声明类似如下：

```xml
<?xml version="1.0" encoding="UTF-8"?>
<web-app xmlns="http://xmlns.jcp.org/xml/ns/javaee"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://xmlns.jcp.org/xml/ns/javaee http://xmlns.jcp.org/xml/ns/javaee/web-app_4_0.xsd"
         version="4.0">
</web-app>
```

## 添加Servlet依赖与编写测试Controller

Web项目需要Servlet和JSP的API来进行编码，但这些依赖在运行时由Tomcat容器提供。因此，我们通过Maven以 `provided` 作用域导入它们。

![](img/4aae7f9b12a2481ee9ddc79bcc707ac4_33.png)

![](img/4aae7f9b12a2481ee9ddc79bcc707ac4_34.png)

![](img/4aae7f9b12a2481ee9ddc79bcc707ac4_36.png)

在 `pom.xml` 的 `<dependencies>` 节点内添加：

![](img/4aae7f9b12a2481ee9ddc79bcc707ac4_38.png)

![](img/4aae7f9b12a2481ee9ddc79bcc707ac4_39.png)

![](img/4aae7f9b12a2481ee9ddc79bcc707ac4_41.png)

![](img/4aae7f9b12a2481ee9ddc79bcc707ac4_42.png)

```xml
<!-- Servlet API -->
<dependency>
    <groupId>javax.servlet</groupId>
    <artifactId>javax.servlet-api</artifactId>
    <version>4.0.1</version>
    <scope>provided</scope>
</dependency>
<!-- JSP API -->
<dependency>
    <groupId>javax.servlet.jsp</groupId>
    <artifactId>javax.servlet.jsp-api</artifactId>
    <version>2.3.3</version>
    <scope>provided</scope>
</dependency>
```

![](img/4aae7f9b12a2481ee9ddc79bcc707ac4_44.png)

依赖导入后，我们编写一个简单的Servlet进行测试。

1.  在 `src/main/java` 下创建包 `com.msb.controller` 和类 `MyServlet`。
2.  继承 `HttpServlet`，重写 `service` 方法，实现请求转发到一个JSP页面。
3.  使用 `@WebServlet(“/myServlet.do”)` 注解配置访问路径。

示例 `MyServlet` 核心代码如下：

```java
@WebServlet("/myServlet.do")
public class MyServlet extends HttpServlet {
    @Override
    protected void service(HttpServletRequest req, HttpServletResponse resp){
        RequestDispatcher dispatcher = req.getRequestDispatcher("/first.jsp");
        dispatcher.forward(req, resp);
    }
}
```

4.  在 `webapp` 目录下创建 `first.jsp` 页面，内容为 `This is first jsp`。

## 配置服务器并运行项目

最后，我们需要在IDE中配置Tomcat服务器，并将项目部署上去。

以下是服务器配置与部署流程：
*   点击运行配置旁的 `Add Configuration`，添加一个本地的 `Tomcat Server`。
*   在 `Deployment` 选项卡中，点击 `+` 号，选择 `Artifact`，添加本项目生成的War包（例如 `spring_mvc_01:war exploded`）。
*   可以设置 `Application context`（访问上下文路径）。
*   在 `Server` 选项卡中，可以配置服务器端口、启动的浏览器、热部署策略和JDK版本。
*   点击运行按钮，IDE会自动编译项目并将其部署到Tomcat中启动。

![](img/4aae7f9b12a2481ee9ddc79bcc707ac4_46.png)

项目启动后，在浏览器中访问 `http://localhost:8080/项目上下文路径/myServlet.do`，即可看到请求被转发到 `first.jsp` 页面。

![](img/4aae7f9b12a2481ee9ddc79bcc707ac4_48.png)

## 总结

![](img/4aae7f9b12a2481ee9ddc79bcc707ac4_50.png)

![](img/4aae7f9b12a2481ee9ddc79bcc707ac4_51.png)

![](img/4aae7f9b12a2481ee9ddc79bcc707ac4_52.png)

本节课中我们一起学习了如何从零开始搭建一个可运行的Maven Web项目。我们完成了使用骨架创建模块、完善目录结构、更新配置文件、添加必要依赖、编写测试Servlet以及配置Tomcat服务器并成功运行的完整流程。这个标准的War项目将成为我们后续集成和學習SpringMVC框架的基础。