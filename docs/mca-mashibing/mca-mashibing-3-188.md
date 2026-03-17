# 188：网络IO变化模型

在本节课中，我们将要学习网络IO模型的核心概念，包括同步、异步、阻塞、非阻塞等术语的含义，并通过追踪Java程序的系统调用，深入理解BIO（阻塞IO）模型的工作机制。我们将使用简单的代码示例和Linux命令，让初学者也能清晰地掌握这些知识。

---

## 核心概念梳理

在开始学习网络IO模型之前，我们先来梳理面试中常问的一些关键术语和概念。目的是把这些东西学明白。

首先，你会听到关于IO模型的几个基本概念：**同步**、**异步**、**阻塞**、**非阻塞**。

它们的组合模型有以下几种：
*   **同步阻塞**
*   **同步非阻塞**
*   **异步非阻塞**

**注意**：没有“异步阻塞”模型。因为异步操作本身就不应该阻塞，如果异步还阻塞，那就成了矛盾。

在Linux系统中，异步IO（AIO）的实现并不像Windows那样成熟和统一。这背后有历史和技术生态的原因。Linux内核是开源的，由全球开发者共同维护，各个厂商（如Oracle、IBM）都希望内核能按照自己产品的需求来实现AIO，导致标准难以统一。而Windows系统由微软统一控制，可以强制在内核层面实现完整的异步支持，让应用程序开发更简单。

![](img/62f4d511dd232886ea3ca2bb3657d9ac_1.png)

简单来说：
*   **同步/异步** 关注的是**消息通信机制**。
    *   同步：调用者需要主动等待或轮询结果。
    *   异步：调用发出后，调用者可以继续执行，结果由被调用者通过状态、通知或回调来告知。
*   **阻塞/非阻塞** 关注的是**程序在等待调用结果时的状态**。
    *   阻塞：调用结果返回前，当前线程会被挂起。
    *   非阻塞：在不能立刻得到结果时，该调用不会阻塞当前线程。

在Linux中，IO操作主要是**同步**的。程序在发起读/写操作后，需要自己去等待或检查数据是否就绪。但这个等待过程可以是**阻塞**的（一直等），也可以是**非阻塞**的（等一会儿就去做别的事，过会儿再来检查）。

---

## 实验环境与工具

在接下来的学习中，我们会使用 `strace` 命令来追踪Java程序的系统调用，尤其关注那些与IO相关的实现。

`strace` 是一个强大的Linux诊断、调试工具，它可以追踪一个进程执行时所做的**系统调用**（system calls）和接收到的**信号**。

我们将通过一个简单的Java Socket服务器程序，观察它在不同IO模型下的行为。

---

## BIO模型代码示例与分析

上一节我们介绍了核心概念，本节中我们来看看最基础的BIO（阻塞IO）模型是如何工作的。

我们先从一个最基本的Java Socket服务器代码开始。这是一个精简版，使用默认参数。

```java
// TestSocket.java
import java.io.*;
import java.net.*;

public class TestSocket {
    public static void main(String[] args) throws Exception {
        ServerSocket server = new ServerSocket(8090);
        System.out.println("step1: new ServerSocket(8090)");
        while (true) {
            Socket client = server.accept(); // 阻塞点1：等待客户端连接
            System.out.println("step2: client connected, port: " + client.getPort());
            // 为每个客户端连接创建一个新线程进行处理
            new Thread(() -> {
                try {
                    InputStream in = client.getInputStream();
                    BufferedReader reader = new BufferedReader(new InputStreamReader(in));
                    while (true) {
                        String data = reader.readLine(); // 阻塞点2：等待读取客户端数据
                        if (data != null) {
                            System.out.println(data);
                        }
                    }
                } catch (IOException e) {
                    e.printStackTrace();
                }
            }).start();
        }
    }
}
```

这段代码的逻辑是：
1.  创建一个绑定到8090端口的 `ServerSocket`。
2.  进入死循环，调用 `accept()` 方法等待客户端连接（**第一个阻塞点**）。
3.  当有客户端连接进来后，打印信息，并为这个连接创建一个新的线程。
4.  在新线程中，尝试从客户端读取数据（**第二个阻塞点**）。
5.  主线程循环回到 `accept()`，继续等待下一个客户端连接。

