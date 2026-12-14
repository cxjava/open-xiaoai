[简体中文](README.md) | **English** | [Русский](README_RU.md)

# XiaoAI Speaker Device Script Cheat Sheet

This pile of scripts was picked out of the squashfs from the XiaoAI device firmware image —
located at `tools/client-patch/temp/squashfs-root/{bin,usr/bin,usr/sbin}`; the original image has several hundred of them.

This directory keeps only the small handful that is **useful for secondary development**: the ones the project currently calls,
the ones that can teach you how the device's internal state machine turns, and some tools that can be taken as-is to add new features.

> Source version: L09A (XiaoAI speaker). Script paths on other models are roughly the same, with the names differing occasionally.
> The copies here are purely for reading and reference — do **not** modify them and push them back onto the device over the original files.

---

## 1. Scripts the Project Directly Depends On

### `mphelper` (path: `/usr/bin/mphelper`)

A thin wrapper around the mediaplayer, called all over this project. It wraps that whole `ubus call mediaplayer` bunch. Most commonly used:

| Subcommand | Actual ubus call | Description |
| --- | --- | --- |
| `play` | `player_play_operation {"action":"play","media":"common"}` | Resume playback |
| `pause` | `player_play_operation {"action":"pause","media":"common"}` | Pause (this is the call `Player.Stop()` uses in the project) |
| `toggle` | `player_play_operation {"action":"toggle","media":"common"}` | Play/pause toggle |
| `next` / `prev` | `player_play_operation {"action":"next" / "prev",...}` | Track switching |
| `iot_next` / `iot_prev` | Same as above but without the prompt sound | Suited to automation scenarios |
| `mute_stat` | `player_get_play_status` then parse the `status` field from JSON | Returns `"1"` when playing |
| `volume_get` | `player_get_context`, read `volume` | 0-100 |
| `volume_set N` | `player_set_volume {"volume":N}` | Includes a beep |
| `volume_up` / `volume_down` | Add/subtract `VOLUME_STEP` (8 on some models, 4 on others) | |
| `continuous_volume_set N` | `player_set_continuous_volume` | Used for a continuous volume slider |
| `tone URL` | `player_play_url {"url":...,"type":1}` | Play a single URL |

Note that `next` / `prev` also play a "click" sound via `qplayer play key_prev_next.opus` and
post an `mibrain aivs_track_post`; in automation you mostly want the quiet `iot_next` / `iot_prev` variants.

### `tts_play.sh` (path: `/usr/sbin/tts_play.sh`)

Converts a piece of text into a local wav and plays it with `miplayer`. This is what `Player.Speak(text)` uses in this project. Flow:

```
mphelper pause                     # 把当前歌暂停
ubus call mibrain text_to_speech   # 拿到 TTS 音频文件路径
miplayer -f <wav>                  # 直接 ALSA 播
[restore]                          # 原来是 Playing 的话再 mphelper play
```

**Gotchas** (also documented in the `pkg/music/player.go` comments):

- Blocks synchronously for 3-5 seconds (it only returns after the audio has finished playing)
- In the middle it calls `mphelper pause`, so PlayingMonitor reports the `Paused → Idle → Playing`
  wobble — this must absolutely not be treated as "the song finished"; the project uses a `suppressUntil` window to ignore that period
- Depends on the mibrain service; when `AbortXiaoAI` restarts `mico_aivs_lab`, it goes mute for 1-2s
- Supports `-l` for looping, `-k` to keep the audio file, `-d` to force deletion, `-n` to notify PNS

### `tts_play2.sh` (path: `/usr/sbin/tts_play2.sh`)

A thin wrapper over `tts_play.sh -n` — enables PNS event notification by default. Otherwise the behavior is identical.

---

## 2. Required Reading for Understanding the Device State Machine

### `wakeup.sh` (path: `/bin/wakeup.sh`)

The master dispatch script of the wakeup/voice pipeline, called back by `mico_aivs_lab` on various events. **Strongly
recommended to read in full** — it shows clearly which ubus calls XiaoAI actually makes in each state, which prompt sounds it plays,
and which LEDs it lights up.

