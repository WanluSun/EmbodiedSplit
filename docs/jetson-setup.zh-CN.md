# Thor 与 Xavier 系统安装指南

[项目首页](../README.zh-CN.md) · [English](jetson-setup.md) · [下载双语 Word 文档](jetson-setup-bilingual.docx?raw=true)

平台包含一台 Thor 和四台 Jetson AGX Xavier。本教程介绍系统安装、首次启动和版本检查，用于实验平台的基础环境准备。安装步骤参照 NVIDIA 官方文档整理。

![搭载 Xavier 的移动机器人、USRP B210 及 Thor 边缘服务器](../media/testbed.png)

*图源为[论文](../paper/where-should-models-run.pdf)图 3。图中展示一台移动机器人，完整平台共有四台 Xavier。*

| 项目 | Xavier | Thor |
| --- | --- | --- |
| 设备数量 | 4 台 | 1 台 |
| 已查询设备的 Ubuntu | 20.04.6 LTS | 24.04.3 LTS |
| 已查询设备的 Jetson Linux | R35.6.5 | R38.4.0 |
| 对应 JetPack 发布版本 | 5.1.7 | 7.1 |
| 安装方法 | Ubuntu 20.04 主机 + SDK Manager | Windows 电脑准备 U 盘安装介质 |

表中系统版本来自一台 Xavier 和一台 Thor 的终端查询。Jetson Linux 与 JetPack 的版本对应关系见下列 NVIDIA 发布资料。

