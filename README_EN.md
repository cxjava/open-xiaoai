[简体中文](README.md) | **English** | [Русский](README_RU.md)

# Open-XiaoAI

Turn your XiaoAI speaker into your own AI speaker.

Open-XiaoAI runs a client patch program on the speaker and hands the XiaoAI speaker's speech recognition, audio input, playback status, and remote execution capabilities over to your own Server. You can hook it up to Chat-style LLMs or the Gemini Live real-time voice model, make the speaker play local and online music, and use the LX Sync Server to search for and download songs.

The actively maintained `apps/client`, `apps/chat`, `apps/gemini`, and `pkg/music` are new versions rewritten in Golang, aiming to reduce runtime dependencies and to deploy with a single binary as much as possible.

<img src="./docs/images/cover.jpg" alt="Open-XiaoAI cover" width="400">

## What you can do with it

- Connect `apps/chat`: hook the XiaoAI speaker to an OpenAI-compatible API and use Chat AIs such as GPT, Claude, DeepSeek, and Qwen.
- Connect `apps/gemini`: hook the XiaoAI speaker to the Gemini Live API for end-to-end real-time voice conversations.
- Enable `pkg/music`: play local songs, stories, and audiobooks by voice, with previous/next track, shuffle, loop modes, and automatic track switching.
- Play online songs: when a song is not in the local library, the LX Sync Server is used to search for it and get a playback link.
- Download online songs: after you explicitly say "download <song name>", the song is downloaded through the LX Sync Server proxy into a local directory and played from the local file once the download finishes.
- Extend it yourself: once the Server receives speaker events, you can hook up any AI, Agent, script, or home-automation logic.

## Project structure

The repository is organized by role:

- `apps/`: independently deployable binaries (`client`, `chat`, `gemini`), each with its own `go.mod`, `build.sh`, and `README.md`
- `pkg/`: reusable Go libraries imported by modules in `apps/` (currently only `music`)
- `tools/`: one-off / helper tools (flashing, firmware patching, QEMU debugging environment)

`apps/client` is the Go client that runs on the XiaoAI speaker. It connects to the Server, reports speech-recognition results and playback status, forwards the audio stream, and responds to commands from the Server such as playback, TTS, and Shell RPC.

`apps/chat` is a Go AI Server in text-streaming + TTS mode, deployed as a single binary. After the user speaks, the Server sends the recognized text to an OpenAI-compatible API, receives the answer as a stream, and has the XiaoAI speaker play it sentence by sentence via TTS. It is a good fit for Chat AIs such as GPT, Claude, DeepSeek, and Qwen, and for keyword-triggered, interruptible voice assistants.

`apps/gemini` is a Go AI Server for the Gemini Live API real-time voice mode, deployed as a single binary. It sends the speaker's microphone PCM audio to Gemini Live and plays the PCM audio returned by Gemini back on the speaker. It does not rely on TTS and suits more natural real-time voice conversations.

`pkg/music` is a reusable music module, currently integrated into `apps/chat`. It can scan local music directories, build a library index, and respond to voice commands like "play Daoxiang", "next track", or "shuffle play"; when a song is not found locally, it can search, play, or download online songs through the LX Sync Server.

Overall data flow:

```text
小爱音箱 apps/client
  -> WebSocket
  -> apps/chat / apps/gemini / 自定义 Server
  -> AI 模型、LX Sync Server、本地音乐文件、脚本或其他服务
  -> 小爱音箱播放语音或音乐
```

## Which Server to choose

If you want to hook up text models such as ChatGPT, Claude, DeepSeek, or Qwen, prefer `apps/chat`. It works in text-streaming + TTS mode and supports keyword triggering, keyword/wake-word interruption, conversation history, and custom replies, and it already integrates `pkg/music`.

If you want to try real-time voice conversations via the Gemini Live API, use `apps/gemini`. It is a real-time audio path from the microphone PCM to Gemini Live and back to PCM playback on the speaker. It is currently half-duplex: you cannot interrupt the AI while it is speaking.

If you mainly want to turn the XiaoAI speaker into a local music player, use `apps/chat + pkg/music`. `pkg/music` searches the local library first; as long as there is any local hit, it plays local files and never triggers a remote search. Only when a regular song cannot be found locally at all does it fall back to the LX Sync Server online.

## Core features

### apps/chat: connect Chat AI

