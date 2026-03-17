# 088：Redis安装实操 🛠️

![](img/b3a5f4553096316feb55a5a3f9648f29_1.png)

在本节课中，我们将学习如何在Linux系统上从源码安装Redis，并将其配置为系统服务。整个过程将遵循官方文档的指引，确保安装的规范性和可维护性。

![](img/b3a5f4553096316feb55a5a3f9648f29_3.png)

![](img/b3a5f4553096316feb55a5a3f9648f29_5.png)

## 环境准备

![](img/b3a5f4553096316feb55a5a3f9648f29_7.png)

首先，介绍本次演示的操作系统环境。这是一个非常干净的CentOS 6.x系统，没有安装任何额外的软件包。在开始实操前，建议为你的虚拟机或服务器创建一个快照，以便在需要时恢复到初始状态。

![](img/b3a5f4553096316feb55a5a3f9648f29_9.png)

以下是安装前的系统状态截图，可以看到系统非常干净。

![](img/b3a5f4553096316feb55a5a3f9648f29_10.png)

![](img/b3a5f4553096316feb55a5a3f9648f29_1.png)

## 下载Redis源码

上一节我们介绍了环境准备，本节中我们来看看如何获取Redis源码。

访问Redis官网，找到下载页面。当前官网提供的稳定版本是5.0。将鼠标悬停在下载链接上，可以看到左下角状态栏显示这是一个 `.tar.gz` 格式的压缩包地址。

![](img/b3a5f4553096316feb55a5a3f9648f29_7.png)

复制该链接地址。在Linux系统中，我们通常使用 `wget` 命令来下载文件。但由于这是一个新系统，首先需要安装 `wget` 工具。

以下是安装和下载的步骤：

![](img/b3a5f4553096316feb55a5a3f9648f29_12.png)

![](img/b3a5f4553096316feb55a5a3f9648f29_14.png)

1.  更新系统软件包仓库：`yum update`
2.  安装 `wget` 工具：`yum install wget -y`
3.  进入一个自定义目录（例如 `/soft`）并下载源码：
    ```bash
    cd /soft
    wget http://download.redis.io/releases/redis-5.0.x.tar.gz
    ```
    ![](img/b3a5f4553096316feb55a5a3f9648f29_9.png)
    ![](img/b3a5f4553096316feb55a5a3f9648f29_10.png)

> **注意**：如果服务器无法访问外网，则需要通过其他方式（如SFTP）将源码包上传到服务器。

## 编译与安装

下载完成后，我们进入编译环节。在Linux系统中，安装由C语言编写的源码程序通常有一套固定流程。

首先，解压源码包并进入目录：
```bash
tar -xzf redis-5.0.x.tar.gz
cd redis-5.0.x
```

### 阅读安装说明

![](img/b3a5f4553096316feb55a5a3f9648f29_16.png)

![](img/b3a5f4553096316feb55a5a3f9648f29_18.png)

一个非常重要的习惯是：**安装任何源码软件前，先阅读 `README` 文件**。该文件包含了编译和安装的官方指导。

执行 `cat README` 或 `less README` 查看内容。文件中会明确指出，编译Redis非常简单，只需要执行 `make` 命令即可。此外，还介绍了如何执行测试 (`make test`)、清理编译文件 (`make distclean`) 以及如何安装到系统 (`make install`)。

![](img/b3a5f4553096316feb55a5a3f9648f29_12.png)

### 解决依赖并编译

根据README的指引，我们首先尝试执行 `make` 命令进行编译。但很可能会报错，提示找不到 `cc`（C语言编译器）命令。

这是因为新系统缺少编译环境。我们需要安装GCC编译器：
```bash
yum install gcc -y
```
安装完成后，再次执行 `make` 命令。如果之前编译失败过，可以先执行 `make distclean` 清理旧的编译文件，这是README中提供的方法。

![](img/b3a5f4553096316feb55a5a3f9648f29_20.png)

![](img/b3a5f4553096316feb55a5a3f9648f29_20.png)

编译成功后，在 `src/` 目录下就会生成可执行文件，如 `redis-server` 和 `redis-cli`。此时，在 `src/` 目录下直接运行 `./redis-server` 就可以启动Redis了。

![](img/b3a5f4553096316feb55a5a3f9648f29_18.png)