[NVIDIA · Jetson Linux 35.6.5（JetPack 5.1.7）](https://developer.nvidia.com/embedded/jetson-linux-r3565)

[NVIDIA · JetPack 7.1 / Jetson Linux 38.4](https://developer.nvidia.com/embedded/jetpack/downloads/archive-7.1)

## 1. 安装前准备

为 Xavier 准备 Ubuntu 20.04 刷机电脑、NVIDIA SDK Manager、NVIDIA 账号、支持数据传输的 USB 线、设备电源和网络连接。

为 Thor 准备 Windows 电脑、目标版本的 Jetson ISO、安装 U 盘和设备电源。下文采用连接显示器与键盘的官方安装方式。

> **刷机或安装会改写目标存储，制作安装盘也会清除 U 盘内容。操作前保存所需文件，并确认选中的目标设备。**

## 2. 使用 SDK Manager 为 Xavier 刷机

使用运行 Ubuntu 20.04 的主机，通过 NVIDIA SDK Manager 为 Xavier 烧录系统。设备通过 USB 连接主机，并通过按键进入 Force Recovery（强制恢复）模式。

### 步骤 1 · 准备刷机主机

在 Ubuntu 20.04 电脑上安装支持目标 JetPack 版本的 NVIDIA SDK Manager，启动后登录 NVIDIA 账号。

### 步骤 2 · 连接设备

连接 Xavier 电源，使用数据线将主机与 Xavier 的刷机 USB 接口相连。NVIDIA AGX Xavier 开发套件使用电源按钮旁的 USB-C 接口。为主机和设备准备网络连接。

### 步骤 3 · 手动进入 Force Recovery 模式

使用带实体按键的官方开发套件时，先关闭设备。按住 Force Recovery 键，按下并松开 Power 键，最后松开 Force Recovery 键。

```sh
lsusb
```

在 Ubuntu 主机上运行上述命令，检查 NVIDIA USB 设备是否被枚举，并确认 SDK Manager 可以识别目标 Xavier。

[NVIDIA · R35.6.5 Quick Start（接线与恢复模式）](https://docs.nvidia.com/jetson/archives/r35.6.5/DeveloperGuide/IN/QuickStart.html)

### 步骤 4 · 配置并执行烧录

在 SDK Manager 中选择 Jetson AGX Xavier 和目标 JetPack 版本，检查组件与许可条款。进入烧录提示后选择手动恢复模式，在界面中选择用于安装系统的存储设备，开始烧录并等待完成。

### 步骤 5 · 完成首次启动

启动设备，完成用户名、密码、时区和其他初始化设置。SDK Manager 也提供账号预配置选项。系统烧录与 CUDA 等 SDK 组件安装分为不同阶段。如需安装组件，在系统启动和网络连通后继续按工具提示执行。

### 步骤 6 · 检查并逐台记录

在设备终端执行第 4 节中的查询命令，检查系统版本。其余 Xavier 采用相同安装流程，并分别执行版本检查。

[NVIDIA · SDK Manager 安装流程（界面随版本变化）](https://docs.nvidia.com/sdk-manager/install-with-sdkm-jetson-direct-flash/index.html)

## 3. 通过 U 盘为 Thor 安装系统

Thor 采用 U 盘安装方式，安装介质在 Windows 电脑上准备。以下步骤参照 NVIDIA 官方教程，使用其中的 balenaEtcher 示例说明安装盘制作方法。

### 步骤 1 · 获取目标版本镜像

从 NVIDIA 官方 JetPack 下载页面获取适配 Thor 的 Jetson ISO。当前设备运行 R38.4.0，对应 JetPack 7.1。复现现有系统环境时，选择该版本的安装镜像。

[NVIDIA · JetPack 7.1 下载与版本说明](https://developer.nvidia.com/embedded/jetpack/downloads/archive-7.1)

### 步骤 2 · 制作安装 U 盘

在 Windows 电脑上使用镜像写入工具，把 ISO 写入 U 盘。官方示例使用 balenaEtcher。选择 ISO、选择目标 U 盘、开始写入并等待校验完成。普通复制 ISO 文件到 U 盘不等同于制作可启动安装盘。

### 步骤 3 · 从 U 盘启动

将安装 U 盘插入 Thor，连接显示器、键盘及电源后开机。若没有进入安装界面，可在 NVIDIA 标志出现时按 Esc 进入 UEFI，使用 Boot Manager 选择安装 U 盘。

### 步骤 4 · 安装并完成初始化

按安装界面提示核对目标 NVMe 硬盘并执行安装。完成后移除安装 U 盘，从已安装系统启动，创建账号并完成首次初始化。具体界面应以所用镜像版本为准。

[NVIDIA · Thor Quick Start（U 盘制作、启动及初始化）](https://docs.nvidia.com/jetson/agx-thor-devkit/user-guide/latest/quick_start.html)

### 步骤 5 · 验证安装

在 Thor 终端执行第 4 节的版本查询命令，检查 Jetson Linux 和 Ubuntu 版本，并保存输出结果。

### 镜像选择经验

首次安装使用当时最新版本镜像时出现报错，参考论坛建议后，改用较早版本完成安装。当前系统版本为 Jetson Linux R38.4.0，对应 JetPack 7.1。在曾安装过其他版本的 Thor 上重新安装时，可查阅下列官方 UEFI 与 ISO 兼容性说明。

[NVIDIA · Thor UEFI 与 ISO 兼容性](https://docs.nvidia.com/jetson/agx-thor-devkit/user-guide/latest/twa_uefi_iso_compatibility.html)

## 4. 安装验证

### 在 Jetson 设备终端运行

```sh
cat /etc/nv_tegra_release
cat /etc/os-release
cat /proc/device-tree/model; echo
dpkg-query -W nvidia-jetpack
```

前两条命令分别查询 Jetson Linux 和 Ubuntu，第三条查询设备型号并补充换行。第四条查询 nvidia-jetpack 汇总包。如果该包未安装，应继续依据 L4T 版本记录基础系统，不能由此判断 CUDA 等单独组件是否存在。

| 检查项目 | Xavier 实测 | Thor 实测 |
| --- | --- | --- |
| Jetson Linux | R35，REVISION 6.5 | R38，REVISION 4.0 |
| Ubuntu | 20.04.6 LTS | 24.04.3 LTS |

### 基本完成条件

设备能够正常启动并登录已创建的账号，终端可用，系统版本能够读取。需要联网下载或部署软件时，检查设备的网络连接。

### 常见问题

如果主机未识别 Xavier，请检查是否使用数据线、刷机 USB 接口及恢复模式，再运行 lsusb。如果 Thor 未从 U 盘启动，请检查镜像写入是否成功，并在 UEFI 中确认启动项。安装报错时保存完整日志，核对镜像版本与固件兼容性。

---

下一步可参考[私有 5G 网络指南（英文）](private-5g.md)，检查 Xavier 到 Thor 的数据通路。
