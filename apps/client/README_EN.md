[简体中文](README.md) | **English** | [Русский](README_RU.md)

# Open-XiaoAI Client (Go)

A patch program for the XiaoAI speaker written in Go. It runs on the XiaoAI speaker and exposes the speaker's microphone, playback status, shell, and other capabilities to the Server side over a WebSocket.

## Features

- **WebSocket communication**: real-time bidirectional communication with the Server side
- **Audio forwarding**: microphone recording stream → Server; Server audio stream → speaker playback
- **Event reporting**: speech recognition results, playback status, wake word, and other events → Server
- **RPC responses**: executes commands such as running scripts, playing audio, and system control

## Quick start

> [!NOTE]
> The XiaoAI speaker must first be flashed and be accessible over SSH. 👉 [Flashing guide](../../docs/flash.md)

```shell
# 创建目录
mkdir /data/open-xiaoai

# 下载 client（小爱音箱 Pro / ARMv7）
curl -L -o /tmp/client.tar.gz \
  https://github.com/cxjava/open-xiaoai/releases/latest/download/client_Linux_armv7.tar.gz
tar -xzf /tmp/client.tar.gz -C /data/open-xiaoai
chmod +x /data/open-xiaoai/client

# 运行（替换成你的 server 地址；默认保持 noop 采集行为）
/data/open-xiaoai/client ws://你的server地址:4399

# 可选：接管固件 speech.usock（需 root；运行时 bind mount /tmp 副本，不写固件）
/data/open-xiaoai/client -capture-backend usock ws://你的server地址:4399

# 多地址：按顺序尝试，支持 LAN + Tailscale 等场景（在家用 LAN，带回老家用 Tailscale）
/data/open-xiaoai/client ws://192.168.1.100:4399 ws://my-server:4399

# 切换模式：apps/gemini 与 apps/chat 语音切换
/data/open-xiaoai/client -switch ws://你的IP:4399 ws://你的IP:4400

# 若服务端启用了认证，在 URL 中携带用户名和密码：
/data/open-xiaoai/client "ws://你的server地址:4399?username=admin&password=123"
# 或使用简写参数：
/data/open-xiaoai/client "ws://你的server地址:4399?u=admin&p=123"
```

### Startup script

`init.sh` only starts the already downloaded `/data/open-xiaoai/client`; it does not automatically download or overwrite the binary.

```shell
# 保存 server 地址，启动脚本不传参时会读取该文件
echo "ws://你的server地址:4399" > /data/open-xiaoai/server.txt

# 下载启动脚本
curl -L -o /data/open-xiaoai/init.sh \
  https://raw.githubusercontent.com/cxjava/open-xiaoai/main/apps/client/init.sh
chmod +x /data/open-xiaoai/init.sh

# 启动
/data/open-xiaoai/init.sh

# 也可以直接传参，传参时会忽略 server.txt
/data/open-xiaoai/init.sh ws://你的server地址:4399

# 多地址或切换模式同样支持
/data/open-xiaoai/init.sh ws://192.168.1.100:4399 ws://my-server:4399
/data/open-xiaoai/init.sh -switch ws://你的IP:4399 ws://你的IP:4400
```

`init.sh` is a launcher (no arguments / a bare address = `start`; behavior is compatible with the old usage):

```sh
init.sh start|daemon|stop|restart|status
init.sh upgrade /path/to/new-client   # 自检 → 替换 → 重启，失败自动回滚到 client.bak
```

- Pre-checks: binary executable, address format, server TCP liveness probe (when `nc`/`wget` are available); with `OPEN_XIAOAI_STRICT=1`, startup is refused outright when the server is unreachable.
- Single instance: mutual exclusion via the `/tmp/xiaoai-client` lock directory; a repeated start fails with an explicit error.
- Daemon: the client is automatically brought back up 5 seconds after exiting; after `OPEN_XIAOAI_MAX_CRASH` (default 10) consecutive fast crashes it gives up and leaves a log.
- `status` outputs `running` / `degraded` / `stopped`, including pid, server, uptime, restarts.
- Logs go to `/tmp/xiaoai-client.log` (automatically truncated beyond 1MB); nothing is written to `/data`.

If you want it to start automatically on boot, download `boot.sh` to `/data/init.sh` and restart the XiaoAI speaker. `boot.sh` waits for the network to become available and then runs `/data/open-xiaoai/init.sh` in the background.

