# 039：ReadWriteLock读写锁

![](img/305b10d5257b7ce3db6329928ac5e58d_0.png)

![](img/305b10d5257b7ce3db6329928ac5e58d_2.png)

在本节课中，我们将要学习Java中的`ReadWriteLock`（读写锁）。读写锁是一种特殊的锁，它允许多个线程同时读取共享资源，但在写入时则要求独占访问。这种机制特别适用于“读多写少”的场景，可以显著提高程序的并发性能。

## 读写锁的核心概念

上一节我们介绍了互斥锁（排他锁）的概念。本节中我们来看看读写锁如何工作。

读写锁的核心思想是将锁分为两种：**读锁（共享锁）** 和 **写锁（排他锁）**。

*   **读锁（Read Lock / Shared Lock）**：允许多个线程同时持有。当一个线程持有读锁时，其他线程仍然可以获取读锁并读取数据，但不能获取写锁。
*   **写锁（Write Lock / Exclusive Lock）**：同一时刻只允许一个线程持有。当一个线程持有写锁时，其他线程既不能获取读锁也不能获取写锁。

这种设计解决了在“读多写少”场景下，使用普通互斥锁导致的性能瓶颈。例如，一个公司的组织结构数据，经常被查询（读操作），但很少变动（写操作）。使用读写锁可以让所有查询请求并发执行，只在更新数据时进行短暂的独占锁定。

## 读写锁的使用示例

![](img/305b10d5257b7ce3db6329928ac5e58d_4.png)

![](img/305b10d5257b7ce3db6329928ac5e58d_5.png)

![](img/305b10d5257b7ce3db6329928ac5e58d_7.png)

理解了核心概念后，我们通过一个代码示例来具体看看如何使用`ReadWriteLock`。

![](img/305b10d5257b7ce3db6329928ac5e58d_9.png)

![](img/305b10d5257b7ce3db6329928ac5e58d_11.png)

我们模拟一个包含读方法和写方法的类。读方法从共享变量中读取一个整数值，写方法则向该变量写入一个新值。

![](img/305b10d5257b7ce3db6329928ac5e58d_13.png)

![](img/305b10d5257b7ce3db6329928ac5e58d_15.png)

```java
import java.util.concurrent.locks.Lock;
import java.util.concurrent.locks.ReadWriteLock;
import java.util.concurrent.locks.ReentrantReadWriteLock;

![](img/305b10d5257b7ce3db6329928ac5e58d_17.png)

![](img/305b10d5257b7ce3db6329928ac5e58d_19.png)

public class ReadWriteLockDemo {
    private int value; // 共享资源

    // 读操作
    public void read(Lock lock) {
        try {
            lock.lock(); // 上锁
            Thread.sleep(1000); // 模拟读取耗时
            System.out.println("read over! value is: " + value);
        } catch (InterruptedException e) {
            e.printStackTrace();
        } finally {
            lock.unlock(); // 解锁
        }
    }

    // 写操作
    public void write(Lock lock, int newValue) {
        try {
            lock.lock(); // 上锁
            Thread.sleep(1000); // 模拟写入耗时
            value = newValue; // 更新值
            System.out.println("write over! new value is: " + value);
        } catch (InterruptedException e) {
            e.printStackTrace();
        } finally {
            lock.unlock(); // 解锁
        }
    }

    public static void main(String[] args) {
        // 测试1：使用普通的互斥锁（ReentrantLock）
        System.out.println("=== 测试互斥锁 ===");
        testWithMutexLock();

        // 测试2：使用读写锁（ReadWriteLock）
        System.out.println("\n=== 测试读写锁 ===");
        testWithReadWriteLock();
    }

    static void testWithMutexLock() {
        ReadWriteLockDemo demo = new ReadWriteLockDemo();
        Lock mutexLock = new java.util.concurrent.locks.ReentrantLock(); // 互斥锁

        // 启动18个读线程
        for (int i = 0; i < 18; i++) {
            new Thread(() -> demo.read(mutexLock)).start();
        }
        // 启动2个写线程
        for (int i = 0; i < 2; i++) {
            final int v = i;
            new Thread(() -> demo.write(mutexLock, v)).start();
        }
        // 等待所有线程执行完毕（此处仅为演示，实际应用中应使用CountDownLatch等工具）
        try { Thread.sleep(22000); } catch (InterruptedException e) { e.printStackTrace(); }
    }

    static void testWithReadWriteLock() {
        ReadWriteLockDemo demo = new ReadWriteLockDemo();
        // 创建读写锁
        ReadWriteLock readWriteLock = new ReentrantReadWriteLock();
        Lock readLock = readWriteLock.readLock(); // 获取读锁
        Lock writeLock = readWriteLock.writeLock(); // 获取写锁

        // 启动18个读线程，传入读锁
        for (int i = 0; i < 18; i++) {
            new Thread(() -> demo.read(readLock)).start();
        }
        // 启动2个写线程，传入写锁
        for (int i = 0; i < 2; i++) {
            final int v = i;
            new Thread(() -> demo.write(writeLock, v)).start();
        }
        // 等待所有线程执行完毕
        try { Thread.sleep(4000); } catch (InterruptedException e) { e.printStackTrace(); }
    }
}
```