Summary of the key cases:

| `$1` | What it does |
| --- | --- |
| `WuW` / `WuW_first` / `WuW_oneshot` | Wake word hit. `player_wakeup action:start` enters the wakeup buffering state — **in this state `player_play_url` does not play immediately; the URL is put into the PlayList and flushed only when `ready` arrives**. This rule is the core constraint behind the PlayURL implementation in `pkg/music/player.go`. |
| `WuW_uploading` | Packs the multi-channel audio (nuance/soundai/gmems/horizon/xiaomi) from 1-2s before and after the wake and hands it to `pns_upload_helper` for cloud model training |
| `ready` / `ready_delay` | Cloud NLP decision finished; `player_wakeup action:stop` leaves the wakeup buffering, and the URLs buffered just now actually start playing |
| `stop` | Wake unmatched/timed out, back to idle. Includes `shut_led 9` to turn off the LED ring |
| `bf` / `bf_end` | Beamforming angle visualization; controls LED 1 blinking toward the sound source direction |
| `think` / `speek` / `asrstart` / `asrend` | LED state machine: thinking / speaking / capturing audio / capture finished |
| `wifi_disconnect` / `mibrain_*` | Various error sounds (`/usr/share/sound/*.opus`) |
| `welcome` / `welcome_sync` | Boot welcome message |
| `command_timeout` | The "I didn't hear you clearly" prompt |

> To "completely suppress the cloud wake response" you would have to intercept the `wakeup.sh ready` branch —
> the project's `AbortXiaoAI()` takes the blunt approach of restarting `mico_aivs_lab`, which is simpler than patching `wakeup.sh`
> and does not require root for OTA.

---

## 3. Prompt Sounds / Small Tools That Play Sound Directly

### `notify.sh` (path: `/bin/notify.sh`)

Very thin: three system notification sounds:

```sh
notify.sh shutdown   # /usr/share/common_sound/shutdown.opus
notify.sh ble        # /usr/share/sound/ble.mp3
notify.sh setup      # /usr/share/sound/setupdone.mp3
```

Good for adding short "operation succeeded/failed" feedback in scripts.

### `easy_play` (path: `/bin/easy_play`)

```sh
easy_play <sound_file> [volume]
```

Plays directly through `aplay`. The optional second argument sets the volume (automatically restored when finished). This one **does not go
through the mediaplayer**, so it does not touch the PlayList and does not clash with the current song.

### `tplay` (path: `/bin/tplay`)

```sh
tplay <raw_pcm_file>     # 假定 16kHz mono S16_LE
```

The plainest raw PCM playback; it first calls `ubus call mediaplayer player_play_operation pause`
to yield the main sound card. For low-latency, purely local PCM.

---

## 4. System Helpers / Debugging

### `network_probe.sh` (path: `/usr/sbin/network_probe.sh`)

Triggered periodically by crond; writes the status to `/tmp/network_status`:

```
wireless=0;dns=0;internet=0
```

`0` means OK, `1` means bad. Logic:

1. `gateway_check` — ping the gateway + arping as a fallback
2. `dns_check` — nslookup against `www.mi.com / baidu.com / taobao.com / qq.com`
3. `internet_check` — ping the same few domains

The "wait for the network to be ready" part in `apps/client/boot.sh` follows exactly this idea.

### `getmac.sh` (path: `/bin/getmac.sh`)

```sh
getmac.sh           # WiFi MAC
getmac.sh sn        # 序列号
getmac.sh did       # MIoT did + key
getmac.sh miio_did  # 只要 did
getmac.sh miio_key  # 只要 key
getmac.sh mac_bt    # 蓝牙 MAC
```

In essence it chains together a bunch of `micocfg_*` binaries. Handy when you need to label the device / report data / locate it remotely.

### `reboot.sh` (path: `/usr/bin/reboot.sh`)

The standard graceful reboot sequence:

