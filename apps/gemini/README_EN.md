[简体中文](README.md) | **English** | [Русский](README_RU.md)

# Open-XiaoAI x Gemini Live API (Go)

**Real-time audio (Gemini Live)**: a Go server that connects the XiaoAI speaker to the [Gemini Live API](https://ai.google.dev/gemini-api/docs/live), deployed as a single binary.

End-to-end voice stream: microphone PCM → Gemini Live API → audio PCM playback. Gemini has built-in VAD, supports continuous conversation, and needs no TTS.

## Features

- **Real-time audio (Gemini Live)**: 16kHz PCM input → Gemini inference → 24kHz PCM output, no TTS needed
- **Automatic VAD**: handled on the Gemini server side, no local model needed
- **Echo suppression**: microphone input is not forwarded while the AI is speaking, avoiding echo
- **Single binary**: no Python/Rust dependencies; `go build` is all it takes to deploy

> ✋ **Half-duplex mode**: the microphone is muted while the AI is speaking, so the current answer **cannot be interrupted midway**; you must wait for the AI to finish before speaking. For richer semantic features such as interruption/keywords, use [apps/chat](../chat/README_EN.md).

## Quick start

> [!IMPORTANT]
> You must first register at [Google AI Studio](https://aistudio.google.com) and [create an API key](https://aistudio.google.com/apikey).

> [!NOTE]
> The [apps/client](../client/README_EN.md) patch program must be running on the XiaoAI speaker first, otherwise no audio input will be received.

### 1. Get the binary

**Option A: download a prebuilt binary from Releases (recommended)**

```shell
# Linux x86_64
curl -L -o /tmp/gemini.tar.gz \
  https://github.com/cxjava/open-xiaoai/releases/latest/download/gemini_Linux_x86_64.tar.gz
tar -xzf /tmp/gemini.tar.gz -C /opt/open-xiaoai-gemini

# macOS arm64 / Windows amd64 等其他平台请到 Releases 页选择对应包
```

Releases also provide `gemini_Linux_arm64`, `gemini_Darwin_x86_64`, `gemini_Darwin_arm64`, `gemini_Windows_x86_64.zip`, and more.

**Option B: build from source**

```shell
cd apps/gemini
bash build.sh   # 产物在 dist/gemini
```

### 2. Edit the configuration

```shell
vim config.yaml
```

Just modify `gemini.api_key` (or use the `GEMINI_API_KEY` environment variable).

### 3. Run

```shell
./gemini -config config.yaml
```

To take over the firmware `speech.usock` on compatible models (requires the speaker's client to run as root), enable it explicitly; the default `noop` behavior is unchanged:

```shell
./gemini -config config.yaml -capture-backend usock
```

If the takeover fails, the client rolls back and falls back to `noop`. This mode disables `kws.log` polling; for continuous conversation, the next round of capture is requested via `pnshelper` after Gemini finishes playback.

### 4. Connect the speaker

Make sure the client on the XiaoAI speaker is connected to this machine (default `ws://你的IP:4399`; the port can be changed in the config).

**Switching with apps/chat**: to switch between apps/gemini and apps/chat by voice, configure apps/chat on port 4400 and run the client in `-switch` mode: `./client -switch ws://IP:4399 ws://IP:4400`. Say 「小智模式」 ("XiaoZhi mode") or 「对话模式」 ("conversation mode") to switch.

## Data flow

```
小爱音箱 speech.usock PCM（或默认 arecord 16kHz）→ client 发送 record 流
    → apps/gemini 接收 → Gemini Live API
    → Gemini 返回 PCM (24kHz)
    → apps/gemini 发送 play 流 → client aplay 播放
```

## Configuration

| Option | Description |
|--------|------|
| `server.host` / `server.port` | Address and port the server listens on |
| `auth.users` | WebSocket authentication (skipped if empty) |
| `proxy` | HTTP/SOCKS5 proxy (configure it when the direct connection to Google fails) |
| `gemini.api_key` | API key (the `GEMINI_API_KEY` environment variable takes precedence) |
| `gemini.model` | Model name |
| `gemini.system_instruction` | System prompt |
| `gemini.speech.language` / `voice` | Speech synthesis configuration |
| `greeting` | Greeting played after a successful connection |

## Notes

- **Half-duplex, cannot be interrupted midway**: the microphone is muted while the AI is speaking (to avoid echo); wait for the AI to finish before speaking.
- **No local music module integrated**: apps/gemini is designed for purely real-time conversation; for local music playback, use [apps/chat](../chat/README_EN.md).