```shell
# 下载 boot.sh 文件到 /data/init.sh 开机时自启动
curl -L -o /data/init.sh \
  https://raw.githubusercontent.com/cxjava/open-xiaoai/main/apps/client/boot.sh
chmod +x /data/init.sh

# 重启小爱音箱
reboot
```

> [!IMPORTANT]
> Start the Server side (e.g. apps/chat, apps/gemini) first to get the address, then start the Client. Do not connect to servers of unknown origin 🚨

## Building

### Requirements

- Go 1.27+

### Local build

```shell
cd apps/client

# 构建（当前平台）
go build -o client ./cmd/client/

# 或使用 build.sh（同时生成 ARM 交叉编译版本）
bash build.sh
```

### Cross-compilation (XiaoAI speaker ARM)

```shell
CGO_ENABLED=0 GOOS=linux GOARCH=arm GOARM=7 \
  go build -ldflags="-s -w" -o client-arm7 ./cmd/client/
```

### Deploying to the XiaoAI speaker

```shell
# 方式一：dd + ssh 直接传输（build.sh 输出在 dist/）
dd if=dist/client-arm7 \
  | ssh -o HostKeyAlgorithms=+ssh-rsa root@音箱IP "dd of=/data/open-xiaoai/client"

# 方式二：先上传到可下载地址，再在音箱上 curl 下载

# 在音箱上授权并运行
chmod +x /data/open-xiaoai/client
/data/open-xiaoai/client ws://你的server地址:4399
# 若服务端启用认证，在 URL 中携带 ?username=admin&password=123 或 ?u=admin&p=123
```

## Multiple addresses: two modes

With multiple addresses, their purpose must be distinguished, selected via the `-switch` parameter:

### Remote connection mode (default): LAN + Tailscale failover

Without `-switch`, multiple addresses are tried in order until the connection succeeds:

```shell
# 先试 LAN，失败再试 Tailscale MagicDNS
./client ws://192.168.1.100:4399 ws://my-server:4399
```

Use case: the speaker is connected to the home LAN at home, and connects via Tailscale after being taken elsewhere. The Server returns music URLs matching the way the client connected; see [connection-aware-base-url-design](../../docs/connection-aware-base-url-design.md) for details.

### Switch mode: voice switching between apps/gemini / apps/chat

With `-switch`, the multiple addresses point to different Servers (e.g. apps/gemini and apps/chat); saying a switch phrase switches between them:

```shell
# apps/gemini 默认 4399，apps/chat 需配置为 4400
./client -switch ws://你的IP:4399 ws://你的IP:4400
```

Default switch phrases: `小智模式`, `对话模式`. Can be customized:

```shell
./client -switch -switch-keywords="小智,对话" ws://IP:4399 ws://IP:4400
```

| Mode | Parameter | Meaning of multiple addresses |
|------|------|------------|
| Remote connection | no `-switch` | tried in order, with failover |
| Switch | `-switch` | round-robin connection; say a switch phrase to switch |

## Authentication

If the Server side (apps/chat / apps/gemini) has authentication enabled (`auth.users` is not empty), the client must carry valid credentials in the connection URL:

```
ws://server地址:4399?username=alice&password=password123
```

Or use the shorthand parameters `u` / `p`:

```
ws://server地址:4399?u=alice&p=password123
```

Without authentication parameters, authentication is skipped.

## Notes

- `-capture-backend usock` is an explicit opt-in; the default remains `noop`. This mode only applies to firmware that provides a compatible `/tmp/mico_aivs_lab/usock/speech.usock`, and requires root plus runtime `mount` / `umount` permissions. On startup it temporarily stops `pns` and `mico_aivs_lab`, creates a runtime copy of the PCM and takes over the socket; after success it bind-mounts to protect the socket, then restores the TTS/network services. On exit, on registration failure, or when the takeover daemon detects a client/mount anomaly, it attempts to restore the native `pns` and `mico_aivs_lab`.
- The PCM backend forwards the S16LE stream pushed by the firmware via `speech.usock` with the `record` tag; the original instruction text log path is preserved. Currently only the **XiaoAI Speaker Pro (LX06)** and the **Xiaomi Smart Speaker Pro (OH2P)** are supported; for other models/firmware, verify the `pns` parameters and the socket protocol first.
- Be mindful of security when deploying to the public internet; by default it provides the ability to execute arbitrary scripts
