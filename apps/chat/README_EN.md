[简体中文](README.md) | **English** | [Русский](README_RU.md)

# Open-XiaoAI x Chat (Go)

**Text streaming + TTS**: a Go server that connects the XiaoAI speaker to an OpenAI-compatible API, deployed as a single binary.

Supports **GPT, Claude, DeepSeek, Qwen (Tongyi Qianwen)** and others (text streaming + TTS playback). Unlike the real-time audio of apps/gemini, apps/chat uses a text streaming + TTS mode, which can cleanly interrupt the XiaoAI reply, with low response latency. Claude can be used via [OpenRouter](https://openrouter.ai).

## Features

- **Keyword trigger**: only answers messages that begin with keywords such as 「请」 ("please") or 「你」 ("you")
- **Keyword/wake-word interruption**: interrupts the AI reply only when the configured keyword or wake word matches
- **Text streaming + TTS**: Chat Completions streamed output, played back sentence by sentence via TTS
- **Conversation history**: configurable context length
- **Custom replies**: fixed replies (text/audio URL) set via the config file
- **Interruption mechanism**: automatically cancels the AI reply in progress when a new message arrives
- **Web admin page**: edit `config.yaml` online in the browser and send text to the speaker to test TTS

## Quick start

> [!NOTE]
> The [apps/client](../client/README_EN.md) patch program must be running on the XiaoAI speaker first.

### 1. Get the binary

**Option A: download a prebuilt binary from Releases (recommended)**

```shell
# Linux x86_64
curl -L -o /tmp/chat.tar.gz \
  https://github.com/cxjava/open-xiaoai/releases/latest/download/chat_Linux_x86_64.tar.gz
tar -xzf /tmp/chat.tar.gz -C /opt/open-xiaoai-chat

# macOS arm64 / Windows amd64 等其他平台请到 Releases 页选择对应包
```

Releases also provide `chat_Linux_arm64`, `chat_Darwin_x86_64`, `chat_Darwin_arm64`, `chat_Windows_x86_64.zip`, and more.

**Option B: build from source**

```shell
cd apps/chat
bash build.sh   # 产物在 dist/chat
```

### 2. Edit the configuration

```shell
cd apps/chat
vim config.yaml
```

Modify the `llm` configuration:

```yaml
llm:
  base_url: "https://api.openai.com/v1"   # 或 OpenRouter / DeepSeek 等
  api_key: "sk-xxxxxxxxxxxxxxxx"
  model: "gpt-4.1-mini"

# Claude 示例（通过 OpenRouter）：
# llm:
#   base_url: "https://openrouter.ai/api/v1"
#   api_key: "sk-or-xxx"   # OpenRouter API Key
#   model: "anthropic/claude-3.5-sonnet"
```

### 3. Run

```shell
# 默认读取当前目录的 config.yaml
./chat

# 指定配置文件
./chat -config /path/to/config.yaml

# 与 apps/gemini 同时运行：将 apps/chat 改为 4400 端口（config.yaml 中 server.port: 4400）
# 音箱上 client 使用切换模式：./client -switch ws://IP:4399 ws://IP:4400
```

### 4. Connect the speaker

Make sure the client on the XiaoAI speaker is connected to this machine at `ws://你的IP:4399`.

### 5. Open the web admin page

Once `apps/chat` is started, it serves the admin page on the same HTTP port:

```text
http://你的IP:4399/admin
```

The admin page supports:

- Viewing and editing the YAML config file specified by the current `-config`
- Overwriting the original YAML file on save
- Hot-reloading config that subsequent requests will read, such as `prompt`, keywords, and custom replies
- Hot-rebuilding the `music` module, including enabling/disabling music, directories, LX, music keywords, etc.
- Typing a passage in the TTS text box and sending it to the connected XiaoAI speaker for playback

Config such as `server.host` / `server.port`, `llm.*`, and `proxy`, which affects the listen address or the construction of the LLM client, is written to the file on save, but takes full effect only after restarting `chat`.

## Configuration

| Option | Description |
|--------|------|
| `server.host` / `server.port` | Address and port the server listens on |
| `llm.base_url` | API address; supports OpenAI / Claude (OpenRouter) / DeepSeek / Qwen, etc. |
| `llm.api_key` | API key |
| `llm.model` | Model name |
| `prompt.system` | System prompt (supports the `{{now}}` / `{{date}}` placeholders) |
| `prompt.inject_time` | Injects the current time into the request, default true, not written to history |
| `prompt.timezone` | Time zone used for the time, default Asia/Shanghai |
| `context.history_max_length` | Number of conversation history entries (0 = disabled) |
| `interrupt.keywords` | Keywords that trigger interruption (if empty, call_ai_keywords is used) |
| `interrupt.match_mode` | Match mode: exact / prefix / contains |
| `interrupt.kws_interrupt` | Whether wake words trigger interruption |
| `call_ai_keywords` | List of keywords that trigger the AI |
| `auth.users` | List of Basic Auth users shared by the WebSocket and the web admin page (auth is skipped if empty) |
| `greeting` | Greeting played after a successful connection |
| `error_message` | Message shown when an error occurs |
| `custom_replies` | Fixed reply rules (match + text/url) |

Example authentication configuration:

```yaml
auth:
  users:
    - username: "admin"
      password: "请换成强密码"
```

> [!IMPORTANT]
> The admin page returns the full YAML content, including `llm.api_key`. If the service is exposed outside the local network, be sure to configure `auth.users`, and prefer accessing it over the internal network, a VPN, or a reverse proxy with TLS.

## Local music

[pkg/music](../../pkg/music/README_EN.md) is already integrated. Enable it in `config.yaml`:

```yaml
music:
  enabled: true
  dirs:
    - /path/to/music
```

Voice commands such as 「播放许嵩」 ("play Xu Song"), 「随便听听」 ("play something random"), and 「停止播放」 ("stop playback") are supported, as is the default story context (e.g. first say 「默认故事是三国演义第一季」 ("the default story is Romance of the Three Kingdoms, season 1"), then say 「播放第4集」 ("play episode 4")). Connection-aware base_url is enabled: music URLs automatically pick the host according to how the client connected (LAN or Tailscale). See [connection-aware-base-url-design](../../docs/connection-aware-base-url-design.md) for details.

After modifying the `music` config via `/admin` and saving, `apps/chat` stops the old music module and restarts it with the new config; if you only change the listen port, LLM, or proxy config, you still need to restart `chat`.

## Custom reply example

```yaml
custom_replies:
  - match: "测试播放文字"
    text: "你好，很高兴认识你！"
  - match: "测试播放音乐"
    url: "https://example.com/hello.mp3"
```

## Notes

- Listens on `0.0.0.0:4399` by default; can be changed in the config
- By default, with `auth.users: []`, neither the WebSocket nor the `/admin` admin page requires authentication; configure authentication before production use or access across network segments
- Recording/playback is not enabled by default; only instruction events (speech recognition results) are processed
- To receive the raw audio stream, enable start_recording / start_play on the client side
