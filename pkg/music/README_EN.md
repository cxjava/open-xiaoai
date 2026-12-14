[简体中文](README.md) | **English** | [Русский](README_RU.md)

# pkg/music

A reusable local music playback module, currently integrated by [apps/chat](../../apps/chat/README_EN.md). Pure Go implementation with no ffmpeg dependency; automatic track switching is implemented by listening to the `playing` events reported by the client.

> ℹ️ **apps/gemini does not integrate this module**: apps/gemini is a pure real-time conversation scenario (half-duplex) and does not consume `instruction` events. If you need local music capability, use apps/chat.

## Features

- **Music library index**: recursively scans the configured directories and extracts metadata (title/artist/album) using dhowden/tag
- **Keyword search**: fuzzy matching by title, artist, album and file name, sorted by relevance
- **Voice commands**: play, download, previous, next, stop, shuffle play, playback mode, refresh library
- **HTTP file server**: `/file/{hex(path)}/{filename}`, whitelist + Range support
- **Playback queue**: search/shuffle results are enqueued; sequential, repeat-one, repeat-all and shuffle playback modes are supported
- **Automatic track switching**: listens for the `Idle` state of the `playing` event and triggers the next track
- **Stories/audiobooks**: “play story” and “play audiobook” are separate trigger words that do not get confused with the regular “play music”; commands like “play story Journey to the West episode 11” and “play story Romance of the Three Kingdoms season 1 episode 48” are supported, with sorting by episode number, playing a specified episode, and automatic continuation with the next episode
- **Default story context**: the current default story can be set via a voice command; once set, saying “play episode 4” or “play story episode 300” automatically completes it to the corresponding episode of the default story
- **Resume story playback**: the series name + episode number of the most recently played story is recorded automatically (persisted to disk, survives restarts); saying “resume the story” continues automatically from the last position

---

## Configuration File Example

Full configuration example (all fields are optional; defaults are used when not configured):