这就是典型的 **“一个连接对应一个线程”** 的BIO模型。

---

## 使用strace追踪系统调用

为了理解Java代码背后的操作系统行为，我们需要使用 `strace` 进行追踪。

首先，我们使用一个旧版本的Java编译器（JDK 1.4）来编译和运行程序，以便更清晰地观察。命令如下：

```bash
# 编译
/usr/java/j2sdk1.4.2/bin/javac TestSocket.java
# 使用strace运行并追踪
strace -ff -o out /usr/java/j2sdk1.4.2/bin/java TestSocket
```

*   `-ff`：追踪由父进程创建的所有子进程/线程。
*   `-o out`：将追踪输出写入以 `out` 为前缀的文件中。

执行后，程序会打印 `step1: new ServerSocket(8090)`，然后主线程在 `accept()` 处阻塞。

![](img/62f4d511dd232886ea3ca2bb3657d9ac_3.png)

![](img/62f4d511dd232886ea3ca2bb3657d9ac_4.png)

此时，我们可以用 `netstat` 命令验证：
```bash
netstat -natp | grep 8090
```
你会看到一个状态为 `LISTEN` 的条目，绑定在 `0.0.0.0:8090`。

也可以用 `lsof` 命令查看Java进程打开的文件描述符：
```bash
lsof -p <Java进程PID>
```
你会看到类似下面的输出，其中 `3u` 就是一个文件描述符，代表监听套接字。
```
java  12345  user  3u  IPv4  0xffff  0t0  TCP *:8090 (LISTEN)
```

**文件描述符（File Descriptor， FD）** 是一个非负整数，是操作系统为了管理已被打开的文件、套接字、管道等所创建的索引。在Linux中，一切皆文件，网络套接字也不例外。

---

## 分析strace输出

![](img/62f4d511dd232886ea3ca2bb3657d9ac_6.png)

![](img/62f4d511dd232886ea3ca2bb3657d9ac_8.png)

运行 `strace` 后，会生成多个 `out.<PID>` 文件，每个文件对应一个线程。我们主要关注主线程的文件（例如 `out.12345`）。

用文本编辑器（如 `vi`）打开主线程的追踪文件，查看最后几行：
```bash
vi out.12345
```
你会看到类似以下的系统调用序列：
```
socket(AF_INET, SOCK_STREAM, IPPROTO_TCP) = 3
bind(3, {sa_family=AF_INET, sin_port=htons(8090), ...}) = 0
listen(3, 50) = 0
accept(3, ...
```
这对应了Java代码中的三个关键步骤：
1.  `socket(...) = 3`：调用内核创建了一个套接字，并返回文件描述符 `3`。
2.  `bind(3, ...)`：将这个套接字（FD 3）绑定到本地的8090端口。
3.  `listen(3, ...)`：将套接字（FD 3）置于监听状态。

**任何网络服务端程序，无论使用何种IO模型，都必须依次执行这三个系统调用。**

执行完后，程序状态就是我们用 `netstat` 看到的 `LISTEN` 状态。

接着，程序调用了 `accept(3, ...)`，并在那里阻塞。这对应了Java代码中的 `server.accept()`。

---

## 客户端连接时的变化

![](img/62f4d511dd232886ea3ca2bb3657d9ac_10.png)

现在，我们用 `nc`（netcat）命令模拟一个客户端连接：
```bash
nc 192.168.150.11 8090
```

![](img/62f4d511dd232886ea3ca2bb3657d9ac_12.png)

观察 `strace` 的输出文件，会发现阻塞的 `accept` 调用返回了：
```
accept(3, {sa_family=AF_INET, sin_port=htons(34178), ...}) = 5
```
它返回了一个新的文件描述符 `5`。这个 `5` 就代表了与这个特定客户端建立的连接（一个完整的TCP四元组）。

