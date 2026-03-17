# 079：SpringMVC参数注入 - POJO类型参数 📦

![](img/b58a2bf7955ea5705c753e4fd15b9137_1.png)

在本节课中，我们将要学习SpringMVC中一种非常便捷的参数接收方式：使用POJO（Plain Old Java Object，简单的Java对象）来接收前端提交的复杂表单数据。这种方式可以极大地简化控制器方法的参数列表，提高代码的可维护性。

![](img/b58a2bf7955ea5705c753e4fd15b9137_3.png)

上一节我们介绍了通过解耦方式接收多个独立参数，本节中我们来看看如何将它们封装到一个对象中。

## 使用POJO接收参数

首先，我们需要准备一个简单的表单页面和一个控制器方法来测试。

### 1. 准备表单页面

以下是用于提交个人信息的表单页面代码示例：

```html
<form action="getDataByPOJO" method="post">
    <p>姓名：<input type="text" name="pName" /></p>
    <p>年龄：<input type="text" name="pAge" /></p>
    <p>性别：
        <input type="radio" name="gender" value="1" />男
        <input type="radio" name="gender" value="0" />女
    </p>
    <p>爱好：
        <input type="checkbox" name="hobby" value="1" />篮球
        <input type="checkbox" name="hobby" value="2" />足球
        <input type="checkbox" name="hobby" value="3" />羽毛球
    </p>
    <p>生日：<input type="text" name="birthday" /></p>
    <p><input type="submit" value="提交" /></p>
</form>
```

这个表单包含了字符串、数字、单选框、复选框和日期等多种类型的数据。

### 2. 创建POJO实体类

为了接收上述表单数据，我们需要创建一个与之对应的Java实体类。类的属性名应与表单输入域的`name`属性保持一致。

```java
public class Person implements Serializable {
    private String pName;
    private Integer pAge;
    private String gender;
    private String[] hobby;
    private String birthday;

    // 必须提供无参构造方法
    public Person() {}

    // Getter 和 Setter 方法（此处省略，但必须存在）
    // ... 
    // 建议重写toString()方法以便调试
    @Override
    public String toString() {
        return "Person{" +
                "pName='" + pName + '\'' +
                ", pAge=" + pAge +
                ", gender='" + gender + '\'' +
                ", hobby=" + Arrays.toString(hobby) +
                ", birthday='" + birthday + '\'' +
                '}';
    }
}
```

### 3. 编写控制器方法

在控制器中，我们可以直接使用`Person`对象作为方法参数来接收所有表单数据。

![](img/b58a2bf7955ea5705c753e4fd15b9137_5.png)

![](img/b58a2bf7955ea5705c753e4fd15b9137_7.png)

```java
@RestController
@RequestMapping("/receive")
public class ReceiveDataController {

    @RequestMapping("/getDataByPOJO")
    public String getDataByPOJO(Person person) {
        // SpringMVC会自动将请求参数注入到person对象的对应属性中
        System.out.println("接收到的Person对象: " + person);
        return "success";
    }
}
```

![](img/b58a2bf7955ea5705c753e4fd15b9137_9.png)

![](img/b58a2bf7955ea5705c753e4fd15b9137_11.png)

当表单提交时，SpringMVC的处理器适配器会**自动**从`HttpServletRequest`中解析出参数，并根据参数名与`Person`类属性名的匹配关系，通过调用`setter`方法将值注入到`person`对象中。

![](img/b58a2bf7955ea5705c753e4fd15b9137_13.png)

## 核心机制与注意事项

![](img/b58a2bf7955ea5705c753e4fd15b9137_15.png)

上一节我们实践了如何使用POJO接收参数，本节中我们来深入了解一下其背后的机制和必须遵守的规则。

SpringMVC实现POJO参数注入的核心原理是**反射**。框架会查找控制器方法参数类型（例如`Person`）的`Class`对象，然后遍历请求参数，为每个参数名寻找对应的`setter`方法进行调用。

以下是使用POJO接收参数时必须注意的几个关键点：

![](img/b58a2bf7955ea5705c753e4fd15b9137_17.png)

1.  **属性名必须匹配**：表单中输入域的`name`属性值必须与POJO类中的属性名严格一致。SpringMVC依靠这个名字进行匹配和赋值。
2.  **必须提供Setter方法**：SpringMVC是通过调用属性的`setter`方法来注入值的，而非直接访问字段。如果某个属性没有`setter`方法，即使属性名匹配，该属性的值也无法被成功注入，会保持`null`或默认值。
3.  **必须有无参构造器**：SpringMVC需要先通过无参构造器实例化POJO对象，然后再通过`setter`方法注入值。因此，确保你的POJO类有一个公开的无参构造方法（默认存在，但如果定义了有参构造器，则需要显式写出无参构造器）。

## 处理特殊情况

在实际开发中，我们可能会遇到一些特殊的数据类型，例如日期、集合等。使用POJO接收参数时，这些类型可能需要额外的处理。

### 日期类型转换

表单提交的日期通常是字符串格式（如`“1993-03-03”`），而POJO中的`birthday`属性可能是`Date`类型。默认情况下，SpringMVC无法自动完成这种字符串到`Date`的转换，会导致注入失败或异常。

解决方案是为这种自定义类型配置**转换器**，我们将在后续章节详细讲解。

![](img/b58a2bf7955ea5705c753e4fd15b9137_19.png)

![](img/b58a2bf7955ea5705c753e4fd15b9137_21.png)

### 集合类型接收

![](img/b58a2bf7955ea5705c753e4fd15b9137_23.png)

如上例所示，对于复选框这类可以提交多个值的输入域，我们在POJO中可以使用数组（如`String[] hobby`）或`List`集合来接收。SpringMVC能够自动将多个同名参数值组装到数组或集合中。

![](img/b58a2bf7955ea5705c753e4fd15b9137_25.png)

本节课中我们一起学习了SpringMVC中使用POJO对象接收请求参数的方法。这种方式通过将散落的参数封装到一个业务对象中，使得控制器代码更加简洁，并且降低了与前端表单的耦合度。记住，成功使用此功能的关键在于保持参数名与属性名一致，并确保POJO类拥有正确的`setter`方法和无参构造器。在下一节，我们将探讨日期等特殊类型的参数处理。