```yaml
music:
  enabled: true
  dirs:
    - /path/to/music1
    - /path/to/music2

  # 支持的音频格式，缺省为 [.mp3, .flac, .wav, .m4a, .aac, .ogg]
  extensions:
    - .mp3
    - .flac
    - .wav
    - .m4a
    - .aac
    - .ogg

  search:
    max_results: 20              # 搜索/随机返回的最大数量
    refresh_interval_sec: 0       # 定时刷新间隔（秒），0=禁用
    index_file: "cache/music_index.json"  # 索引缓存路径

  history:
    file: "cache/play_history.json"  # 播放历史文件（"继续播放故事"依赖它，只记录故事/有声书）
    music_file: "cache/music_history.json"  # 普通音乐断点（当前曲+估算位置+剩余本地队列），"继续播放"用
    favorites_file: "cache/favorites.json"  # 收藏列表

  commands:
     play_keywords: ["播放"]       # 前缀匹配，提取后缀为搜索关键词
    download_keywords: ["下载"]   # 明确下载在线歌曲，下载成功后播放
    stop_keywords:
      - "停止播放"
      - "停止"
      - "闭嘴"
      - "别放了"
      - "不要放了"
      - "关机"
    next_keywords: ["下一首", "下一个", "下一集", "下一章", "下一回", "下集", "换一集"]
    previous_keywords: ["上一首", "上一个", "上一集", "上一章", "上一回", "上集"]
    pause_keywords: ["暂停", "暂停播放", "暂停一下", "先暂停"]   # 真暂停，保留队列和进度（优先级高于 stop_keywords）
    resume_keywords: ["继续播放", "接着播放", "恢复播放"]           # 明确口令，任何时候都生效
    resume_short_keywords: ["继续", "接着放", "继续放", "继续听", "接着听"]  # 短口令，仅音乐会话中生效
    # 短控制口令（暂停/继续/下一首/上一首/收藏/取消收藏）只在有当前曲（播放中或暂停中）时才被
    # 音乐模块接管，否则交还给 AI/小爱。设为 false 恢复为任何时候都接管。
    session_only_short_commands: true
    favorite_add_keywords: ["加入收藏", "收藏", "收藏这首", "收藏这首歌", "收藏歌曲", "我喜欢这首歌", "喜欢这首歌"]
    favorite_remove_keywords: ["取消收藏", "取消收藏这首", "取消收藏这首歌", "不喜欢这首歌", "从收藏里删除"]
    play_favorites_keywords: ["播放收藏", "播放我的收藏", "播放收藏歌单", "播放歌单收藏", "听收藏", "播放收藏的歌", "播放我收藏的歌"]
    continue_story_keywords: ["继续播放故事", "接着播放故事", "继续听故事", "接着听故事", "继续讲故事", "接着讲故事", "继续故事", "接着故事"]
    refresh_keywords: ["刷新曲库"]
    random_play_keywords: ["随便听听"]       # 随机取一批歌曲播放
    repeat_one_keywords: ["单曲循环"]
    repeat_all_keywords: ["全部循环", "列表循环"]
    shuffle_mode_keywords: ["随机播放"]     # 切换为随机播放模式
    abort_xiaoai_on_play: true    # 播放本地歌曲前打断小爱云端 NLP，避免云端试听版 URL 覆盖本地播放
    abort_xiaoai_heartbeat_sec: 30 # 播放期间周期性打断小爱云端，0=关闭（默认 30）

  http:
    port: 18080
    base_url: ""                 # 空则自动检测 LAN IP，多网卡时建议显式配置

  # LX Sync Server 在线音乐（可选）
  # 本地曲库搜不到时，调用 LX Server 搜索并获取播放直链
  lx:
    enabled: false
    base_url: "http://localhost:9527"
    user_token: ""               # 推荐：LX 普通用户 API Token（x-user-token）
    username: ""                 # 可选：普通用户名；未配置 user_token 时自动登录获取 token
    password: ""                 # 可选：普通用户密码；日志不会打印此值
    frontend_auth: ""            # 可选：admin 管理口令；不建议日常播放依赖
     download: false              # true: 普通播放本地没有的歌时先下载再播（失败退回在线）；false: 在线直接播
    download_dir: ""             # 下载目录；空则使用 music.dirs[0]
    source: "kw"                 # kw / tx / wy / kg / mg；可写多个："wy,kw" 或 [wy, kw]
                                 # 多个时并发搜索所有平台、合并打分；同样匹配的歌按这里的顺序优先
    quality: "128k"              # 128k / 320k / flac；可写多个："320k,128k"，按顺序尝试，取不到就降级
    timeout_sec: 10

  # 播放器行为（可选）
  player:
    watchdog_enabled: false            # 主动续播机制，默认关闭
    preempt_margin_sec: 2              # 主动续播提前量（秒），默认 2
    diagnostic_interval_sec: 0         # 诊断快照间隔（秒），0=关闭（默认）
    announce_episode_before_play: true # 切到新一集前是否播报“现在播放第X集”，默认开启

  # 故事/有声书分类（可选），用于精确匹配与集数解析
  stories:
    - name: "西游记"
      aliases: ["西游"]
      dir: "/path/to/music/儿童/西游记"   # 可选，限定目录
      episode_pattern: "第?(\d+)[集回]"  # 保留字段：当前版本尚未按单个 story 覆盖集数提取规则
    - name: "水浒传"
      aliases: ["水浒"]
      dir: "/path/to/music/儿童/水浒传"
```

### Minimal Configuration

Just enable it and specify the directories:

```yaml
music:
  enabled: true
  dirs:
    - /home/user/Music
```

### Story/Audiobook Directory Suggestions

Children's stories can be organized as “series name/episode number” and used without configuring `stories`:

```
/music/
├── 流行/              # 普通音乐
└── 儿童/              # 故事
    ├── 西游记/
    │   ├── 第01集.mp3
    │   ├── 第02集.mp3
    │   └── ...
    ├── 水浒传/
    │   ├── 水浒传_01.mp3
    │   └── ...
```

Supported filename formats include `第11集`, `11集`, `第11回`, `01` (a bare numeric prefix — for example, `048.48 xxx.mp3` is also recognized as episode 48), etc. Configuring `stories` allows adding aliases (for example, `西游` for `西游记`) or restricting directories.

