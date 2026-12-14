[简体中文](../music-go-design.md) | **English** | [Русский](../ru/music-go-design.md)

# pkg/music Module Design

> ⚠️ This document is a design draft (historical document); implementation details may differ from the current code. For configuration options, default values, keywords, and behavior semantics, refer to [`pkg/music/README.md`](../../pkg/music/README_EN.md).
>
> A reusable local music playback module, currently integrated mainly by apps/chat. Pure Go implementation with no ffmpeg dependency; automatic track switching is implemented by listening to `playing` events reported by the client.

---

## Design Summary

| Item | Solution |
|------|------|
| Package path | `pkg/music` |
| Configuration | `music.enabled` + `music.dirs` + `music.http` etc. |
| Integration | In the parent module's `OnEvent`, call `music.OnEvent(event)` first; if it returns true, skip the AI |
| File server | Dedicated HTTP port 18080, `/file/{hex}/{filename}`, whitelist |
| Metadata | dhowden/tag, no ffmpeg |
| Automatic track switching | Listens to the `playing` event, plays the next track when `Idle` |
| Dependencies | apps/client (connect package), dhowden/tag |

---

## 1. Goals and Scope

### 1.1 Goals

- **Standalone module**: `pkg/music` as a reusable package
- **Configuration driven**: just add the `music` config block to the config of apps/chat / apps/gemini to enable it
- **Static HTTP server**: maps local music directories to LAN URLs for the speaker to fetch
- **Automatic track switching**: based on the `playing` event reported by the client, listens for `Playing → Idle` to trigger the next track

### 1.2 Feature Scope

| Feature | Description |
|------|------|
| Music library index | Recursively scans the configured directories, extracts metadata with dhowden/tag (title/artist/album) |
| Keyword search | Fuzzy matching by title, artist, album, file name |
| Voice commands | Play, stop, random play, refresh the music library |
| HTTP file server | `/file/{hex(path)}/{filename}`, whitelist + Range support |
| Play queue | Search/random results are enqueued and played in order |
| Automatic track switching | Listens to the `playing` event for the Idle state and triggers the next track |

### 1.3 Phase 1 Simplifications

- **Reply interception**: in Phase 1, `stop_tts` is called once before sending the playback URL to reduce overlap between announcements and music. The full version (listening to TTS events and interrupting) can be iterated on later.
- **Periodic refresh**: supported. When `refresh_interval_sec > 0`, a background loop is started; setting it to 0 disables it.

---

## 2. Directory Structure

```
apps/
├── client/
pkg/
├── music/
│   ├── config.go        # MusicConfig 及默认值
│   ├── module.go        # Module 主入口：New/Start/Stop/OnEvent
│   ├── indexer.go       # 曲库索引（tag 元数据）
│   ├── search.go        # 搜索逻辑
│   ├── server.go        # HTTP 静态文件服务
│   ├── player.go        # 播放队列、RPC 调用、Idle 切歌
│   ├── commands.go      # 指令解析与匹配规则
│   └── go.mod
```

---

## 3. Configuration Design

### 3.1 YAML Example

```yaml
music:
  enabled: true
  dirs:
    - /path/to/music1
    - /path/to/music2
  extensions:                    # 可选，缺省用默认列表
    - .mp3
    - .flac
    - .wav
    - .m4a
    - .aac
    - .ogg
  search:
    max_results: 20
    refresh_interval_sec: 0      # 0=禁用定时刷新
    index_file: "cache/music_index.json"
  commands:
    play_keywords: ["播放"]
    stop_keywords:
      - "停止播放"
      - "暂停播放"
      - "暂停"
      - "停止"
      - "闭嘴"
      - "别放了"
      - "不要放了"
      - "关机"
    refresh_keywords: ["刷新曲库"]
    random_play_keywords: ["随便听听"]
  http:
    port: 18080
    base_url: ""                # 空则自动检测 LAN IP，建议显式配置
```

### 3.2 Go Structs