## 安装到系统并配置服务

虽然可以直接运行，但这种方式不适合生产环境。我们希望将Redis安装为系统服务，能够方便地启动、停止和管理。

### 安装可执行文件

根据README，我们可以使用 `make install` 将Redis安装到系统目录（默认是 `/usr/local/bin`）。我们也可以指定自定义的安装路径。

以下是安装到自定义目录的步骤：
```bash
make PREFIX=/opt/mashibing/redis5 install
```
执行后，Redis的可执行文件就会被复制到 `/opt/mashibing/redis5/bin/` 目录下。

### 配置环境变量

为了方便在任何位置使用Redis命令，我们需要将其安装目录下的 `bin` 文件夹加入系统的 `PATH` 环境变量。

编辑 `/etc/profile` 文件，在末尾添加以下内容：
```bash
export REDIS_HOME=/opt/mashibing/redis5
export PATH=$PATH:$REDIS_HOME/bin
```
保存文件后，执行 `source /etc/profile` 使配置生效。现在，在任何位置输入 `redis-cli` 命令都可以正常执行了。

### 安装为系统服务

Redis源码的 `utils/` 目录下，有一个名为 `install_server.sh` 的脚本，可以交互式地帮助我们安装Redis服务。

执行该脚本：
```bash
cd utils
./install_server.sh
```
脚本会引导我们完成以下配置（括号内为默认值，直接回车即可使用）：
1.  **Redis端口号**：例如 `6379`（默认）。
2.  **配置文件路径**：例如 `/etc/redis/6379.conf`（脚本会自动生成）。
3.  **日志文件路径**：例如 `/var/log/redis_6379.log`。
4.  **数据目录路径**：例如 `/var/lib/redis/6379`（用于持久化存储）。
5.  **可执行文件路径**：脚本会自动从 `PATH` 环境变量中找到 `redis-server` 的路径。

![](img/b3a5f4553096316feb55a5a3f9648f29_22.png)

配置确认无误后，按回车。脚本会自动完成以下工作：
*   生成并放置配置文件。
*   创建日志和数据目录。
*   将启动脚本安装到 `/etc/init.d/` 目录下，命名为 `redis_6379`。
*   设置开机自启。
*   自动启动Redis服务。

![](img/b3a5f4553096316feb55a5a3f9648f29_24.png)

现在，我们就可以使用系统服务命令来管理这个Redis实例了：
```bash
service redis_6379 status # 查看状态
service redis_6379 stop   # 停止
service redis_6379 start  # 启动
```

## 安装多个Redis实例

![](img/b3a5f4553096316feb55a5a3f9648f29_22.png)

Redis支持在同一台服务器上运行多个实例，每个实例使用不同的端口、配置和数据目录进行区分。

![](img/b3a5f4553096316feb55a5a3f9648f29_24.png)

安装第二个实例非常简单，只需再次运行 `install_server.sh` 脚本，并指定一个新的端口号（如 `6380`）即可。

```bash
./install_server.sh
```
在提示输入端口号时，输入 `6380`，后续的配置文件名、日志文件、数据目录都会自动变更为 `6380` 相关。程序文件仍然是同一份。

安装完成后，你就拥有了第二个名为 `redis_6380` 的服务。
```bash
service redis_6380 start
```
使用 `ps -ef | grep redis` 命令，可以看到两个独立的Redis进程正在运行，分别监听 `6379` 和 `6380` 端口。

![](img/b3a5f4553096316feb55a5a3f9648f29_26.png)

## 总结

本节课中我们一起学习了Redis在Linux系统上的完整安装流程。

我们首先从官网下载源码，并通过阅读 `README` 文件了解了标准的编译安装步骤。在解决GCC编译器依赖后，成功编译了Redis。接着，我们不仅将Redis安装到自定义目录，还通过配置环境变量使其全局可用。最后，利用Redis官方提供的 `install_server.sh` 脚本，将Redis配置成了系统服务，并演示了如何在同一台机器上安装和管理多个Redis实例。

![](img/b3a5f4553096316feb55a5a3f9648f29_26.png)

关键要点在于：遵循官方文档、理解每一步操作的目的（如编译、安装、配置服务），以及掌握安装多实例的隔离原理（通过端口、配置文件和数据目录进行区分）。这套方法也适用于安装其他开源软件。