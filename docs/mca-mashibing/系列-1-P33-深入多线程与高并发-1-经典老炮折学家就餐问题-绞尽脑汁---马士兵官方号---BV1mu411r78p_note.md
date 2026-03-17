# 多线程与高并发：P33：经典老炮折学家就餐问题

在本节课中，我们将学习一个经典的并发编程问题——哲学家就餐问题。我们将从问题描述开始，逐步模拟出死锁场景，然后探讨多种解决方案，并最终实现一个高效且正确的解法。通过这个过程，你将深入理解多线程环境下的资源竞争与死锁避免策略。

## 问题描述与模拟

首先，我们来描述一下哲学家就餐问题。有五名哲学家围坐在一张圆桌旁，每人面前有一盘食物。桌上共有五根筷子，分别摆放在每两名哲学家之间。哲学家需要同时拿到他左手边和右手边的两根筷子才能开始进餐。进餐完毕后，他会放下筷子继续思考。

这个问题的核心矛盾在于：如果所有哲学家都同时拿起自己右手边的筷子，那么每个人都在等待左手边的筷子被释放，而左手边的筷子正被左边的哲学家握着。这就形成了一个循环等待，导致所有哲学家都无法进餐，即发生了**死锁**。

上一节我们介绍了问题背景，本节中我们来看看如何用面向对象的思想和Java代码来模拟这个场景。

以下是构建模拟程序的核心类：

*   **筷子类 (Chopstick)**：代表资源（筷子），每个实例就是一根筷子。
*   **哲学家类 (Philosopher)**：代表线程（哲学家）。每个哲学家线程需要获取左右两根筷子才能“进餐”。在构造时，我们需要指定他需要的左右筷子。

为了让哲学家成为独立的执行单元，我们让`Philosopher`类继承`Thread`类。每个哲学家的`run`方法模拟其行为：先尝试获取左边筷子，稍作等待后再尝试获取右边筷子，以此模拟死锁的产生条件。

```java
// 筷子类，作为锁对象
class Chopstick {
    private String name;
    public Chopstick(String name) { this.name = name; }
    @Override public String toString() { return this.name; }
}

// 哲学家类，继承Thread
class Philosopher extends Thread {
    private Chopstick left;
    private Chopstick right;
    private int index;

    public Philosopher(String name, int index, Chopstick left, Chopstick right) {
        super(name);
        this.index = index;
        this.left = left;
        this.right = right;
    }

    @Override
    public void run() {
        synchronized (left) { // 先获取左边筷子
            try {
                Thread.sleep(1000); // 模拟等待，加剧死锁发生
            } catch (InterruptedException e) {
                e.printStackTrace();
            }
            synchronized (right) { // 再尝试获取右边筷子
                System.out.println(this.getName() + " 吃完了。");
            }
        }
    }
}
```

运行上述程序，极有可能所有线程都卡在等待第二个`synchronized`块上，从而形成死锁。这完美模拟了问题描述中的场景。

![](img/77203cdc271248043f92e4dae8b83291_1.png)

![](img/77203cdc271248043f92e4dae8b83291_3.png)

## 解决方案探讨

![](img/77203cdc271248043f92e4dae8b83291_5.png)

![](img/77203cdc271248043f92e4dae8b83291_7.png)

![](img/77203cdc271248043f92e4dae8b83291_9.png)

上一节我们成功模拟出了死锁，本节中我们来看看如何解决它。首先，让我们集思广益，分析一些常见的思路及其可行性。

![](img/77203cdc271248043f92e4dae8b83291_11.png)

![](img/77203cdc271248043f92e4dae8b83291_13.png)

![](img/77203cdc271248043f92e4dae8b83291_15.png)

以下是同学们提出的一些解决方案思路：

1.  **一次性分配所有筷子（将多把锁合并为一把大锁）**：这是最直接的思路。让一个管理者持有所有筷子的锁，哲学家必须一次性申请到左右两根筷子才能进餐。这确实能避免死锁，但代价是**并发度急剧下降**，同一时间只能有一名哲学家进餐，效率太低。
2.  **设置最大等待时间后释放已占有的锁**：这个思路在理论上可行（尝试获取锁时使用`tryLock(long time, TimeUnit unit)`），但实践中很难设定一个合理的超时时间。时间设得太短，可能造成不必要的资源释放和重试；设得太长，则响应缓慢。更重要的是，多个线程可能同时超时、同时释放、又同时重新竞争，依然可能导致活锁或效率问题。
3.  **同时获取左右两把锁（原子操作）**：理想很美好，但`synchronized`关键字无法直接同时锁定两个对象。我们需要更高级的并发工具（如`ReentrantLock`配合`tryLock`）来尝试实现，但这并非`synchronized`的原生能力。
4.  **拿不到另一根筷子就释放已占有的筷子**：这个思路的关键在于“释放”。当一个线程已经持有一把锁（筷子）时，如果它主动释放这把锁去等待，就可能打破循环等待。但这需要精心的流程控制，否则可能陷入“拿起-放下-拿起”的活锁状态。

经过分析，思路1虽然正确但效率低；思路2和4实现复杂且可能不稳定；思路3用`synchronized`难以实现。那么，有没有既简单又高效的方案呢？

## 高效解决方案：破坏循环等待

答案是肯定的。死锁产生的四个必要条件之一是**循环等待**。我们只需要破坏这个条件即可。一个著名且简单的策略是：**改变其中一名或多名哲学家获取筷子的顺序**。

具体来说，让大多数哲学家（例如偶数编号的）先拿右手边的筷子，再拿左手边的；而让至少一名哲学家（例如奇数编号的）先拿左手边的，再拿右手边的。这样，他们等待资源的顺序就不再是一个统一的环，从而破坏了循环等待的条件。

以下是修改后的哲学家`run`方法代码：

```java
@Override
public void run() {
    if (index % 2 == 0) {
        // 偶数编号哲学家：先右后左
        synchronized (right) {
            try { Thread.sleep(1000); } catch (InterruptedException e) { e.printStackTrace(); }
            synchronized (left) {
                System.out.println(this.getName() + " 吃完了。");
            }
        }
    } else {
        // 奇数编号哲学家：先左后右（充当“左撇子”）
        synchronized (left) {
            try { Thread.sleep(1000); } catch (InterruptedException e) { e.printStackTrace(); }
            synchronized (right) {
                System.out.println(this.getName() + " 吃完了。");
            }
        }
    }
}
```

这个方案非常巧妙：
*   **正确性**：它彻底避免了死锁，因为资源请求的顺序图不再构成一个闭环。
*   **高效性**：相比“一把大锁”的方案，它的并发度更高。例如，哲学家P0（用筷子0和1）和哲学家P2（用筷子2和3）可以同时进餐，因为他们竞争的资源没有交集。

![](img/77203cdc271248043f92e4dae8b83291_17.png)

本节课中我们一起学习了哲学家就餐问题。我们从面向对象的角度模拟了死锁的产生，分析了几种解决思路的优缺点，并最终实现了一个通过**改变资源请求顺序来破坏循环等待**的高效解决方案。理解这个经典问题，对于掌握多线程编程中死锁的预防和解决至关重要。