```
mphelper pause               # 暂停播放
easy_logcut                  # 滚动一次日志
touch /data/status/upload_log
qplayer play shutdown.opus   # 关机音
killall -USR2 udhcpc         # 主动释放 DHCP 租约（USR2 是 udhcpc 的 release 信号）
reboot
```

When you need to reboot the device, calling `ssh root@音箱 /usr/bin/reboot.sh` directly is a much better experience than a bare `reboot`.

### `silentboot.sh` (path: `/bin/silentboot.sh`)

Silent boot toggle; writes a u-boot environment variable + `/tmp/silent.flag`:

```sh
silentboot.sh set     # 下次启动不放欢迎语
silentboot.sh get     # 查询当前 flag (echo 0 或 1)
silentboot.sh clear   # 关闭
```

Handy during development when you reboot frequently and don't want to hear "XiaoAI is connected to WiFi" every time.

---

## 5. Complete List of `mediaplayer` ubus Methods

Extracted from the strings of the device's `/usr/bin/mediaplayer` binary; **there is no official documentation**, and the parameters were figured out by trial and by working backwards from the source. The commonly used ones:

| Method | Purpose |
| --- | --- |
| `player_play_url` | Play a single URL; `type:1` means interactive playback (most commonly used)|
| `player_play_album_playlist` | Push an entire album/playlist (cloud search results go through this) |
| `player_play_resource` | Play a given resource id |
| `player_play_music` | Play music directly (with metadata) |
| `player_play_index` | Jump to the Nth item in the current list |
| `player_play_operation` | `{action: play/pause/toggle/next/prev/channel, media: common/wakeup_local/...}` |
| `player_play_private_fm` | Personal radio |
| `player_play_alarm_reminder` | Alarm/reminder |
| `player_get_play_status` | Read `status` (1 = playing)|
| `player_get_context` | Read the full context, including `volume` |
| `player_get_latest_playlist` | Read the current PlayList |
| `player_set_volume` | `{volume: 0-100, beep: 0/1}` |
| `player_set_continuous_volume` | Volume slider |
| `player_set_loop` | Loop mode |
| `player_set_positon` | Seek position (note the spelling: `positon`, not `position` — a firmware typo)|
| `player_set_shutdown_timer` | Scheduled shutdown |
| `player_wakeup` | `{action: start/stop/multistart}` — wakeup buffering state control |
| `player_mode` | Playback mode |
| `player_reset` | **Flips the whole table**: clears mibrain_list / track_list / the internal state machine / clears the tts file / resets last_dialog_id. `ResetMediaPlayer()` in `pkg/music/player.go` uses this one |
| `player_aux` / `player_aux_operation` | External AUX input |
| `player_bt` / `player_airplay` / `player_dlna` / `player_usbaudio` | Various external sources |
| `player_miplay_cast` | Mi Home casting |

> `player_reset` is the key to troubleshooting the "the cloud PlayList takes over right after a song finishes" kind of problem —
> even if you killed the cloud NLP with `AbortXiaoAI`, the PlayList it had **already** pushed to the mediaplayer is still alive;
> you need an explicit reset to clear it out completely.

## 6. Quick Notes on the Most Common Commands

```sh
# 看当前播什么
ubus call mediaplayer player_get_play_status
ubus call mediaplayer player_get_context

# 强行停一切并清空云端残留 PlayList
ubus call mediaplayer player_reset

# 播本地 / HTTP URL
ubus call mediaplayer player_play_url '{"url":"http://10.0.0.1:8080/x.mp3","type":1}'

# 调音量
mphelper volume_set 30
mphelper volume_get

# 文字转语音
/usr/sbin/tts_play.sh '已连接'

# 杀掉小爱云端 NLP（项目里 AbortXiaoAI 走的就是这条）
/etc/init.d/mico_aivs_lab restart

# 系统提示音
notify.sh shutdown
qplayer play '{"play":"/usr/share/common_sound/welcome.opus"}'

# 看设备 SN / DID
getmac.sh sn
getmac.sh did
```