Episode numbers in voice commands support both Arabic and Chinese numerals: 「第11集」, 「第六集」, 「第二十三集」 and 「第一百集」 are all parsed correctly (XiaoAI's ASR often transcribes single-digit numbers in Chinese numerals — for example, it recognizes “第6集” as “第六集”).

### Story/Music Trigger Word Separation

By default 「播放」 (“play”) is the only playback prefix: both 「播放音乐 xxx」 (“play music xxx”) and 「播放故事 xxx」 (“play story xxx”) hit the same `play_keywords`,
and the module then strips the resource-type words (`故事` (“story”), `有声书` (“audiobook”), `音乐` (“music”), `歌曲` (“song”), `本地音乐` (“local music”), `本地歌曲` (“local song”)) internally.
Among these, **「故事」 and 「有声书」 are independently recognized prefixes**:
as soon as you say 「播放故事 xxx」 or 「播放有声书 xxx」, playback is forced into the story branch — “search by episode, sort by episode, automatically continue with the next episode” —
and an exact match of the series name/alias in the `stories` configuration is no longer required for the utterance to be recognized as a story. This way, “playing stories for the kids” and “playing music” no longer interfere with each other.

If you do not need custom keywords, the following already works by default:

```
播放故事 西游记          → 故事模式，从第 1 集开始
播放故事 西游记 第11集    → 故事模式，从第 11 集开始
播放有声书 三国演义       → 故事模式
播放音乐 晴天             → 普通音乐搜索
播放 晴天                 → 普通音乐搜索（未加资源词，走通用搜索，不下载）
下载 晴天                 → 下载在线歌曲，播报下载成功后播放本地文件
```

If you want to customize the prefix words, override them under `commands` (this replaces the defaults wholesale — make sure to keep the original words):

```yaml
music:
  commands:
    play_keywords: ["播放"]   # 触发词前缀不变，仍是"播放"
```

> Currently the story/audiobook prefix words (`故事`, `有声书`) are not yet a separate YAML configuration option; to add or remove synonyms,
> edit `storyResourcePrefixes` in `pkg/music/commands.go` (if you need this, feel free to open an issue to make it configurable).

### Configuration Field Reference (Aligned with the Implementation)

- `commands.abort_xiaoai_heartbeat_sec`: the interval (in seconds) for periodic AbortXiaoAI while the local queue is playing; default `30`; set explicitly to `0` to disable.
- `player.watchdog_enabled`: whether to enable the proactive continuation mechanism (switching to the next track ahead of time based on duration); default `false`.
- `player.preempt_margin_sec`: how far in advance (in seconds) the proactive continuation switches; default `2`.
- `player.diagnostic_interval_sec`: the interval (in seconds) for periodically printing `player_get_context` diagnostics during playback; default `0` (disabled).
- `player.announce_episode_before_play`: whether to announce “Now playing episode X” before switching to each new episode; default `true`.
- `stories[].episode_pattern`: in the current version this is a reserved field and does not yet take effect per story; episode extraction still uses the module's built-in rules (supports `第11集`, `11集`, `第11回`, `01`, etc.).

### Default Story Context Commands

When you have many stories at home, you can first set a “current default story”, and afterwards only say the episode number instead of repeating the series name every time.

Supported commands:

```text
默认故事是 三国演义第一季
默认故事设为 三国演义第一季
设置默认故事 三国演义第一季
把默认故事设为 三国演义第一季
```

Once it is set successfully, it announces:

```text
好的，当前默认故事是三国演义第一季
```

After setting it, you can directly say:

```text
播放第4集
播放故事第300集
```

The system automatically completes these with the default story into:

- “Romance of the Three Kingdoms Season 1, episode 4”
- “Romance of the Three Kingdoms Season 1, episode 300”

Query and clear commands:

```text
当前默认故事是什么
默认故事是什么
清除默认故事
取消默认故事
```

If you say “play episode 4” before a default story has been set, it responds: `Please tell me which story or song you want to play`.

### Resuming Stories (Playback Progress Restored Across Restarts)

Every time playback switches to a new episode, the system automatically records the “series name + episode number” to disk (`history.file`, default
`cache/play_history.json`); only stories/audiobooks are recorded, not regular music/online songs.

Even if the device is powered off midway or the service restarts, just say:

```text
继续播放故事
接着播放故事
继续听故事
接着听故事
继续讲故事
接着讲故事
继续故事
接着故事
```

and it automatically reads the last record and continues playing from “the episode you were last listening to”, without you having to repeat the series name or episode number.

Sample feedback: `OK, resuming Journey to the West, continuing from episode 24`.

If there are no playback records yet, it responds: `No stories have been listened to yet, so I don't know what to continue with`.

Note: this feature deliberately implements only “resume by episode”, not second-level resumption — stories are played as whole-episode mp3 files, and there is no
concept of “played up to second N”; the granularity is only “which episode you got to”, which is enough for everyday use.

### Audiobooks with Multiple Seasons/Nested Directories (Episode Renumbering)

Some content is organized as “series/season N/subdirectory/file”, and **episode numbering restarts from 1 in every season**,
for example:

```
/gushi/
└── 怀沙说《三国演义》爆笑解读国学名著第1季/
    ├── 001-499/
    │   ├── 001.01 发刊词：他们何以成为英雄？｜三国演义.mp3
    │   ├── ...
    │   └── 054.54 攻城的艰难（上）｜三国演义.mp3
    └── 499-729/
└── 怀沙说《三国演义》爆笑解读国学名著第2季/
    ├── 001-499/
    └── 500-/
```

In this case the file names themselves do not contain the characters “三国演义” (“Romance of the Three Kingdoms”), and episode numbers repeat across the two seasons (both have “048”),
so **the directory must be explicitly restricted via `stories[].dir`** to tell the seasons apart:

```yaml
music:
  dirs:
    - /root/open-xiaoai/gushi
  stories:
    - name: "三国演义第1季"
      aliases: ["三国第一季", "三国演义第一季", "三国 第一季"]
      dir: "/root/open-xiaoai/gushi/怀沙说《三国演义》爆笑解读国学名著第1季"
    - name: "三国演义第2季"
      aliases: ["三国第二季", "三国演义第二季", "三国 第二季"]
      dir: "/root/open-xiaoai/gushi/怀沙说《三国演义》爆笑解读国学名著第2季"
```

Once configured:

- “Play story 三国 第一季 第48集” (“Three Kingdoms, season 1, episode 48”) → hits the `三国第一季` alias, restricts the directory to season 1,
  and starts playback from `048.48 贪官与贿赂（上）｜三国演义.mp3`.
- After that episode finishes (the device reports `playing=Idle`), the player automatically takes the next item from the queue — `049.49 ...` — with no extra configuration.
- The number of items enqueued at once is limited by `search.max_results` (default 20), but **once this batch finishes playing, the next batch is fetched automatically**
  (episodes 21–40, ...), so there is no need to increase `search.max_results` to enqueue a whole season at once — this also keeps
  the result counts of regular music search/shuffle unaffected (they share the same `search.max_results`).

> ⚠️ **`stories[].dir` must fall within the scan scope of `music.dirs`** (it must be one of the `music.dirs` entries itself or a subdirectory of one).
> `stories[].dir` is only used for “directory restriction filtering” and by itself does **not** trigger an extra scan — if you only set
> `stories[].dir` but forget to add the parent directory `/root/open-xiaoai/gushi` to `music.dirs`,
> the files in that directory will not be indexed at all, and `SearchEpisode` will keep finding zero matches. At startup the module checks each
> `stories[].dir`; if it is not covered by `music.dirs`, it prints the warning `⚠️ [music] stories[...].dir=... 不在 music.dirs=... 扫描范围内`. If something goes wrong, look for this line in the logs first.

### Automatic Episode Continuation (Across Batches, Without Raising max_results)

`search.max_results` is the limit for a single search/enqueue, and it also affects the number of results for regular music search and shuffle play.
If you raise it to hundreds or thousands just to play a story season with hundreds of episodes, regular searches like “play Jay Chou” will also
start returning piles of low-relevance results, which is usually not what you want.

So episode-based playback (`useEpisode=true`, i.e. commands that hit the “story/audiobook” prefixes or carry “第N集” (episode N)) uses a different
mechanism: only `search.max_results` items are enqueued at a time (20 episodes by default), but **after this batch finishes playing, the next batch is fetched automatically,
continuing from the last episode of the previous one** (for example, after episodes 1–20 finish, episodes 21–40 follow automatically, ...), until some batch
finds nothing more — the user never needs to say “play” again, nor to raise `search.max_results`.

This automatic continuation is enabled only for episode-based playback; when regular search results finish, the shuffle list finishes, or an online (LX) track finishes,
it is still a “normal stop” and is not affected by the continuation logic of a previous episode-based playback session.



### Auto-Switching to the Next Track Even After the Physical Pause/Stop Button Is Pressed

A known pitfall: after the physical pause/stop button is pressed, `mphelper mute_stat` reports not `"Paused"` (2)
but jumps straight to `"Idle"` — from our point of view this is indistinguishable from “the track finished naturally”. As a result, when the user presses
the physical pause button it is treated as “finished” and the next track is auto-switched, making the physical pause button effectively useless (and due to the repeated misjudgments,
several episodes can even be skipped in rapid succession within seconds or tens of seconds).

Fix: use each mp3's real playback duration resolved at indexing time (`IndexedSong.DurationMs`) as a fallback check —
if the time since the last `PlayURL` is far shorter than the track's real duration (below 70%), it most likely did not “finish
naturally”, but was interrupted manually by the user; in that case the next track is not auto-switched and playback honestly stops here. This check
applies only to `.mp3` files whose real duration could be resolved; other formats do not have this layer of protection, and the physical pause button
may still run into this problem with them.

The log line `⏸️ [music/player] 忽略 Idle: 只播放了 .../... (<70%)，判定为设备被手动暂停/停止...` means this fallback is in effect.

### The Cloud Preempting Local Playback

`commands.abort_xiaoai_on_play` is enabled by default. When the user says “play some song”, XiaoAI's native cloud NLP may also recognize the same utterance and, 1–2 seconds later, push down a preview-version URL that overrides the file the local music module has just started playing. When enabled, the music module interrupts the XiaoAI cloud pipeline around local playback depending on the scenario, avoiding this race condition.

Timing notes (implementation details):

- Story/episode-based playback (story prefix hit or “episode N” present): `AbortXiaoAI -> Speak -> SetQueue`
  - This suppresses the concurrent cloud voice feedback first, avoiding overlap with the local “OK, found episode X...” prompt.
- Regular music playback: `Speak -> AbortXiaoAI -> SetQueue`
  - This avoids the problem seen on some devices where “tts_play.sh is unstable for a short window right after mico_aivs_lab is restarted”.

If you only want to observe the native XiaoAI behavior, or have confirmed that the device firmware does not have this kind of override problem, you can disable it explicitly:

```yaml
music:
  commands:
    abort_xiaoai_on_play: false
```

### The CP Resume Preemption Problem: Default Protection + Optional Proactive Continuation Mechanism

**Root cause (confirmed by measurements with diagnostic snapshots)**: the device's mediaplayer has its own “third-party content provider (CP) resume” mechanism that is completely unrelated to `mico_aivs_lab` (XiaoAI cloud
NLP) — whenever mediaplayer truly enters idle and has no next URL queued, it goes on to restore what you were previously listening to halfway through with the native XiaoAI. If you periodically dump
`ubus call mediaplayer player_get_context` during playback, right around the moment a local track finishes naturally an extra field suddenly appears in the returned result:

```json
"audio_meta": {
  "audio_id": "1273513942314913097",
  "cp": { "name": "ximalaya", "album_id": "53712041", "episode_index": 22 },
  "audio_type": "BOOKS"
}
```

`cp.name` is `ximalaya` (Ximalaya) — this is the device's built-in third-party content-source resume feature.

**Default protection: the AbortXiaoAI playback heartbeat (`commands.abort_xiaoai_heartbeat_sec`, 30 seconds by default)**

It periodically restarts `mico_aivs_lab` while the local queue is playing. Although in theory CP resume and `mico_aivs_lab` are
two separate mechanisms and restarting the latter does not directly clear the CP-side state, **in practice, after the interval was set to 30 seconds, the problem of “auto-advancing once to the next episode and then being switched over to Ximalaya content” never reproduced again** — the effect was better than expected. This is currently the
default, out-of-the-box protection and requires no extra configuration:

```yaml
music:
  commands:
    abort_xiaoai_heartbeat_sec: 30   # 默认 30 秒；设为 0 可关闭这个心跳
```

**An optional, more forceful measure: the proactive continuation mechanism (disabled by default)**

If the heartbeat approach is still not enough on your device, you can enable this “harder” mechanism: using each song's real playback duration obtained by parsing mp3 frame headers at indexing time (`IndexedSong.DurationMs`, see `pkg/music/mp3duration.go`), it proactively switches to the next track `preempt_margin_sec` (default 2 seconds) before the estimated duration ends, leaving the CP resume no opening at all — the device simply never gets a chance to enter the “idle with no next URL” state. Genuine `Idle` events
are still handled normally; the two do not conflict.

