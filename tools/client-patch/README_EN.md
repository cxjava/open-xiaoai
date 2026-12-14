[简体中文](README.md) | **English** | [Русский](README_RU.md)

# tools/client-patch

A firmware patching tool for the XiaoAI speaker, implemented in Golang. It covers the complete workflow of OTA download, firmware extraction, patching, and packing — a single binary handles the entire firmware build.

> [!CAUTION]
> Flashing involves risks; proceed with caution. Do not download or use firmware of unknown origin!

## Features

- Xiaomi account login (supports account/password or passToken)
- Get XiaoAI speaker device info
- Get OTA firmware download links
- Download the firmware to the `assets/` directory
- Firmware extraction, patching, and packing

## Download Pre-Patched Firmware

If you just want to flash the device and use it right away, you can download the officially patched firmware from the [GitHub Releases](https://github.com/idootop/open-xiaoai/releases) page:

- [Xiaomi Smart Speaker Pro v1.58.6](https://github.com/idootop/open-xiaoai/releases/tag/OH2P_1.58.6)
- [XiaoAI Speaker Pro v1.94.13](https://github.com/idootop/open-xiaoai/releases/tag/LX06_1.94.13)

> [!TIP]
> Each release contains two files — download the `patched` one:
>
> - `xxx_patched.squashfs` — the patched firmware
> - `xxx.squashfs` — the original firmware (can be used to flash back to the stock system)

> [!NOTE]
> The default SSH login password is `open-xiaoai`; if you need to change it, build the firmware yourself.

> [!IMPORTANT]
> Please download the firmware that matches your current XiaoAI speaker version — flashing across versions may cause unknown errors and brick the device.
> If your version is not listed above, upgrade the device firmware to the latest version, or build the firmware yourself following the tutorial below.

> [!CAUTION]
> The latest supported firmware versions are:
>
> - Xiaomi Smart Speaker Pro 👉 [v1.58.6](https://github.com/idootop/open-xiaoai/releases/tag/OH2P_1.58.6)
> - XiaoAI Speaker Pro 👉 [v1.94.13](https://github.com/idootop/open-xiaoai/releases/tag/LX06_1.94.13)
>
> Newer firmware versions may introduce changes that cause flashing to fail and brick the device — please assess the risks yourself.

After downloading `xxx_patched.squashfs`, flash the device as described in [`docs/flash.md`](../../docs/flash.md).

## Build the Firmware Yourself

### Environment Dependencies

- Go 1.27+
- `python3`, `squashfs-tools` (provides `unsquashfs` / `mksquashfs`), `patch`, `openssl`, `file`, `xz-utils`

macOS:

```bash
brew install squashfs python3
```

Ubuntu / Debian:

```bash
sudo apt-get install -y python3 squashfs-tools file patch openssl xz-utils
```

### 1. Configure Environment Variables

Copy `.env.example` to `.env` and fill it in:

```bash
cp .env.example .env
# 编辑 .env 填写 MI_USER, MI_PASS, MI_DID
```

### 2. Run OTA Standalone (Download Firmware Only)

```bash
cd tools/client-patch
go build -o ota ./cmd/ota
./ota
```

### 3. Full Build Workflow (OTA + Extract + Patch + Pack)

```bash
cd tools/client-patch
./build.sh
# 产物在 assets/ 目录 
assets/xxx/root-patched.squashfs
assets/xxx/root.squashfs
```

`build.sh` automatically builds the `ota` binary and then runs `cmd/ota`, `src/extract.sh`, `src/patch.sh`, and `src/squashfs.sh` in sequence.

### 4. Skip Account Login (CI-Friendly)

If you have already obtained the OTA info by other means, you can pass the JSON directly via the `OTA` environment variable and skip the Xiaomi account login:

```bash
OTA='{"url":"https://...","model":"LX06","version":"1.94.13"}' ./ota
```

`.github/workflows/{LX06,OH2P}.yaml` in this repository follows exactly this pattern: the OTA JSON is passed in via `workflow_dispatch` inputs, and CI builds and publishes the firmware straight to Releases.

## Custom Startup Script

By default, the modified patched firmware uses the `/data/init.sh` file as its startup script, which runs automatically at boot. If you need a custom boot startup script, you can create and modify this file yourself.

Example:

```bash
#!/bin/sh

/usr/sbin/tts_play.sh '初始化成功'
```

## Debugging

Set the environment variable `MI_DEBUG=true` to output detailed debug logs, which makes it easier to troubleshoot login, device matching, OTA request, and other issues.

## Output Format

After the full workflow completes, the following are generated:

- `assets/.model` - device model
- `assets/.version` - firmware version
- `assets/*.bin` - the downloaded original firmware file
- `assets/<MODEL>_<VERSION>/root.squashfs` - the unpacked original root partition
- `assets/<MODEL>_<VERSION>/root-patched.squashfs` - the patched root partition
