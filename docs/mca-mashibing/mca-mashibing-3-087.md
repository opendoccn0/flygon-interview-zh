# 087：Redis安装实操 🛠️

![](img/e84f31c74f69ad834e3862cf6621beed_1.png)

在本节课中，我们将学习如何在Linux系统上从源码编译并安装Redis，以及如何将其配置为系统服务。整个过程将遵循官方文档的指导，确保每一步都清晰明了。

![](img/e84f31c74f69ad834e3862cf6621beed_3.png)

![](img/e84f31c74f69ad834e3862cf6621beed_5.png)

## 环境准备

![](img/e84f31c74f69ad834e3862cf6621beed_7.png)

首先，介绍一下我的操作环境。这是一个Linux操作系统，使用的是CentOS 6.x版本。为了演示，我使用了一台刚重置的、非常干净的虚拟机。在开始实操前，建议你也准备一台干净的机器或快照。

![](img/e84f31c74f69ad834e3862cf6621beed_9.png)

## 下载Redis源码

![](img/e84f31c74f69ad834e3862cf6621beed_10.png)

安装Redis最直接的方法是从官网下载最新的稳定版源码。虽然版本从2.x、4.x到5.x有所变化，但其核心功能变化不大。

1.  访问Redis官网，找到下载链接。通常官网会提供最新版本（例如5.x）的下载地址。
2.  复制源码包的下载链接地址。这是一个以 `.tar.gz` 结尾的HTTP资源地址。

在Linux系统中，可以使用 `wget` 命令下载文件。由于是新系统，可能需要先安装 `wget` 工具。

以下是下载和准备步骤：
```bash
# 1. 更新yum仓库（如果需要）
yum update

# 2. 安装wget下载工具
yum install -y wget

# 3. 创建一个目录并进入
mkdir -p /opt/software
cd /opt/software

![](img/e84f31c74f69ad834e3862cf6621beed_12.png)

# 4. 使用wget下载Redis源码包（请替换为实际的下载链接）
wget http://download.redis.io/releases/redis-5.0.x.tar.gz
```

![](img/e84f31c74f69ad834e3862cf6621beed_14.png)

下载完成后，你会得到一个压缩包，例如 `redis-5.0.x.tar.gz`。

## 编译与安装Redis

解压下载的源码包，其体积通常很小。
```bash
# 解压源码包
tar -zxvf redis-5.0.x.tar.gz

# 进入解压后的目录
cd redis-5.0.x
```

在Linux系统中安装由C语言开发的程序，有一个通用套路：**首先阅读源码目录下的 `README` 文件**。这个文件包含了编译和安装的指导。

### 阅读README文件

![](img/e84f31c74f69ad834e3862cf6621beed_16.png)

![](img/e84f31c74f69ad834e3862cf6621beed_18.png)

执行 `cat README` 或 `less README` 查看文件内容。它会告诉你基本的步骤：
*   **编译 (Build)**：通常只需执行 `make` 命令。
*   **安装 (Install)**：可以执行 `make install` 将程序安装到系统默认目录（如 `/usr/local/bin`），也可以通过 `make PREFIX=/some/path install` 指定安装路径。
*   **服务安装**：执行 `utils/install_server.sh` 脚本可以交互式地完成服务安装，包括生成配置文件、数据目录和启动脚本。

### 执行编译

根据README的指示，我们首先尝试编译。

1.  **安装编译环境**：执行 `make` 命令需要C语言编译器（如 `gcc`）。如果系统没有，会报错 `cc: command not found`。这时需要安装 `gcc`。
    ```bash
    # 安装gcc编译器
    yum install -y gcc
    ```

2.  **执行编译**：安装好 `gcc` 后，在源码根目录执行 `make` 命令。
    ```bash
    make
    ```
    如果编译过程出错，可以使用 `make distclean` 命令清理临时文件，然后重新编译。这个命令同样在README中有提及。

![](img/e84f31c74f69ad834e3862cf6621beed_20.png)

3.  **编译成功**：编译完成后，在 `src/` 目录下会生成可执行文件，如 `redis-server` 和 `redis-cli`。此时，你可以在 `src/` 目录下直接运行 `./redis-server` 来启动Redis。但这并不是生产环境常用的方式。

### 安装到指定目录

我们更希望将Redis安装到系统的特定目录，并与源码分离。

![](img/e84f31c74f69ad834e3862cf6621beed_22.png)

1.  **执行安装**：使用 `make install` 并指定安装前缀（`PREFIX`）。
    ```bash
    # 将Redis安装到 /opt/mashibing/redis5 目录下
    make PREFIX=/opt/mashibing/redis5 install
    ```

