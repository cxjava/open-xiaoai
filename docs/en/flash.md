[简体中文](../flash.md) | **English** | [Русский](../ru/flash.md)

# XiaoAI Speaker Pro Flashing Tutorial

> [!IMPORTANT]
> This tutorial applies only to the **XiaoAI Speaker Pro (LX06)** and **Xiaomi Smart Speaker Pro (OH2P)** models. Do not use it directly with **other models** of XiaoAI speakers! 🚨

### Prerequisites

- XiaoAI speaker
  - Xiaomi Smart Speaker Pro (OH2P)
  - XiaoAI Speaker Pro (LX06)
- Data cable
  - Type-C (for the new XiaoAI Speaker Pro, **no disassembly required**)
  - Micro USB (the older XiaoAI Speaker Pro uses this one, **disassembly required**)

> [!NOTE]
> Note: the data cable must not be a charge-only cable — it has to actually transfer data when connected to a computer.

### Connecting to the Computer

The new Xiaomi Smart Speaker Pro can be connected directly to a computer with a Type-C data cable via the Type-C port on the bottom of the speaker.

The older XiaoAI Speaker Pro requires removing the speaker enclosure first ([see the teardown steps](https://www.52audio.com/archives/38303.html)), then locating the Mico USB debug port in the upper-left corner of the motherboard and connecting it to the computer with a Mico USB data cable.

![](../images/mico-usb.jpg)

### Start Flashing

> [!CAUTION]
> Flashing carries risks, so proceed carefully. Flashing may cause the device to lose its warranty eligibility, become bricked and unable to run, and so on. Evaluate the related risks yourself — you are responsible for all consequences! 🚨

First, download or build the [patched firmware](../../tools/client-patch/README_EN.md) yourself, and rename it to `root_patched.squashfs`.

Then, download the flashing tool: https://androidmtk.com/download-amlogic-flash-tool

Extract the downloaded flashing tool folder to the desktop and rename it to `Amlogic_Flash_Tool_v6.0.0`

> [!TIP]
> If you are on macOS, download the [flashing tool and usage tutorial](../../tools/flash/README_EN.md) here.

![](../images/driver.jpg)

Then run the `AMLLogic driver installer.exe` file and follow the prompts to install the USB driver.

![](../images/bash.jpg)

After the driver is installed, open the `/bin` directory, then right-click on an empty area and choose to open the current directory with [Git Bash](https://git-scm.com/downloads).

> [!NOTE]
> Please make sure you have connected the XiaoAI speaker to the Windows computer with the data cable and have installed the driver.

Then, following the instructions, run the following commands one by one in the opened terminal:

```shell
# 🚗 第 1 步：拔掉小爱音箱的电源线，重新插上电源后，立即在终端执行以下命令
./update.exe identify

# 如果显示类似下面的内容，说明小爱音箱已经成功连接到了电脑，可以继续进行下一步
# This firmware version is 0-7-0-16-0-0-0-0

# 否则继续快速重试几次该命令，或者重新拔掉电源上电后重试，直至显示出来版本号。

# ⏰ 第 2 步：设置启动分区和等待时长

# 设置 uboot 启动等待 15s
./update.exe bulkcmd "setenv bootdelay 15"
# 设置 boot0 作为启动分区
./update.exe bulkcmd "setenv boot_part boot0"
# 保存环境变量，使生效
./update.exe bulkcmd "saveenv"

# ⚡️ 第 3 步：刷入 system0
./update.exe partition system0 root_patched.squashfs
# 注意：需要把 root_patched.squashfs 替换成你下载的补丁固件实际路径
```

> [!TIP]
> If you get stuck at the first step and cannot connect the device, you can troubleshoot the problem following [this tutorial](https://github.com/idootop/open-xiaoai/issues/6#issuecomment-2815632879).

> [!NOTE]
> After flashing reports success, unplug the data cable and the power supply, then plug the power back in to restart the XiaoAI speaker.
> If the speaker does not respond after the restart, unplug the power, wait a few minutes, and power it on again.
> If it still does not respond, try flashing again, or set the boot partition to `boot1` to boot back into the original system.

### Connect to the XiaoAI Speaker over SSH

After successful flashing, the patched firmware enables SSH by default, with the default password `open-xiaoai`

```shell
ssh -o HostKeyAlgorithms=+ssh-rsa root@你的小爱音箱局域网IP地址
# 比如：ssh -o HostKeyAlgorithms=+ssh-rsa root@192.168.31.227
```

> [!TIP]
> If you cannot connect to the XiaoAI speaker over SSH after flashing, check:
> - whether the boot partition you set (boot0) matches the system partition you flashed (system0) (after changing the boot partition, you need to run `saveenv` for the change to take effect)
> - whether your computer and the XiaoAI speaker are on the same network (you can try a different router)
> - whether the firewall of your internal network blocks port 22 (the default SSH connection port)
> - if you built the patched firmware yourself, check that the SSH-related [patch](../../tools/client-patch/patches/01-ssh.patch) took effect

### Update the System

The XiaoAI speaker has 2 systems; above we only flashed `system0` with the patched system.

If you want to update the system later, or switch back to the original system, just set the boot branch to `boot1` and reboot.

>

```shell
# 连接到 SSH 后执行
fw_env -s boot_part boot1

# 或者使用和上面刷机相同的方式
./update.exe bulkcmd "setenv boot_part boot1"
./update.exe bulkcmd "saveenv"
```