```yaml
music:
  player:
    watchdog_enabled: true      # 默认关闭；心跳方案不够用时可以打开
    preempt_margin_sec: 2       # 默认 2 秒；下限 1 秒，上限不超过真实时长的 20%
```

The log line `🐕 [music/player] 主动续播: ... 抢在设备原生续播机制（如第三方内容源 CP 恢复）接管前主动切到下一首` means this mechanism is at work. It applies only to `.mp3` files whose real duration could be resolved
(`IndexedSong.DurationMs > 0`); other formats (flac/wav/m4a/aac/ogg) and files that fail to resolve have no such
protection and rely entirely on the `Idle` event itself.

If you already have a `cache/music_index.json` (generated by an earlier version, without the `duration_ms` field), you do not need to delete it manually or “refresh the library” — at the next start-up the module automatically detects that mp3 files are missing this field and backfills it once (only for
files whose size/mtime have not changed but which lack duration information); afterwards the normal incremental refresh takes over, and nothing is re-parsed every time.

> ⚠️ The lead time comes at a cost: roughly the last `preempt_margin_sec` seconds of each track are sacrificed (usually the
> outro/silence, so the impact is small). If you find content being cut off too early (for example, files where the CBR assumption has a large error), you can reduce
> `preempt_margin_sec`; if CP resume occasionally still grabs control, you can increase it to leave more margin.
>
> **Measured record (2026-07-31)**: with the default 3-second lead time, 4 tracks in a row all successfully switched before CP resume took over;
> the `audio_meta.cp` field never appeared again in diagnostic snapshots throughout. The default was later reduced to 2 seconds, which was equally stable and effective.
> But further testing showed that raising `abort_xiaoai_heartbeat_sec` alone to 30 seconds (without the proactive continuation or
> diagnostics) also reliably kept the problem from reproducing, and without the cost of “sacrificing the tail of each track”, so in the end the heartbeat became
> the default, out-of-the-box protection, and the proactive continuation mechanism was demoted to an optional, more forceful fallback.
>
> This mechanism was at one point removed entirely because latency was perceptible in the experience, but that test was actually running the old version from before the removal
> (a reactive watchdog that only remedied a few minutes after playback ended) — completely unlike this implementation of “proactively switching a few seconds early”.
> If you have ever run into a situation where it “seemed not to work”, first confirm that what you deployed is the latest code.

