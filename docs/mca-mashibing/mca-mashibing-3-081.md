# 081：SpringMVC注入List类型参数 📚

![](img/43f66a5cbeaa9d2f35ee5b655cf4955c_1.png)

![](img/43f66a5cbeaa9d2f35ee5b655cf4955c_3.png)

在本节课中，我们将要学习如何在SpringMVC中接收并封装前端提交的集合类型参数，特别是`List`集合。我们将通过一个“人”拥有多个“宠物”的实例，详细讲解如何配置表单以及如何在控制器中接收数据。

---

![](img/43f66a5cbeaa9d2f35ee5b655cf4955c_5.png)

![](img/43f66a5cbeaa9d2f35ee5b655cf4955c_7.png)

## 概述

上一节我们介绍了日期类型的参数转换。本节中，我们来看看如何接收和处理集合类型的参数。在实际开发中，我们常常会遇到需要一次提交多个同类对象的情况，例如一个人拥有多只宠物。SpringMVC提供了便捷的方式来接收这种数据。

## 创建宠物类

![](img/43f66a5cbeaa9d2f35ee5b655cf4955c_9.png)

![](img/43f66a5cbeaa9d2f35ee5b655cf4955c_11.png)

首先，我们需要创建一个`Pet`类来封装宠物的信息。这个类将作为`List`集合中的元素类型。

```java
import lombok.AllArgsConstructor;
import lombok.Data;
import lombok.NoArgsConstructor;
import java.io.Serializable;

@Data
@NoArgsConstructor
@AllArgsConstructor
public class Pet implements Serializable {
    private String name;       // 宠物名字
    private String petType;    // 宠物类型（如猫、狗）
}
```

![](img/43f66a5cbeaa9d2f35ee5b655cf4955c_13.png)

![](img/43f66a5cbeaa9d2f35ee5b655cf4955c_15.png)

**核心概念**：我们使用`@Data`、`@NoArgsConstructor`和`@AllArgsConstructor`注解来简化代码，并让类实现`Serializable`接口。

![](img/43f66a5cbeaa9d2f35ee5b655cf4955c_17.png)

![](img/43f66a5cbeaa9d2f35ee5b655cf4955c_19.png)

## 修改人员类

![](img/43f66a5cbeaa9d2f35ee5b655cf4955c_21.png)

接下来，我们需要在表示“人”的`Person`类中添加一个`List<Pet>`类型的属性，用来存储这个人拥有的所有宠物。

![](img/43f66a5cbeaa9d2f35ee5b655cf4955c_23.png)

```java
import java.util.List;

public class Person {
    // ... 其他属性（如姓名、年龄等）
    private List<Pet> pets; // 新增的宠物列表属性

    // Getter 和 Setter 方法
    public List<Pet> getPets() {
        return pets;
    }
    public void setPets(List<Pet> pets) {
        this.pets = pets;
    }
}
```

**核心概念**：将`List<Pet>`作为`Person`类的一个属性，这是SpringMVC接收集合参数的标准做法。

## 设计前端表单

为了提交多只宠物的信息，我们需要设计一个表单。关键在于表单中`<input>`元素的`name`属性命名格式。

![](img/43f66a5cbeaa9d2f35ee5b655cf4955c_25.png)

以下是表单中关于宠物信息的部分：

```html
<!-- 宠物1 -->
宠物1名字：<input type="text" name="pets[0].name" />
宠物1类型：<input type="text" name="pets[0].petType" />

![](img/43f66a5cbeaa9d2f35ee5b655cf4955c_27.png)

<!-- 宠物2 -->
宠物2名字：<input type="text" name="pets[1].name" />
宠物2类型：<input type="text" name="pets[1].petType" />
```

![](img/43f66a5cbeaa9d2f35ee5b655cf4955c_29.png)

**命名规则解释**：
*   `pets`：对应后端`Person`对象中`List<Pet>`属性的名称。
*   `[0]`、`[1]`：表示集合中元素的索引（从0开始）。
*   `.name`、`.petType`：对应`Pet`类中的属性名。

![](img/43f66a5cbeaa9d2f35ee5b655cf4955c_31.png)

这种命名方式会指示SpringMVC自动创建`Pet`对象，并放入`Person`对象的`pets`集合中。

![](img/43f66a5cbeaa9d2f35ee5b655cf4955c_33.png)

## 编写控制器方法

在控制器中，我们只需要接收一个`Person`对象作为参数即可。SpringMVC会自动完成表单数据到`Person`对象（包括其内部的`List<Pet>`）的绑定。

```java
@Controller
public class PersonController {

    @PostMapping("/addPerson")
    @ResponseBody
    public String addPerson(Person person) {
        // 直接输出接收到的Person对象，查看数据绑定是否成功
        System.out.println("接收到的Person对象: " + person);
        // 也可以单独操作宠物列表
        if (person.getPets() != null) {
            for (Pet pet : person.getPets()) {
                System.out.println("宠物: " + pet.getName() + ", 类型: " + pet.getPetType());
            }
        }
        return "success";
    }
}
```

**核心概念**：控制器方法参数直接声明为`Person person`，SpringMVC会处理所有复杂的绑定逻辑。

![](img/43f66a5cbeaa9d2f35ee5b655cf4955c_35.png)

## 注意事项与常见问题

![](img/43f66a5cbeaa9d2f35ee5b655cf4955c_37.png)

以下是使用集合参数绑定时需要注意的几个关键点：

![](img/43f66a5cbeaa9d2f35ee5b655cf4955c_39.png)

1.  **集合必须作为POJO的属性**：SpringMVC不支持直接在控制器方法参数中接收一个裸的`List<Pet>`集合。必须像本例一样，将集合作为某个POJO（如`Person`）的属性。
2.  **确保有默认构造函数**：`Pet`类必须提供无参构造函数（通过`@NoArgsConstructor`注解实现），否则Spring在创建对象实例时会失败。
3.  **索引必须连续**：表单中`pets[0]`、`pets[1]`的索引号应该是连续的。如果中间有跳跃（例如只有`pets[0]`和`pets[2]`），可能会导致`pets[1]`的值为`null`。

![](img/43f66a5cbeaa9d2f35ee5b655cf4955c_41.png)

## 总结

![](img/43f66a5cbeaa9d2f35ee5b655cf4955c_43.png)

![](img/43f66a5cbeaa9d2f35ee5b655cf4955c_45.png)

本节课中我们一起学习了如何在SpringMVC中接收`List`类型的参数。我们通过创建`Pet`类、在`Person`类中定义`List<Pet>`属性、按照特定规则`（属性名[索引].子属性名）`命名表单字段，最终在控制器中成功接收并封装了复杂的集合数据。掌握这种方法，能够高效地处理前端提交的多条关联数据。