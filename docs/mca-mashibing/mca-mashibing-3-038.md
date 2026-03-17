# 038：Phaser 🎯

在本节课中，我们将要学习Java并发包中的一个高级同步辅助类——`Phaser`。它允许我们以分阶段的方式控制多个线程的执行，特别适用于需要多阶段协作的复杂并发场景。我们将通过一个生动的婚礼模拟例子来理解其核心概念和用法。

---

## 概述

![](img/054b6a6c206c0bd877617834bf3f4512_1.png)

![](img/054b6a6c206c0bd877617834bf3f4512_2.png)

`Phaser`，中文可理解为“阶段器”，它维护着一个表示当前执行阶段的成员变量。线程可以在不同的阶段被同步或阻塞，有的线程可能在某些阶段停止，有的则可能一直执行到结束。它适用于程序需要分多个阶段执行，且每个阶段需要特定数量的线程共同参与的场景。

## 代码示例：婚礼场景模拟

为了更好地理解`Phaser`，我们通过一个模拟婚礼的程序来演示。婚礼分为几个阶段：宾客到达、宴席、离开、以及新郎新娘入洞房。我们将用线程来模拟每位参与者。

### 参与者类定义

首先，我们定义一个`Person`类，代表婚礼的参与者。每个参与者有几种行为：到达、吃饭、离开和拥抱。

![](img/054b6a6c206c0bd877617834bf3f4512_4.png)

![](img/054b6a6c206c0bd877617834bf3f4512_6.png)

```java
class Person implements Runnable {
    private String name;

    public Person(String name) {
        this.name = name;
    }

    // 模拟耗时操作的方法
    private void milliSleep(int milliseconds) {
        try {
            Thread.sleep(milliseconds);
        } catch (InterruptedException e) {
            e.printStackTrace();
        }
    }

    public void arrive() {
        milliSleep(1000);
        System.out.println(name + " 到达现场");
    }

    public void eat() {
        milliSleep(1000);
        System.out.println(name + " 吃完");
    }

    public void leave() {
        milliSleep(1000);
        System.out.println(name + " 离开");
    }

    public void hug() {
        milliSleep(1000);
        System.out.println(name + " 拥抱");
    }

    @Override
    public void run() {
        // 每个参与者按顺序执行四个阶段的行为
        arrive();
        eat();
        leave();
        hug();
    }
}
```

### 主程序与Phaser控制

![](img/054b6a6c206c0bd877617834bf3f4512_8.png)

上一节我们定义了参与者的行为，本节中我们来看看如何用`Phaser`来控制这些行为的执行阶段。我们需要确保每个阶段的所有参与者都完成后，才能进入下一个阶段。

![](img/054b6a6c206c0bd877617834bf3f4512_10.png)

以下是主程序的编写步骤：

1.  创建一个自定义的`Phaser`子类，重写`onAdvance`方法，该方法在每个阶段屏障被突破时自动调用。
2.  在主程序中注册参与者线程。
3.  在每个参与者的行为方法中，调用`Phaser`的相应方法来实现阶段同步。

```java
// 1. 自定义Phaser，管理阶段逻辑
class MarriagePhaser extends Phaser {
    @Override
    protected boolean onAdvance(int phase, int registeredParties) {
        switch (phase) {
            case 0:
                System.out.println("所有人都到齐了！\n");
                return false; // 继续下一个阶段
            case 1:
                System.out.println("所有人都吃完了！\n");
                return false;
            case 2:
                System.out.println("所有人都离开了！\n");
                return false;
            case 3:
                System.out.println("婚礼结束，新郎新娘入洞房！\n");
                return true; // 终止Phaser，所有阶段结束
            default:
                return true;
        }
    }
}

public class TestPhaser {
    public static void main(String[] args) {
        // 2. 创建Phaser实例，并注册初始参与方数量
        MarriagePhaser phaser = new MarriagePhaser();
        phaser.bulkRegister(7); // 5位宾客 + 新郎新娘

        // 3. 创建并启动所有参与者线程
        for (int i = 0; i < 5; i++) {
            new Thread(new Person("宾客" + i), "P" + i).start();
        }
        new Thread(new Person("新郎")).start();
        new Thread(new Person("新娘")).start();
    }
}
```

### 参与者行为与Phaser同步

现在，我们需要修改`Person`类的`run`方法，使其在每个行为执行前后与`Phaser`进行交互，实现阶段同步。

以下是修改后的`Person.run()`方法：

![](img/054b6a6c206c0bd877617834bf3f4512_12.png)

![](img/054b6a6c206c0bd877617834bf3f4512_14.png)

```java
@Override
public void run() {
    // 第一阶段：到达
    arrive();
    phaser.arriveAndAwaitAdvance(); // 等待所有人到达

    // 第二阶段：吃饭
    eat();
    phaser.arriveAndAwaitAdvance(); // 等待所有人吃完

    // 第三阶段：离开
    leave();
    phaser.arriveAndAwaitAdvance(); // 等待所有人离开

    // 第四阶段：拥抱（仅限新郎新娘）
    if (name.equals("新郎") || name.equals("新娘")) {
        hug();
        phaser.arriveAndAwaitAdvance(); // 新郎新娘等待进入下一阶段（此例中为结束）
    } else {
        // 其他宾客在此阶段解除注册，不再参与后续阶段
        phaser.arriveAndDeregister();
    }
}
```

**核心方法解释：**
*   `phaser.arriveAndAwaitAdvance()`: 线程到达当前阶段屏障并等待，直到所有注册的线程都到达后，才一起进入下一个阶段。
*   `phaser.arriveAndDeregister()`: 线程到达当前阶段屏障，但随后解除自己的注册。这意味着该线程将不再参与`Phaser`后续的任何阶段。

### 执行流程图示

我们可以将整个过程想象成多个连续的栅栏（阶段）：
```
阶段0（到达） -> 阶段1（吃饭） -> 阶段2（离开） -> 阶段3（入洞房）
   7人屏障       7人屏障         7人屏障         2人屏障（仅新郎新娘）
```
1.  初始有7个线程（5宾客+2新人）注册到`Phaser`。
2.  每个阶段，所有7个线程都必须调用`arriveAndAwaitAdvance()`来突破屏障。
3.  在第三阶段（离开）之后，5位宾客调用`arriveAndDeregister()`退出，不再参与。
4.  只有新郎和新娘两个线程进入第四阶段（入洞房），当他们都到达后，`onAdvance`返回`true`，整个`Phaser`工作结束。

---

## 总结

本节课中我们一起学习了`Phaser`的基本原理和使用方法。`Phaser`是`CyclicBarrier`的增强版，它提供了更灵活的多阶段线程同步控制。关键点在于：
1.  **分阶段控制**：可以将一个复杂的并发任务划分为多个逻辑阶段。
2.  **动态注册**：线程可以在运行过程中动态地加入或退出某个阶段的同步。
3.  **自定义阶段行为**：通过重写`onAdvance`方法，可以在每个阶段屏障突破时执行特定逻辑。

![](img/054b6a6c206c0bd877617834bf3f4512_16.png)

![](img/054b6a6c206c0bd877617834bf3f4512_18.png)

虽然在实际业务开发中直接使用`Phaser`的场景可能不多，但它对于理解复杂的线程协作模型、应对高级面试问题以及实现某些特定算法（如遗传算法）非常有帮助。掌握它有助于拓宽你在并发编程领域的知识视野。