[简体中文](README.md) | [English](README_EN.md) | **Русский**

# Open-XiaoAI Runtime

Среда кросс-компиляции и эмуляции для ARMv7 колонки XiaoAI (на базе прошивки OH2P v1.58.1).

## Обзор

На колонке XiaoAI используется довольно старая система Linux с glibc 2.25, поэтому для сборки совместимых программ необходим инструментарий `gcc-linaro-7.5.0-2019.12`.

```bash
root@OH2P:~# uname -a
Linux OH2P 4.9.61 #1 SMP PREEMPT Fri Jun 27 06:11:47 2025 aarch64 GNU/Linux

root@OH2P:~# file /lib/libc-2.25.so
ELF 32-bit LSB shared object, ARM, EABI5 version 1 (GNU/Linux),
dynamically linked, interpreter /lib/ld-linux-armhf.so.3, for GNU/Linux 3.2.0, stripped
```

## Пример кросс-компиляции на Rust

Артефакты сборки можно запускать на колонке XiaoAI напрямую.

```bash
cd /path/to/your-rust-project

# 使用预先构建好的 Docker 环境进行交叉编译
docker run --rm idootop/open-xiaoai-runtime:oh2p \
    -v $(shell pwd):/app \
	cargo build --target armv7-unknown-linux-gnueabihf --release
```

## Описание окружения

**Окружение кросс-компиляции** (Ubuntu 20.04 x86_64)

- Linaro GCC 7.5.0 (arm-linux-gnueabihf)
- Rust стабильной версии + target armv7-unknown-linux-gnueabihf
- Системные библиотеки: ALSA, Opus, OpenSSL и другие (версии для ARMv7)
- Полный sysroot, извлечённый из прошивки колонки XiaoAI

**Окружение эмуляции** (QEMU в режиме пользователя)

- Архитектура ARMv7 (32-bit ARM)
- Модифицированная система OpenWrt + glibc 2.25
- Используется реальный rootfs колонки XiaoAI
- Запись/воспроизведение звука и подобные операции не поддерживаются — для них нужен запуск на реальном устройстве XiaoAI

## Пользовательская настройка

### Смена прошивки

По умолчанию используется прошивка OH2P v1.58.1. Чтобы использовать другую модель или версию:

```bash
# 克隆代码
git clone https://github.com/idootop/open-xiaoai.git

# 进入当前项目根目录
cd tools/runtime

# 【重要】将新的 `root.squashfs` 放到当前目录

# 构建镜像
make build
```

P.S. Вы можете изменить адрес прокси в `Makefile`, чтобы ускорить сборку образа (в прокси-приложении должен быть включён доступ из локальной сети).

```makefile
PROXY := http://host.docker.internal:7890 # 对应 0.0.0.0:7890
```

### Другие команды Makefile

```bash
# 构建镜像
make build

# 进入交叉编译环境（Ubuntu x86_64）
make run-x86

# 进入小爱音箱模拟环境（OpenWrt ARMv7）
make run-armv7
```
