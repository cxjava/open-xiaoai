[简体中文](README.md) | **English** | [Русский](README_RU.md)

# Open-XiaoAI Runtime

An ARMv7 cross-compilation + emulation environment for the XiaoAI speaker (based on the OH2P v1.58.1 firmware).

## Overview

The XiaoAI speaker runs an old Linux system with glibc 2.25, so the `gcc-linaro-7.5.0-2019.12` toolchain is required to build compatible programs.

```bash
root@OH2P:~# uname -a
Linux OH2P 4.9.61 #1 SMP PREEMPT Fri Jun 27 06:11:47 2025 aarch64 GNU/Linux

root@OH2P:~# file /lib/libc-2.25.so
ELF 32-bit LSB shared object, ARM, EABI5 version 1 (GNU/Linux),
dynamically linked, interpreter /lib/ld-linux-armhf.so.3, for GNU/Linux 3.2.0, stripped
```

## Rust Cross-Compilation Example

The build artifacts can run directly on the XiaoAI speaker.

```bash
cd /path/to/your-rust-project

# 使用预先构建好的 Docker 环境进行交叉编译
docker run --rm idootop/open-xiaoai-runtime:oh2p \
    -v $(shell pwd):/app \
	cargo build --target armv7-unknown-linux-gnueabihf --release
```

## Environment Details

**Cross-compilation environment** (Ubuntu 20.04 x86_64)

- Linaro GCC 7.5.0 (arm-linux-gnueabihf)
- Rust stable + the armv7-unknown-linux-gnueabihf target
- System libraries such as ALSA, Opus, and OpenSSL (ARMv7 versions)
- A complete sysroot extracted from the XiaoAI speaker firmware

**Emulation environment** (QEMU user mode)

- ARMv7 architecture (32-bit ARM)
- Custom OpenWrt system + glibc 2.25
- Uses the real XiaoAI speaker rootfs
- Audio recording/playback and similar operations are not supported; they must run on real XiaoAI speaker hardware

## Custom Configuration

### Changing the Firmware

The OH2P v1.58.1 firmware is used by default. To use a different model or version:

```bash
# 克隆代码
git clone https://github.com/idootop/open-xiaoai.git

# 进入当前项目根目录
cd tools/runtime

# 【重要】将新的 `root.squashfs` 放到当前目录

# 构建镜像
make build
```

PS: You can change the proxy address in the `Makefile` to speed up the image build (the proxy software must have LAN access enabled).

```makefile
PROXY := http://host.docker.internal:7890 # 对应 0.0.0.0:7890
```

### Other Makefile Commands

```bash
# 构建镜像
make build

# 进入交叉编译环境（Ubuntu x86_64）
make run-x86

# 进入小爱音箱模拟环境（OpenWrt ARMv7）
make run-armv7
```