### Diagnostic Snapshots (Troubleshooting Tool, Disabled by Default)

Periodically prints the raw output of `ubus call mediaplayer player_get_context` during playback — it was precisely this feature that captured the `cp.name=ximalaya` evidence above. It does not need to be left on in day-to-day operation (disabled by default, to avoid flooding the logs);
if you want to keep investigating, or to confirm that the proactive continuation mechanism is still reliably grabbing control (normally you should no longer see
the `audio_meta.cp` field appear), you can turn it on at any time:

```yaml
music:
  player:
    diagnostic_interval_sec: 15   # 默认关闭（0）；需要排查时可以设成 15 秒左右
```

The log line `🔬 [music/player] player_get_context 诊断快照 (periodic): ...` means this diagnostic is at work.

---

## Voice Command Examples

| User says | Action |
|--------|------|
| Play Xu Song | Searches for “Xu Song”, enqueues the results and plays |
| Play the song Jay Chou “Qing Tian” | Strips the 「歌曲」 (“song”) resource word and searches for “Jay Chou Qing Tian”, playing the highest-relevance result first |
| Play Journey to the West | Searches for “Journey to the West”, sorts by episode number and starts from episode 1 |
| Play Journey to the West episode 11 | Searches for “Journey to the West” and starts playback from episode 11 |
| Play Water Margin episode 5 | Searches for “Water Margin” and starts playback from episode 5 |
| The default story is Romance of the Three Kingdoms Season 1 | Sets the default story context and announces the current default story |
| Play episode 4 | If a default story is set, starts playback from episode 4 of the default story |
| Play story episode 300 | If a default story is set, starts playback from episode 300 of the default story |
| Resume the story / Keep listening to the story | Reads the playback history and automatically continues from the last series name + episode number heard |
| Next / Previous | Switches to the next or previous item in the queue |
| Just play something (随便听听) | Randomly picks N songs to play (story files under `stories[].dir` are preferentially excluded) |
| Repeat one / Repeat all / Shuffle | Switches the playback mode |
| Play Jay Chou's songs / Play music by the artist Jay Chou | Filters the artist's songs locally by the `artist` tag; if there are none locally, searches online for multiple songs by that artist (deduplicated, backing tracks/DJ/Live skipped) and resolves the direct URL when playback reaches each song |
| Pause | True pause (`mphelper pause`), keeping the queue and progress |
| Short commands such as Continue / Next / Favorite | Take effect only within a music session (a current track exists, playing or paused); when nothing is playing they are handed back to the AI/XiaoAI |
| Resume playback / Continue | If paused, resumes in place; otherwise continues from the most recent music position (or the story history, whichever is newer), rewinding the saved position by 3 seconds before jumping there with `player_set_positon` |
| Add to favorites / Remove from favorites | Favorites/unfavorites the current song (locally by path, online by artist + title) |
| Play favorites | Plays the favorites list; when playback reaches an online song, it is searched again to resolve a direct URL |
| Stop / Shut up (闭嘴) | Records the position, clears the queue and stops |
| Refresh the music library | Rescans the directories and updates the index |

### LX Sync Server Online Fallback

> `随便听听` (“just play something”) is handled with the “listen to music” semantics by default: if `stories[].dir` is configured, random songs are preferentially picked from non-story directories, to avoid randomly landing on story episodes.
> If `stories[].dir` is not configured, the module cannot tell stories from songs, and the random results will come from the entire library.