`apps/chat` is the recommended general-purpose AI assistant entry point. It supports the OpenAI-compatible Chat Completions API, so you can connect:

- OpenAI GPT series
- Claude (via OpenRouter)
- DeepSeek
- Qwen
- Other OpenAI-compatible services

Highlights:

- Streaming text output with sentence-by-sentence TTS playback for faster responses.
- Keyword-triggered AI, so that not every sentence goes to the model.
- Keyword or wake-word interruption of a playing AI reply.
- Custom fixed replies, both text and audio URLs.
- A `/admin` web management page to edit the chat YAML config online and test TTS playback.
- Integrated `pkg/music`, so it works as both an AI assistant and a music player.

Docs: [`apps/chat/README_EN.md`](apps/chat/README_EN.md)

### apps/gemini: connect Gemini Live AI

`apps/gemini` targets real-time voice conversations. Instead of text + TTS, it sends the XiaoAI speaker's microphone audio straight to the Gemini Live API and plays the audio Gemini returns.

Highlights:

- End-to-end audio: 16kHz PCM input, 24kHz PCM output.
- Gemini server-side VAD, supporting continuous conversation.
- Single Go binary deployment.
- Half-duplex design: the microphone is muted while the AI speaks to avoid echo.

Docs: [`apps/gemini/README_EN.md`](apps/gemini/README_EN.md)

### pkg/music: local music, online music, and downloads

`pkg/music` is the music module of `apps/chat`. Once enabled, you can say things like:

```text
播放稻香
播放周杰伦
下一首
上一首
随便听听
单曲循环
全部循环
随机播放
停止播放
刷新曲库
默认故事是三国演义第一季
播放第4集
```

It supports:

- Scanning local music directories and extracting metadata such as song title, artist, and album.
- Fuzzy search by song title, artist, album, or file name.
- Serving local audio URLs to the speaker for playback via an HTTP file service.
- Watching the speaker's playback status and automatically advancing to the next song when one ends.
- Stories and audiobooks, e.g. "play Journey to the West, episode 11".
- Default-story context: after you say "the default story is Romance of the Three Kingdoms, season 1", a later "play episode 4" is automatically resolved to that series.
- LX Sync Server online fallback.

