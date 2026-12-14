[简体中文](README.md) | **English** | [Русский](README_RU.md)

# Open-XiaoAI Flash Tool

A flashing tool for the XiaoAI speaker (macOS-only version).

> [!NOTE]
> This tool is based on [@khadas/utils](https://github.com/khadas/utils/tree/master/aml-flash-tool); the macOS binaries are provided by [@numbqq](https://github.com/numbqq). Special thanks to them!

> [!CAUTION]
> Flashing involves risks; proceed with caution. Flashing may cause the device to lose its warranty coverage, become bricked and unable to run, and more. Please assess the related risks yourself — you bear all consequences! 🚨


## Install Dependencies

First, install the `libusb-0.1.4.dylib` dependency on macOS using [Homebrew](https://brew.sh/zh-cn/).

```shell
brew install libusb-compat
```

## Usage

```shell
# 克隆代码
git clone https://github.com/idootop/open-xiaoai.git

# 进入当前项目根目录
cd tools/flash

# 授予可运行权限
chmod +x ./flash

# 查看使用说明
./flash help

# 小爱音箱刷机工具 v1.0.0  by https://del.wang
#
# 使用方法:
#   ./flash connect                   # 连接设备
#   ./flash delay <秒数>              # 设置启动延时，如 5 秒
#   ./flash switch <boot分区>         # 设置启动分区，如 boot0
#   ./flash system <分区> <固件路径>  # 把固件刷到指定分区，如 system0

# 第 1 步：连接设备
# 执行命令后拔掉小爱音箱的电源线，重新插上电源，等待设备连接
./flash connect

# 第 2 步：设置启动延时（15 秒）
./flash delay 15

# 第 3 步：切换启动分区
./flash switch boot0

# 第 4 步：刷写固件（注意替换固件文件的实际路径）
./flash system system0 root-patched.squashfs

# PS: 如果提示刷写错误，可以多试几次，不一定是真的无法刷机
```

> [!TIP]
> If you get stuck at the first step and cannot connect the device, you can troubleshoot the problem following [this tutorial](https://github.com/idootop/open-xiaoai/issues/6#issuecomment-2815632879).

> [!NOTE]
> After flashing reports success, unplug the data cable and the power, then plug the power back in to restart the XiaoAI speaker.
> If the speaker does not respond after the restart, unplug the power, wait a few minutes, and power it on again.
> If it still does not respond, try flashing again, or set the boot partition to `boot1` to restore booting the original system.