![](img/e84f31c74f69ad834e3862cf6621beed_24.png)

2.  **验证安装**：安装完成后，可执行文件会被复制到指定目录的 `bin/` 子目录下。
    ```bash
    ls /opt/mashibing/redis5/bin/
    ```
    你应该能看到 `redis-server`、`redis-cli` 等文件。

## 配置环境变量与服务化安装

为了让系统在任何位置都能方便地使用Redis命令，并且能将Redis作为系统服务管理，我们需要进行一些配置。

### 配置环境变量

编辑系统环境变量配置文件，将Redis的安装目录添加到 `PATH` 中。

1.  编辑 `/etc/profile` 文件：
    ```bash
    vi /etc/profile
    ```

2.  在文件末尾添加以下内容：
    ```bash
    export REDIS_HOME=/opt/mashibing/redis5
    export PATH=$PATH:$REDIS_HOME/bin
    ```

3.  使配置生效：
    ```bash
    source /etc/profile
    # 验证PATH
    echo $PATH
    ```
    现在，你可以在任何位置直接输入 `redis-server` 或 `redis-cli` 来启动Redis或客户端了。

### 执行服务安装脚本

Redis源码中提供了一个便捷的脚本 `utils/install_server.sh`，可以交互式地安装Redis服务。

1.  在源码目录下执行该脚本：
    ```bash
    cd /opt/software/redis-5.0.x
    ./utils/install_server.sh
    ```

2.  脚本会进行一系列交互式提问，通常使用默认值（直接按回车）即可：
    *   **Redis端口号**：默认是 `6379`。这是Redis的默认端口。
    *   **配置文件路径**：脚本会建议一个路径，如 `/etc/redis/6379.conf`。
    *   **日志文件路径**：如 `/var/log/redis_6379.log`。
    *   **数据目录路径**：如 `/var/lib/redis/6379`。
    *   **可执行文件路径**：脚本会自动从环境变量 `PATH` 中找到 `redis-server` 的路径（这正是我们之前配置环境变量的目的）。

3.  确认信息后，脚本会自动完成以下工作：
    *   根据你的选择生成配置文件。
    *   将启动脚本安装到 `/etc/init.d/` 目录下，命名为 `redis_6379`。
    *   配置开机自启动。
    *   启动Redis服务实例。

安装完成后，你可以使用服务命令来管理这个Redis实例：
```bash
# 查看状态
service redis_6379 status
# 启动
service redis_6379 start
# 停止
service redis_6379 stop
# 重启
service redis_6379 restart
```

## 安装多个Redis实例

一台服务器上可以运行多个Redis实例，它们通过不同的**端口号**进行区分。程序文件（`redis-server`）只需要一份，但每个实例使用独立的配置文件、数据目录和日志文件，在内存中作为独立的进程运行。

![](img/e84f31c74f69ad834e3862cf6621beed_26.png)

安装第二个实例的步骤与第一个完全相同：

![](img/e84f31c74f69ad834e3862cf6621beed_28.png)

1.  再次运行服务安装脚本：
    ```bash
    ./utils/install_server.sh
    ```

2.  在交互界面中，**指定一个不同的端口号**，例如 `6380`。
3.  脚本会为端口号6380生成一套独立的配置文件（`/etc/redis/6380.conf`）、数据目录和日志文件，并启动第二个Redis服务进程。

完成后，使用 `ps` 命令可以查看两个Redis进程：
```bash
ps -ef | grep redis
```
你会看到两个 `redis-server` 进程，分别监听 `6379` 和 `6380` 端口，但它们都来自同一个可执行文件。

## 总结

本节课中我们一起学习了Redis在Linux系统上的完整安装流程。

我们首先从官网下载源码，并通过阅读 `README` 文件了解了标准的编译安装步骤。随后，我们安装了编译所需的 `gcc` 环境，成功执行了 `make` 编译，并将Redis安装到了自定义目录。

为了使管理更方便，我们配置了环境变量，并利用Redis官方提供的 `install_server.sh` 脚本，将Redis安装为系统服务，实现了开机自启和便捷的服务管理（启动、停止、重启）。最后，我们还演示了如何在同一台机器上配置和运行多个不同端口的Redis实例。

![](img/e84f31c74f69ad834e3862cf6621beed_30.png)

整个过程强调了遵循官方文档、理解每一步操作原理的重要性，这有助于你在任何环境下都能顺利完成软件的部署。