再次使用 `lsof` 查看：
```bash
lsof -p <Java进程PID>
```
现在你会看到两个相关的条目：
```
java  12345  user  3u  IPv4 ... TCP *:8090 (LISTEN)
java  12345  user  5u  IPv4 ... TCP localhost:8090->client-host:34178 (ESTABLISHED)
```
*   FD 3：仍然是监听套接字。
*   FD 5：是已建立的客户端连接套接字。

在BIO模型中，主线程在 `accept` 返回后，会执行 `new Thread().start()`。在 `strace` 输出中，这对应一个 `clone()` 系统调用，它创建了一个新的线程（在Linux中表现为轻量级进程）。
```
clone(...) = 12456
```
你会看到一个新的输出文件 `out.12456`，这就是那个处理客户端请求的线程。

打开这个文件，你会看到这个线程在执行 `read` 或 `recvfrom` 系统调用，操作的文件描述符正是 `5`：
```
recvfrom(5, ...
```
因为线程继承了父进程的文件描述符表，所以子线程可以直接使用FD 5来与客户端通信。这就是BIO多线程模型：主线程负责接受连接，工作线程负责处理连接上的数据读写。

---

![](img/62f4d511dd232886ea3ca2bb3657d9ac_14.png)

## 深入学习：man手册

以上分析中提到的 `socket`, `bind`, `listen`, `accept`, `clone` 等都是Linux的系统调用。如果你想深入了解它们，最好的方法是查阅Linux的 `man`（手册）页。

系统调用属于第2类手册页：
```bash
man 2 socket
man 2 bind
man 2 listen
man 2 accept
man 2 clone
```

例如，查看 `socket` 的帮助：
```bash
man 2 socket
```
你会看到函数原型、参数说明、返回值（成功时返回一个文件描述符）以及示例代码。这对于理解底层原理至关重要。

---

## 模型总结与流程梳理

本节课中我们一起学习了BIO模型的基础。让我们来总结一下应用程序与内核交互的固定流程：

无论使用哪种高级IO模型，服务端程序想要进行网络通信，都必须通过内核完成以下**固定环节**：

1.  **创建套接字**：`socket()` -> 返回一个监听用的文件描述符，例如 `FD3`。
2.  **绑定地址**：`bind(FD3, 8090)` -> 将 `FD3` 绑定到本地8090端口。
3.  **开始监听**：`listen(FD3)` -> 将 `FD3` 置于监听状态。

执行完这三步后，你才能通过 `netstat` 看到 `:8090` 处于 `LISTEN` 状态。

此后，程序进入服务循环：
4.  **接受连接**：`accept(FD3)` -> **（第一个阻塞点）** 等待客户端连接。当连接建立后，返回一个新的代表该连接的文件描述符，例如 `FD5`。
5.  **数据读写**：`read(FD5)` / `write(FD5)` -> **（第二个阻塞点）** 在连接上进行数据收发。

在**BIO（同步阻塞）模型**中，上述两个阻塞点都会导致调用线程停止执行。为了解决一个线程被一个连接阻塞而无法处理其他连接的问题，我们采用了**多线程**方案：
*   **主线程** 循环执行 `accept()`，专门接收新连接。
*   每建立一个新连接，就**创建一个新的工作线程**，在这个线程中处理该连接的所有读写操作。

![](img/62f4d511dd232886ea3ca2bb3657d9ac_16.png)

这样，虽然每个连接上的读写操作仍然是阻塞的，但多个连接之间可以并行处理，提高了服务器的并发能力。然而，当连接数非常多时，创建大量线程会消耗巨大的系统资源，这就是BIO模型的瓶颈。

![](img/62f4d511dd232886ea3ca2bb3657d9ac_18.png)

---

![](img/62f4d511dd232886ea3ca2bb3657d9ac_20.png)

本节课中，我们梳理了IO模型的核心概念，并通过实际追踪系统调用，深入理解了BIO阻塞IO模型的工作机制和底层原理。下一节课，我们将在此基础上，探讨如何突破线程数的限制，进入NIO（非阻塞IO）模型的世界。