```go
package music

type MusicConfig struct {
    Enabled   bool             `yaml:"enabled"`
    Dirs      []string         `yaml:"dirs"`
    Extensions []string        `yaml:"extensions"`
    Search    SearchConfig     `yaml:"search"`
    Commands  CommandsConfig   `yaml:"commands"`
    HTTP      HTTPConfig       `yaml:"http"`
}

type SearchConfig struct {
    MaxResults         int     `yaml:"max_results"`
    RefreshIntervalSec float64 `yaml:"refresh_interval_sec"`
    IndexFile          string  `yaml:"index_file"`
}

type CommandsConfig struct {
    PlayKeywords       []string `yaml:"play_keywords"`
    StopKeywords       []string `yaml:"stop_keywords"`
    RefreshKeywords    []string `yaml:"refresh_keywords"`
    RandomPlayKeywords []string `yaml:"random_play_keywords"`
}

type HTTPConfig struct {
    Port    int    `yaml:"port"`
    BaseURL string `yaml:"base_url"`
}
```

**Defaults**: when `New` or `Start` runs, if `Extensions` is empty it is filled with the default list; if `base_url` is empty, the LAN IP is auto-detected.

---

## 4. Integration API

### 4.1 Main Entry Point

```go
package music

type Module struct {
    config *MusicConfig
    // 内部状态：indexer, server, player, queue, state, mu...
}

func New(cfg *MusicConfig) *Module
func (m *Module) Start(ctx context.Context) error   // 启动 HTTP 服务、刷新索引、定时刷新
func (m *Module) Stop() error                        // 停止服务
func (m *Module) OnEvent(event connect.Event) bool   // 返回 true 表示已处理
```

### 4.2 How to Integrate

The parent module registers an event handler at `initConnection` time and holds a `music.Module` instance (e.g. an engine field or a package-level variable):

```go
connect.GetHandlers().SetEventHandler(func(event connect.Event) error {
    if musicModule != nil && musicModule.OnEvent(event) {
        return nil
    }
    engine.OnEvent(event)
    return nil
})
```

At startup:

```go
if cfg.Music.Enabled {
    musicModule = music.New(&cfg.Music)
    if err := musicModule.Start(ctx); err != nil {
        log.Fatal(err)
    }
    defer musicModule.Stop()
}
```

---

## 5. Core Module Design

### 5.1 HTTP Static File Server (server.go)

- **Routing**: `GET /file/{hexEncodedPath}/{filename}`
- **Security**: paths are hex-encoded; only absolute paths within the whitelist are allowed
- **Range**: supports `Range: bytes=0-` resumable downloads
- **BaseURL**: when `base_url` is empty, the local LAN IP is obtained via a UDP probe (e.g. `connect("8.8.8.8", 80)`)

```go
func (s *FileServer) CreateFileURL(absPath string) string
func (s *FileServer) AllowFile(absPath string)
```

### 5.2 Music Library Index (indexer.go)

- **Metadata**: `github.com/dhowden/tag` reads ID3/FLAC/MP4 etc.
- **Incremental updates**: decided by path + size + mtime; unchanged entries are reused
- **Concurrency**: metadata extracted by multiple goroutines via `errgroup`
- **Persistence**: JSON written to disk, loaded at startup

```go
type IndexedSong struct {
    Path        string
    NameLower   string
    TitleLower  string
    ArtistLower string
    AlbumLower  string
    Size        int64
    MtimeNs     int64
}
```

### 5.3 Search (search.go)

- **Matching**: the keyword is lowercased, then `strings.Contains` is applied against name/title/artist/album
- **Shuffling**: `math/rand.Shuffle`
- **Truncation**: takes the first `max_results` tracks

### 5.4 Play Queue and RPC (player.go)

- **Queue**: `[]SongItem`, `currentSong *SongItem`, protected by `sync.Mutex`
- **Play**: `ubus call mediaplayer player_play_url '{"url":"...","type":1}'`
- **Stop**: `mphelper pause`
- **Announcements**: `/usr/sbin/tts_play.sh '...'`

```go
func (p *Player) PlayURL(url string) error
func (p *Player) Stop() error
func (p *Player) Speak(text string) error
```

### 5.5 Idle Automatic Track Switching (player.go)

**State**:

```go
type PlaybackState int
const (
    StateIdle    PlaybackState = iota
    StatePlaying
)
```

**Logic**:

```
playing 事件 status == "Idle":
  if state == StatePlaying && len(queue) > 0:
      playNext()
  state = StateIdle

playing 事件 status == "Playing":
  state = StatePlaying

playing 事件 status == "Paused":
  不切歌
```

