# 080：SpringMVC中日期类型参数的注入 📅

![](img/c5701fe33a4a9a3695e85821502ae4df_1.png)

![](img/c5701fe33a4a9a3695e85821502ae4df_3.png)

![](img/c5701fe33a4a9a3695e85821502ae4df_5.png)

![](img/c5701fe33a4a9a3695e85821502ae4df_7.png)

在本节课中，我们将要学习如何在SpringMVC中处理日期类型参数的注入。当表单提交的日期字符串需要被自动转换为Java的`Date`对象时，SpringMVC默认可能无法完成转换，我们将探讨两种解决方案。

---

## 问题引入

![](img/c5701fe33a4a9a3695e85821502ae4df_9.png)

上一节我们介绍了使用实体类接收参数。本节中我们来看看一个常见问题：日期类型的转换。

在表单提交的参数中，`birthday`字段目前使用`String`类型接收。这并不符合我们的设计初衷，正确的做法应该是使用`java.util.Date`类型的对象来接收。

当我们尝试将控制器方法的参数从`String`改为`Date`类型，并提交表单时，会遇到一个400错误。错误信息表明Spring无法将字符串`"1993-03-03"`转换为所需的`Date`类型。

![](img/c5701fe33a4a9a3695e85821502ae4df_11.png)

![](img/c5701fe33a4a9a3695e85821502ae4df_13.png)

## 解决方案一：使用`@DateTimeFormat`注解

第一种也是最推荐的方式，是使用Spring提供的`@DateTimeFormat`注解来指定日期字符串的转换格式。

![](img/c5701fe33a4a9a3695e85821502ae4df_15.png)

![](img/c5701fe33a4a9a3695e85821502ae4df_17.png)

该注解可以用于以下两个位置：
*   控制器方法的参数列表上。
*   实体类的属性上。

以下是使用`@DateTimeFormat`注解的示例代码：

```java
// 方式1：在控制器方法参数上使用注解
@RequestMapping("/testDate")
public String testDate(@DateTimeFormat(pattern = "yyyy-MM-dd") Date birthday) {
    System.out.println(birthday);
    return "success";
}

![](img/c5701fe33a4a9a3695e85821502ae4df_19.png)

![](img/c5701fe33a4a9a3695e85821502ae4df_21.png)

// 方式2：在实体类属性上使用注解
public class Person {
    private String name;
    @DateTimeFormat(pattern = "yyyy-MM-dd")
    private Date birthday;
    // getter和setter方法
}
```

![](img/c5701fe33a4a9a3695e85821502ae4df_23.png)

![](img/c5701fe33a4a9a3695e85821502ae4df_24.png)

**注解说明**：
*   `pattern`属性定义了日期字符串的格式模板。
*   `yyyy`代表四位年份。
*   `MM`代表两位月份。
*   `dd`代表两位日期。
*   如果需要时分秒，可以追加`HH:mm:ss`。

![](img/c5701fe33a4a9a3695e85821502ae4df_26.png)

配置此注解后，Spring MVC就能按照指定的格式解析字符串并成功转换为`Date`对象。

![](img/c5701fe33a4a9a3695e85821502ae4df_28.png)

![](img/c5701fe33a4a9a3695e85821502ae4df_30.png)

## 解决方案二：自定义类型转换器

第二种方式是自定义一个类型转换器。这种方式相对复杂，但可以让我们更深入地理解Spring的类型转换机制。

以下是实现自定义转换器的步骤：

**第一步：创建转换器类**
我们需要创建一个类，实现`org.springframework.core.convert.converter.Converter`接口。

```java
import org.springframework.core.convert.converter.Converter;
import java.text.SimpleDateFormat;
import java.util.Date;

public class StringToDateConverter implements Converter<String, Date> {
    // 定义日期格式
    private SimpleDateFormat dateFormat = new SimpleDateFormat("yyyy-MM-dd");

    @Override
    public Date convert(String source) {
        try {
            // 将字符串转换为Date对象
            return dateFormat.parse(source);
        } catch (Exception e) {
            throw new RuntimeException("日期转换异常");
        }
    }
}
```

**第二步：在Spring配置文件中注册转换器**
我们需要在Spring MVC的配置文件中声明转换服务工厂，并将自定义的转换器注入其中。

![](img/c5701fe33a4a9a3695e85821502ae4df_32.png)

```xml
<!-- 1. 配置转换服务工厂 -->
<bean id="conversionService" class="org.springframework.context.support.ConversionServiceFactoryBean">
    <property name="converters">
        <set>
            <!-- 2. 注入我们自定义的转换器 -->
            <bean class="com.yourpackage.StringToDateConverter"/>
        </set>
    </property>
</bean>

![](img/c5701fe33a4a9a3695e85821502ae4df_34.png)

![](img/c5701fe33a4a9a3695e85821502ae4df_36.png)

<!-- 3. 将转换服务注册到处理器适配器 -->
<mvc:annotation-driven conversion-service="conversionService"/>
```

![](img/c5701fe33a4a9a3695e85821502ae4df_38.png)

**配置说明**：
1.  我们配置了一个`ConversionServiceFactoryBean`，它是Spring的类型转换工厂。
2.  通过其`converters`属性，我们将自定义的`StringToDateConverter`加入转换器集合。
3.  最后，通过`<mvc:annotation-driven>`的`conversion-service`属性，将这个转换服务工厂注册到Spring MVC的处理器适配器中。

![](img/c5701fe33a4a9a3695e85821502ae4df_40.png)

![](img/c5701fe33a4a9a3695e85821502ae4df_42.png)

完成以上配置后，Spring MVC在处理字符串到`Date`的转换时，就会使用我们自定义的转换器。

---

![](img/c5701fe33a4a9a3695e85821502ae4df_44.png)

![](img/c5701fe33a4a9a3695e85821502ae4df_46.png)

## 总结

本节课中我们一起学习了SpringMVC中处理日期类型参数注入的两种方法。

*   **使用`@DateTimeFormat`注解**：这是**推荐的方式**，简单直接，只需在需要转换的字段或参数上添加注解并指定格式即可。
*   **自定义类型转换器**：这种方式提供了更大的灵活性，但配置步骤较为繁琐。它适用于需要全局统一日期格式，或进行更复杂类型转换的场景。

![](img/c5701fe33a4a9a3695e85821502ae4df_48.png)

对于大多数应用场景，使用`@DateTimeFormat`注解足以满足需求，建议优先采用。了解自定义转换器有助于我们理解Spring框架底层的转换机制。