LX Sync Server project: [XCQ0607/lxserver](https://github.com/XCQ0607/lxserver)

Configuration example:

```yaml
music:
  enabled: true
  dirs:
    - /path/to/music

  lx:
    enabled: true
    base_url: "http://localhost:9527"

    # 推荐使用普通用户 token，或配置 username/password 自动登录获取 token
    user_token: ""
    username: "your_lx_user"
    password: "your_lx_password"

    # 不建议日常播放依赖 admin 口令；保留仅用于兼容
    frontend_auth: ""

    # false: 直接播放 LX 返回的远程 URL
    # true:  通过 LX 代理下载到本地后播放
     download: false            # 普通播放不下载；说“下载歌曲”时才保存
    download_dir: ""  # 空则下载到 music.dirs[0]

    # LX 音源：kw=酷我，tx=QQ音乐，wy=网易云，kg=酷狗，mg=咪咕
    source: "kw"
    # 128k / 320k / flac，取决于源和歌曲
    quality: "128k"
```

Local-first rules:

- If you say "play Daoxiang" and the local library has Daoxiang, the local file is played directly.
- If you say "play Jay Chou" and the local library has Jay Chou's songs, the locally found Jay Chou track list is played.
- If there is no Daoxiang locally, you can say "play Jay Chou's Daoxiang": `pkg/music` will search via the LX Sync Server and play online; saying "download Jay Chou's Daoxiang" downloads it as `稻香 - 周杰伦.mp3` and then plays it.
- Any local hit prevents LX remote search or download.

Docs: [`pkg/music/README_EN.md`](pkg/music/README_EN.md)

## Quick start

> [!IMPORTANT]
> This guide mainly targets the **XiaoAI Speaker Pro (LX06)** and the **Xiaomi Smart Speaker Pro (OH2P)**. Do not apply it to other models directly — the flashing and patching process may differ.

### 1. Prepare the speaker

Flash it and enable SSH first. Either path works:

- **Download pre-patched firmware** (recommended for most users): find the `xxx_patched.squashfs` for your model on [GitHub Releases](https://github.com/idootop/open-xiaoai/releases), see [`tools/client-patch/README_EN.md`](tools/client-patch/README_EN.md)
- **Build the patched firmware yourself**: [`tools/client-patch/README_EN.md`](tools/client-patch/README_EN.md)

Once you have `xxx_patched.squashfs`, flash it and enable SSH following the flashing guide: [`docs/flash.md`](docs/flash.md)

### 2. Run the client on the speaker

`apps/client` connects to your Server. See [`apps/client/README_EN.md`](apps/client/README_EN.md) for download and usage.

Common way to run:

```shell
/data/open-xiaoai/client ws://你的server地址:4399
```

If you want to run `apps/gemini` and `apps/chat` at the same time, use the switch mode:

```shell
/data/open-xiaoai/client -switch ws://你的IP:4399 ws://你的IP:4400
```

Docs: [`apps/client/README_EN.md`](apps/client/README_EN.md)

### 3. Run chat

Download the `chat_*.tar.gz` for your platform from [Releases](https://github.com/cxjava/open-xiaoai/releases/latest) (or build it yourself with `bash build.sh` under `apps/chat`):

```shell
# 下载并解压（以 Linux x86_64 为例）
curl -L https://github.com/cxjava/open-xiaoai/releases/latest/download/chat_Linux_x86_64.tar.gz \
  | tar -xz -C /opt/open-xiaoai-chat
cd /opt/open-xiaoai-chat

# 编辑配置后启动
vim config.yaml
./chat -config config.yaml
```

By default it listens on `ws://0.0.0.0:4399`. If you want to run it alongside `apps/gemini`, change `apps/chat` to port `4400`.

After startup, open `http://你的IP:4399/admin` for the web management page. The page reads and overwrites the YAML file given by `-config`; before exposing it beyond your LAN, configure Basic Auth in `auth.users`.

Docs: [`apps/chat/README_EN.md`](apps/chat/README_EN.md)

### 4. Run gemini

```shell
curl -L https://github.com/cxjava/open-xiaoai/releases/latest/download/gemini_Linux_x86_64.tar.gz \
  | tar -xz -C /opt/open-xiaoai-gemini
cd /opt/open-xiaoai-gemini
vim config.yaml
./gemini -config config.yaml
```

You need a Gemini API Key created in Google AI Studio first; the `GEMINI_API_KEY` environment variable also works.

Docs: [`apps/gemini/README_EN.md`](apps/gemini/README_EN.md)

### 5. Enable pkg/music

`pkg/music` is enabled through the `config.yaml` of `apps/chat`:

```yaml
music:
  enabled: true
  dirs:
    - /path/to/music
```

To play and download online songs, also configure `music.lx` and run the LX Sync Server separately.

## Related projects

If you prefer not to flash the device, or your model is not a good fit for this project, have a look at:

- [idootop/mi-gpt](https://github.com/idootop/mi-gpt)
- [idootop/migpt-next](https://github.com/idootop/migpt-next)
- [yihong0618/xiaogpt](https://github.com/yihong0618/xiaogpt)
- [hanxi/xiaomusic](https://github.com/hanxi/xiaomusic)
- [XCQ0607/lxserver](https://github.com/XCQ0607/lxserver)

## References

- [XiaoAI speaker research notes](https://github.com/yihong0618/gitblog/issues/258)
- [jialeicui/open-lx01](https://github.com/jialeicui/open-lx01)
- [duhow/xiaoai-patch](https://github.com/duhow/xiaoai-patch)
- [javabin.cn XiaoAI notes](https://javabin.cn/2021/xiaoai_fm.html)
- [xuanxuanblingbling IoT articles](https://xuanxuanblingbling.github.io/iot/2022/09/16/mi/)

## Disclaimer

1. **Scope**  
   This project is an open-source, non-profit project intended for academic research or personal testing only. It is strictly forbidden to use it for commercial services, network attacks, data theft, system damage, or any other scenarios that violate the Cybersecurity Law or the laws of the jurisdiction where the user is located.

2. **Unofficial statement**  
   This project is independently developed by third-party developers and has no affiliation or cooperation with Xiaomi Group or its affiliates, nor has it received any official authorization, endorsement, or technical support from them. All rights to the trademarks, firmware, and cloud services involved in the project belong to Xiaomi Group. If the rights holder asserts a claim, the user must immediately and proactively stop using and delete this project.

By continuing to download or run this project, you confirm that you have fully read and agreed to the [user agreement](agreement.md); otherwise, please immediately stop using and completely delete this project.

## License

MIT License
