# 171：RequestMapping 与 GetMapping 的区别

在本节课中，我们将要学习Spring MVC中两个核心注解`@RequestMapping`和`@GetMapping`的区别。这道题目是阿里面试中考察高级Java开发工程师对注解理解程度的典型问题，对应的薪资范围在25到30K之间。我们将通过清晰的对比，帮助你掌握这两个注解的核心差异与应用场景。

## 核心概念解析

上一节我们介绍了本课程的学习目标，本节中我们来看看这两个注解的基本定义。

`@RequestMapping`是一个通用的请求映射注解，可以标注在类或方法上。它用于将HTTP请求映射到特定的处理器类或方法。

`@GetMapping`是Spring 4.3版本引入的注解，专门用于处理HTTP GET请求。它是`@RequestMapping`的一个特化版本。

## 主要区别对比

以下是`@RequestMapping`与`@GetMapping`之间的核心区别。

1.  **作用位置不同**
    *   `@RequestMapping`可以标注在**类**上，定义类级别的请求路径前缀，具有类属性。
    *   `@GetMapping`通常只标注在**方法**上，用于精确指定处理GET请求的方法。

2.  **请求方法限定不同**
    *   `@RequestMapping`默认可以处理所有类型的HTTP请求（GET, POST, PUT, DELETE等）。也可以通过其`method`属性来指定具体的请求类型，例如：`@RequestMapping(method = RequestMethod.GET)`。
    *   `@GetMapping`是`@RequestMapping(method = RequestMethod.GET)`的简写形式，**专门且仅用于处理GET请求**。

3.  **语义与清晰度不同**
    *   `@RequestMapping`是一个笼统的描述，看到它时无法立即确定其处理的HTTP方法。
    *   `@GetMapping`是其衍生注解，目的是提高代码的清晰度和可读性。看到`@GetMapping`时，开发者能立刻知道这是一个处理GET请求的方法。同理，`@PostMapping`、`@PutMapping`等注解也是如此。

## 代码示例说明

![](img/9b5aeb6c3248c66e0e622b3afd26a580_1.png)

为了更直观地理解，我们通过代码来展示两者的用法。

**使用 @RequestMapping 的示例：**
```java
@Controller
@RequestMapping("/api/users") // 类级别路径前缀
public class UserController {

    // 处理 GET /api/users
    @RequestMapping(method = RequestMethod.GET)
    public String getUsers() {
        return "userList";
    }

    // 处理 POST /api/users
    @RequestMapping(method = RequestMethod.POST)
    public String createUser() {
        return "createUser";
    }
}
```

**使用 @GetMapping 等特化注解的示例：**
```java
@Controller
@RequestMapping("/api/products") // 类级别路径前缀
public class ProductController {

    // 专门处理 GET /api/products
    @GetMapping
    public String getProducts() {
        return "productList";
    }

    // 专门处理 POST /api/products
    @PostMapping
    public String createProduct() {
        return "createProduct";
    }
}
```
从代码可以看出，使用`@GetMapping`和`@PostMapping`使每个方法处理的HTTP请求类型一目了然，代码意图更加清晰。

## 总结

本节课中我们一起学习了Spring MVC中`@RequestMapping`和`@GetMapping`注解的核心区别。

![](img/9b5aeb6c3248c66e0e622b3afd26a580_3.png)

`@RequestMapping`是一个基础且通用的请求映射注解，功能强大，可通过`method`属性限定请求类型。而`@GetMapping`是Spring为了提升代码可读性和简洁性而提供的特化注解，它等价于`@RequestMapping(method = RequestMethod.GET)`，专门用于标记处理HTTP GET请求的方法。

在实际项目开发中，推荐使用`@GetMapping`、`@PostMapping`等组合注解，它们能使代码的意图更加明确，便于团队阅读和维护。理解这两个注解的异同，是掌握Spring Web框架和应对高级开发面试的重要基础。