![](img/305b10d5257b7ce3db6329928ac5e58d_21.png)

### 代码分析

![](img/305b10d5257b7ce3db6329928ac5e58d_23.png)

![](img/305b10d5257b7ce3db6329928ac5e58d_25.png)

以下是两个测试方法的关键区别：

![](img/305b10d5257b7ce3db6329928ac5e58d_27.png)

1.  **`testWithMutexLock`（使用互斥锁）**：
    *   所有线程（18读+2写）都竞争同一把`ReentrantLock`。
    *   由于这是排他锁，同一时刻只有一个线程能执行`read`或`write`方法。
    *   总执行时间约为 `(18 + 2) * 1秒 = 20秒`。

![](img/305b10d5257b7ce3db6329928ac5e58d_29.png)

![](img/305b10d5257b7ce3db6329928ac5e58d_31.png)

2.  **`testWithReadWriteLock`（使用读写锁）**：
    *   读线程使用`readLock`（共享锁），写线程使用`writeLock`（排他锁）。
    *   18个读线程可以**几乎同时**获取读锁并执行，因为它们之间不互斥。
    *   2个写线程是排他的，并且会阻塞所有读锁和写锁的申请。
    *   总执行时间会远少于20秒，因为读操作可以并发。

![](img/305b10d5257b7ce3db6329928ac5e58d_33.png)

![](img/305b10d5257b7ce3db6329928ac5e58d_35.png)

![](img/305b10d5257b7ce3db6329928ac5e58d_37.png)

## 读写锁的适用场景与注意事项

![](img/305b10d5257b7ce3db6329928ac5e58d_39.png)

我们已经看到了读写锁如何提升性能，现在来总结一下它的适用场景和一些关键点。

![](img/305b10d5257b7ce3db6329928ac5e58d_41.png)

读写锁适用于满足以下条件的场景：
*   **读取操作频率远高于写入操作**。
*   共享资源的数据结构较大，读取操作耗时。
*   需要保证数据的**弱一致性**（即读取的数据可能不是最新的，但不会是写了一半的脏数据）。

![](img/305b10d5257b7ce3db6329928ac5e58d_43.png)

![](img/305b10d5257b7ce3db6329928ac5e58d_45.png)

关于读写锁，需要注意以下几点：
*   **锁降级**：`ReentrantReadWriteLock`支持锁降级，即持有写锁的线程可以同时获取读锁，然后释放写锁，从而降级为读锁。这可以防止在更新数据后、其他写线程修改数据前，自己被其他读线程“挤出去”而看不到自己的更新。**但不支持锁升级**（先拿读锁再拿写锁），因为这容易导致死锁。
*   **公平性**：`ReentrantReadWriteLock`也支持公平/非公平模式，其规则会影响线程获取锁的顺序。
*   **与数据库锁的区别**：程序中的读写锁作用于**内存中的对象**，用于控制多线程访问。数据库中的锁作用于**数据库表中的记录或表**，用于控制多进程/多应用访问。两者是不同层面的概念。

![](img/305b10d5257b7ce3db6329928ac5e58d_47.png)

![](img/305b10d5257b7ce3db6329928ac5e58d_49.png)

## 总结

![](img/305b10d5257b7ce3db6329928ac5e58d_51.png)

![](img/305b10d5257b7ce3db6329928ac5e58d_53.png)

本节课中我们一起学习了Java并发包中的`ReadWriteLock`读写锁。

我们首先理解了读写锁将锁分为**读锁（共享）**和**写锁（排他）**的核心设计，这解决了“读多写少”场景下的性能问题。接着，我们通过对比使用普通互斥锁和读写锁的代码示例，直观地看到了读写锁如何允许读操作并发执行，从而大幅减少总执行时间。最后，我们讨论了读写锁的适用场景和需要注意的细节，如锁降级。

![](img/305b10d5257b7ce3db6329928ac5e58d_55.png)

掌握读写锁是优化高并发读操作性能的重要手段。在实际开发中，当遇到符合“读多写少”特点的业务时，可以考虑使用`ReentrantReadWriteLock`来提升系统吞吐量。