**Debouncing**: after switching tracks, `state` is set to `StateIdle` immediately, so the brief Idle while the next track is loading does not trigger a repeated switch.

### 5.6 Command Parsing (commands.go)

**Text normalization**: `strings.TrimSpace` plus removal of leading/trailing punctuation `：:，,。！？!？`. For comparison, `strings.ReplaceAll(_, " ", "")` is additionally applied to obtain `normalized`.

**Matching rules**:

| Command | Rule |
|------|------|
| stop | `normalized` exactly matches stop_keywords |
| refresh | `normalized` exactly matches refresh_keywords |
| random | `normalized` exactly matches random_play_keywords |
| play | prefix match against play_keywords; the extracted suffix is the search keyword |

**instruction data format**: compatible with the Go client `{Type:"NewLine", Line:"..."}` and the Rust client `{NewLine:"..."}`. The inner JSON must have `header.namespace=="SpeechRecognizer"`, `name=="RecognizeResult"`, `payload.is_final==true`; `results[0].text` is used.

**Processing order**: evaluated by priority stop > refresh > random > play. When no music command matches, pkg/music does not stop or resume playback on its own; the upper-level AI engine decides whether to interrupt.

---

## 6. Event Flow

### 6.1 instruction → Playback

```
用户「播放许嵩」→ 解析 text → 提取关键词「许嵩」→ 搜索 → 构建队列
→ Speak("好的，找到N首") → stop_tts（可选）→ PlayURL(第一首) → 返回 true
```

### 6.2 playing → Automatic Track Switching

```
歌曲结束 → Client 上报 Idle → state==StatePlaying && queue 非空
→ playNext() → 发送下一首 URL → state=StateIdle
```

### 6.3 instruction → Stop

```
匹配 stop_keywords → clearQueue() + Stop() → 返回 true
```

---

## 7. Announcement Texts

| Scenario | Announcement |
|------|----------|
| Directory not configured | The local music directory has not been configured yet |
| No search results | No songs containing {keyword} were found |
| Empty library (random) | The music library is empty, unable to play randomly |
| Search hit | Okay, found {N} songs |
| Random play hit | Okay, playing {N} songs at random |
| Refresh in progress (task already running) | The music library is refreshing, please wait |
| Refresh starting | Refreshing the music library, please wait |
| Refresh finished | Music library refresh finished: {N} songs in total, took {X} seconds |
| Refresh failed | Music library refresh failed, please try again later |

---

## 8. Command Conflicts

When the user says 「播放今天天气」 ("play today's weather"), 「今天天气」 ("today's weather") is extracted and searched. If there are no results, it announces 「没有找到包含今天天气的歌曲」 ("no songs containing today's weather were found") and returns `false`, and the parent module hands the request to the AI. If there are results, playback proceeds normally. Later, an "excluded keywords" list could be added so that matching requests are handed straight to the AI.

---

## 9. Implementation Order

| Phase | Content |
|------|------|
| 1 | config, defaults, indexer, search, normalize |
| 2 | HTTP server, player (PlayURL/Stop/Speak) |
| 3 | commands parsing, instruction handling, queue management |
| 4 | playing event, Idle automatic track switching |
| 5 | Periodic refresh loop |
| 6 | apps/chat / apps/gemini integration and joint testing |

---

## 10. Dependencies

```go
module github.com/cxjava/open-xiaoai/pkg/music

require (
    github.com/dhowden/tag v0.0.0-20240417053706-3d75831295e8
    github.com/cxjava/open-xiaoai/apps/client v0.0.0
)
```

apps/chat / apps/gemini add `require pkg/music` and a `replace` directive pointing to `../../pkg/music`.

---

## 11. Open Questions

1. **base_url**: auto-detection plus a configurable override. It is recommended to note in the README that explicit configuration is advised with multiple network interfaces or complex networks.
2. **playing event structure**: the apps/client `SendEvent("playing", status)` passes in a `PlayingStatus` string, so `event.Data` is the JSON string `"Playing"`/`"Paused"`/`"Idle"`.
3. **Multiple connections**: currently designed for a single connection; extend later if the multi-speaker scenario requires per-connection queues.
