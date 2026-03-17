# 088：Redis安装实操总结 🚀

![](img/f2faafdb4aba07047f6d39a1fb2a75bc_0.png)

在本节课中，我们将学习如何在Linux系统上从源码编译和安装Redis，并配置其作为系统服务运行。整个过程分为清晰的步骤，确保初学者也能顺利完成。

## 概述 📋

![](img/f2faafdb4aba07047f6d39a1fb2a75bc_2.png)

安装Redis主要涉及几个关键阶段：环境准备、源码下载与编译、环境变量配置以及服务化部署。我们将一步步拆解，确保每个环节都清晰易懂。

## 安装步骤详解

![](img/f2faafdb4aba07047f6d39a1fb2a75bc_4.png)

### 第一步：安装wget工具
首先，需要确保系统具备下载工具。使用以下命令安装 `wget`：
```bash
yum install wget
```

### 第二步：进入家目录
安装完成后，切换到用户的家目录。
```bash
cd ~
```

### 第三步：创建源码目录
在家目录下创建一个专门存放源码的目录。
```bash
mkdir src
```

### 第四步：进入源码目录
切换到新创建的 `src` 目录。
```bash
cd src
```

### 第五步：下载Redis源码
使用 `wget` 命令下载指定版本的Redis源码包。地址需替换为实际可用的官方地址。
```bash
wget http://download.redis.io/releases/redis-x.x.x.tar.gz
```

### 第六步：解压源码包
下载完成后，解压该压缩包。为了减少不必要的网络I/O回显，通常省略 `-v` 参数。
```bash
tar xf redis-x.x.x.tar.gz
```

### 第七步：进入解压后的源码目录
解压后，会生成一个目录，进入该目录准备编译。
```bash
cd redis-x.x.x
```

### 第八步：阅读README文件
在编译任何源码前，都应先阅读 `README` 文件，了解其编译和安装要求。

![](img/f2faafdb4aba07047f6d39a1fb2a75bc_6.png)

### 第九步：解决编译依赖
直接执行 `make` 命令可能会失败，提示缺少 `gcc` 编译器。需要先安装它。
```bash
yum install gcc
```
如果之前执行过 `make` 并产生了错误文件，需要先清理。
```bash
make distclean
```

![](img/f2faafdb4aba07047f6d39a1fb2a75bc_8.png)

### 第十步：编译源码
解决依赖后，执行 `make` 命令进行编译。
```bash
make
```
编译成功后，可执行程序会生成在 `src` 目录下。

### 第十一步：安装到指定目录
为了便于管理，我们将Redis安装到自定义目录。使用 `PREFIX` 参数指定安装路径。
```bash
make install PREFIX=/opt/mashibing/redis5
```

### 第十二步：配置环境变量
编辑系统配置文件，将Redis的安装目录添加到环境变量 `PATH` 中。
```bash
vi /etc/profile
```
在文件末尾添加以下内容：
```bash
export REDIS_HOME=/opt/mashibing/redis5
export PATH=$PATH:$REDIS_HOME/bin
```

### 第十三步：使环境变量生效
保存文件后，执行以下命令使环境变量立即生效。
```bash
source /etc/profile
```

### 第十四步：进入工具目录
Redis源码包中提供了服务化安装脚本，需要进入该目录。
```bash
cd utils
```

### 第十五步：执行服务安装脚本
运行 `install_server.sh` 脚本，它将引导我们完成Redis服务的配置。
```bash
./install_server.sh
```
执行此脚本时，有几个核心概念需要理解：
1.  **多实例**：一台物理服务器可以运行多个Redis进程（实例），通过不同的端口号（如6379、6380）来区分。
2.  **资源隔离**：所有实例共享同一份可执行程序，但每个实例需要独立的配置文件、数据持久化目录等资源。该脚本会自动为不同端口号的实例创建这些资源。

![](img/f2faafdb4aba07047f6d39a1fb2a75bc_10.png)

### 第十六步：验证安装
安装脚本执行完毕后，通常会默认启动一个Redis实例。可以通过以下命令验证进程是否运行：
```bash
ps -fe | grep redis
```
可以看到类似 `redis-server` 的进程。

![](img/f2faafdb4aba07047f6d39a1fb2a75bc_12.png)

![](img/f2faafdb4aba07047f6d39a1fb2a75bc_14.png)

## 核心概念与答疑 🔍

上一节我们完成了安装步骤，本节中我们来看看安装过程中涉及的一些核心概念和常见问题。

### 关于 `make` 命令
`make` 是一个编译工具，它依赖于源码目录中的 `Makefile` 文件来指导编译顺序和规则。`Makefile` 由软件开发者提供。

### 关于服务化脚本
`install_server.sh` 脚本自动完成了多项工作：
*   将Redis配置为系统服务。
*   在 `/etc/init.d/` 目录下创建了管理脚本（如 `redis_6379`）。
*   设置了服务在运行级别3、4、5（多用户命令行和图形界面模式）下开机自启。
*   自动启动了刚刚配置的Redis服务。

因此，安装后我们可以使用标准的 `service` 命令来管理Redis。
```bash
service redis_6379 start   # 启动
service redis_6379 stop    # 停止
service redis_6379 status  # 查看状态
```

### 常见问题
*   **为什么安装在Linux下？**
    Redis虽然也有Windows版本，但生产环境绝大多数服务都部署在Linux/Unix系统上，其性能和稳定性更佳。
*   **如果先安装gcc再make，还需要清理吗？**
    如果从未执行过失败的 `make` 命令，则不需要执行 `make distclean`。直接安装gcc后编译即可。

## 总结 🎉

![](img/f2faafdb4aba07047f6d39a1fb2a75bc_16.png)

本节课中我们一起学习了Redis在Linux系统上的完整安装流程。我们从安装基础工具开始，经历了下载源码、解决编译依赖、编译安装、配置环境变量，最终通过官方脚本将Redis配置为系统服务。理解这个过程不仅有助于安装Redis，其原理也适用于大多数从源码安装的Linux软件。请务必按照步骤实践，以加深记忆。