Once `music.lx.enabled` is enabled, the “play some song” command first searches the local library; if there is no local hit and this is not a story/audiobook episode playback, it falls back to an online search / direct-URL resolution. Online results are no longer simply the first one: they are re-scored by “whether the keywords can be composed from artist + title” (supporting 「周杰伦晴天」, 「晴天周杰伦」, 「周杰伦的晴天」), versions the user did not mention (backing tracks/DJ/Live/covers) are down-ranked, and the top 3 candidates are tried in score order to resolve a direct URL. Three ways of connecting are supported, depending on how you deploy:

- **Embedded mode (recommended)**: `pkg/lx-go` is imported directly into the `pkg/music` process as a Go library — there is no need to manually start another process/port, and search and direct-URL resolution are all in-process function calls.
- **Standalone service mode**: run `pkg/lx-go` as a separate process; `pkg/music` connects to it over HTTP (`base_url`), and the two sides can be deployed separately on different machines.
- **Third-party LX Server**: connect the third-party project [XCQ0607/lxserver](https://github.com/XCQ0607/lxserver), also over HTTP, with account/Token required.

#### Embedded Mode (Recommended): No Manual Process Startup

```yaml
music:
  enabled: true
  lx:
    enabled: true
    embedded: true
    embedded_js_dir: "../lx-go/js"   # 指向音源脚本（可以多个）目录，相对/绝对路径都行
    download: false            # true 时普通播放也先下载再播；false 只在说“下载歌曲”时保存
    download_dir: ""  # 空则下载到 music.dirs[0]
    source: "wy"
    quality: "128k"
```

`pkg/music/go.mod` uses `replace` to pull in `pkg/lx-go` as a local module, and `EmbeddedLX` in `lx_embedded.go` implements the same interface as `LXClient` (`Resolve`/`Download`); when `Module.New()` sees `embedded: true` it automatically uses this implementation and no HTTP/port is involved at all. This wiring has been tested in practice: in-process direct calls, loading 6 audio-source scripts, self-check, searching 「周杰伦 稻香」, resolving the direct URL, downloading to a local file — the whole flow passed in one run. See [pkg/lx-go/README.md](../lx-go/README_EN.md) for details.

#### Standalone Service Mode: Start a Separate lx-go Process over HTTP

```bash
cd pkg/lx-go
go run ./cmd/lxgo-server   # 默认监听 :8080
```

```yaml
music:
  enabled: true
  lx:
    enabled: true
    base_url: "http://127.0.0.1:8080"   # pkg/lx-go 默认端口，和 music 自己的文件服务端口 18080 不冲突
    download: false            # true 时普通播放也先下载再播；false 只在说“下载歌曲”时保存
    download_dir: ""  # 空则下载到 music.dirs[0]
    source: "wy"
    quality: "128k"
    # username/password/user_token/frontend_auth 都不用填：
    # pkg/lx-go 本身不做鉴权，留空的话这边也不会去调用 /api/user/login
```

In this mode, `pkg/music` connects via `LXClient` (`pkg/music/lx.go`) over the standard HTTP protocol:

1. `GET /api/music/search?name={keyword}&source={source}&type=song&page=1&pages=1`
2. `POST /api/music/url`, with the request body `{"songInfo": <first search result>, "quality": "128k"}`
3. The returned `url` is handed to the XiaoAI device for playback

This configuration has been tested in practice with an unmodified `LXClient`: search → direct URL → proxied download to local storage — the whole flow works.

#### Using a Third-Party LX Server (Account/Token Required)

Example:

```yaml
music:
  enabled: true
  lx:
    enabled: true
    base_url: "http://localhost:9527"
    username: "your_lx_user"
    password: "your_lx_password"
    download: false            # true 时普通播放也先下载再播；false 只在说“下载歌曲”时保存
    download_dir: ""  # 空则下载到 music.dirs[0]
    source: "kw"
    quality: "128k"
```

If a regular-user API Token has already been generated in the LX Server panel, prefer it:

```yaml
music:
  lx:
    enabled: true
    base_url: "http://localhost:9527"
    user_token: "lx_tk_xxx"
```

At runtime it prints the LX search requests, search response summaries, direct-URL requests, direct-URL response summaries and the final remote playback URL; the login token is masked in the logs and the password is never printed.

When you say “download Dao Xiang” or “download Jay Chou's Dao Xiang”, online songs are downloaded to local storage via LX's `/api/music/download` proxy, saved by default as `歌名 - 歌手.mp3` (“song title - artist.mp3”), and played automatically once the download succeeds. If the file already exists, it is reused directly and the local file is played; after a download the library index is refreshed, so subsequent local searches can hit it directly. A plain “play” streams online by default; with `lx.download: true` set, the song is downloaded locally first and then played, falling back to the online direct URL if the download fails.

#### Local-First and Remote Trigger Rules

`pkg/music` always searches the local library first. As long as there is any local hit, the local result is played directly and no LX remote search or download is triggered.

For example, when 《稻香》 (“Dao Xiang”) has not yet been downloaded locally, you can say:

```text
播放周杰伦的稻香
```

When it cannot be found locally, 「周杰伦的稻香」 (“Jay Chou's Dao Xiang”) is used for the LX remote search and played online; if you want it saved, say “download Jay Chou's Dao Xiang”.

If 《稻香》 has already been downloaded, you need to use a song title or artist name that the local library can hit exactly:

```text
播放稻香
```

At this point the local library finds 《稻香》 and plays the local file directly, without contacting LX again.

If you say:

```text
播放周杰伦
```

then as long as the local library contains songs by Jay Chou, the locally found list of Jay Chou songs is played and no remote download is triggered either. Only when there is no local hit at all does the LX remote fallback kick in.

---

## Announcement Texts

| Scenario | Announcement |
|------|----------|
| Music directories not configured | The local music directories have not been configured yet |
| No search results | No songs containing {keyword} were found |
| Library empty (shuffle) | The music library is empty, unable to play randomly |
| Search hit | OK, {N} songs found |
| Story with episode specified | OK, {N} episodes found, starting playback from episode {X} |
| Story without episode specified | OK, {N} episodes found |
| Default story set successfully | OK, the current default story is {series name} |
| Query default story | The current default story is {series name} |
| Query default story (not set) | There is no default story yet |
| Default story cleared | OK, the default story has been cleared |
| Only an episode given but no default story | Please tell me which story or song you want to play |
| Story resumed successfully | OK, resuming {series name}, continuing from episode {X} |
| Resume story (no history) | No stories have been listened to yet, so I don't know what to continue with |
| Resume story (file missing) | Episode {X} of {series name} was not found; the file may have been moved or deleted |
| Shuffle hit | OK, randomly playing {N} songs |
| No next track | There is no next track |
| No previous track | Already at the first track |
| Switching to repeat one | Switched to repeat one |
| Switching to repeat all | Switched to repeat all |
| Switching to shuffle | Switched to shuffle |
| Refresh in progress (task exists) | The music library is already refreshing, please wait |
| Refresh started | Refreshing the music library, please wait |
| Refresh finished | Music library refresh finished: {N} songs in total, took {X} seconds |
| Refresh failed | Music library refresh failed, please try again later |

---

## Integration

In the parent module (apps/chat):

```go
// 1. 在 config 结构体中增加 Music 字段
type AppConfig struct {
    // ...
    Music music.MusicConfig `yaml:"music"`
}

// 2. 启动时创建并启动音乐模块
var musicModule *music.Module

if cfg.Music.Enabled {
    musicModule = music.New(&cfg.Music)
    if err := musicModule.Start(ctx); err != nil {
        log.Fatal(err)
    }
    defer musicModule.Stop()
}

// 3. 事件处理：先调 music.OnEvent，返回 true 则跳过 AI
connect.GetHandlers().SetEventHandler(func(event connect.Event) error {
    if musicModule != nil && musicModule.OnEvent(event) {
        return nil  // 音乐模块已处理，不交给 AI
    }
    engine.OnEvent(event)
    return nil
})

// 4. 连接感知 base_url（支持 LAN + Tailscale）：传入 OnConnectionHost 回调
onConnectionHost := func(host string) {
    if musicModule != nil {
        musicModule.SetBaseURLForConnection(host)
    }
}
startServer(ctx, cfg, onConnectionHost)  // 或 startServer(ctx, engine, onConnectionHost)
```

---

## base_url Notes

- **Empty**: the local LAN IP is obtained via a UDP probe (`net.Dial("udp", "8.8.8.8:80")`), and the speaker pulls the audio files from that address
- **Explicitly configured**: with multiple network interfaces or complex networking, it is recommended to specify the full URL in the configuration, e.g. `http://192.168.1.100:18080`
- **Connection-aware**: when integrating, pass an `OnConnectionHost` callback, and the music URL will automatically be built with the host matching the client's connection type (LAN or Tailscale); see [connection-aware-base-url-design](../../docs/connection-aware-base-url-design.md)

---

## The playing Event

apps/client's `SendEvent("playing", status)` passes in a `PlayingStatus` string, so `event.Data` is a JSON string:

- `"Playing"`: playing
- `"Paused"`: paused (does not trigger track switching)
- `"Idle"`: idle; if the state was playing before and the queue is not empty, the next track is played automatically

---

## Dependencies

- `github.com/dhowden/tag`: audio metadata extraction
- `github.com/cxjava/open-xiaoai/apps/client`: the connect package (RPC, Event)
