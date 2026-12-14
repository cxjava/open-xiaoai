[简体中文](README.md) | **English** | [Русский](README_RU.md)

# lx-go

A standalone service, written in Go ([goja](https://github.com/dop251/goja) + `goja_nodejs`), that runs the custom music source scripts of [lx-music](https://github.com/lyswhut/lx-music-desktop) and exposes a set of "LX Sync Server"-style HTTP endpoints matching what [pkg/music](../music) expects.

## Core design: automatic loading of multiple music sources + automatic failover

Drop any number of lx-music custom music source scripts (`.js` files) into the [`js/`](./js) directory, and on startup it will:

1. Load every `.js` file **in filename-sorted order**; that order is the default source priority (the earlier a source is in the list, the sooner it gets tried).
2. Parse `@name` from the script's header comment to use as the source's name (both the `/*! ... */` and `/** ... */` comment styles are supported). If `@name` cannot be extracted, the filename is used as a fallback and a reminder is logged.
3. Run each script in its own goja runtime, independent of the others:
   - If one script fails to load (JS syntax error, an exception thrown during initialization, etc.), only that script itself is skipped, a `❌` line is logged, the remaining scripts load normally, and the service is not dragged down.
   - When two scripts resolve to the same `@name`, that counts as a conflict: only the one loaded first is kept, and later same-named ones are skipped with a log entry (to use the later one instead, change its `@name` or move the conflicting file out of the `js/` directory).
4. Clearly print in the startup log **which sources were loaded, which file each one uses, and which platforms/capabilities each source supports**, for example:

   ```
   ✅ [lx-go] 已加载音源: HYWmusic_beta_公益测试 (文件: HYWmusic_beta_公益测试.js)，支持平台: kg[musicUrl lyric pic], kw[musicUrl lyric pic], ...
   ✅ [lx-go] 已加载音源: 星海音乐源 (文件: xinghai-music-sourcev2.3.11.js)，支持平台: kg[musicUrl lyric pic], ...
   ✅ [lx-go] 已加载音源: 内置搜索源 (内置)，支持平台: kw[search], mg[search], wy[search]
   ```

5. **At request time, try sources one by one in priority order; if one errors out or finds no results, automatically switch to the next**, and the log states plainly "which source is currently in use" and "that it has switched to the next one":

   ```
   🔍 [music/search] 当前使用音源: HYWmusic_beta_公益测试，platform=wy keyword="稻香"
   ⚠️  [music/search] 音源 HYWmusic_beta_公益测试 未找到结果 (xxx)，自动切换下一个音源
   🔍 [music/search] 当前使用音源: 内置搜索源，platform=wy keyword="稻香"
   ✅ [music/search] 音源 内置搜索源 命中，platform=wy keyword="稻香"
   ```

   Only one source actually hits in a given request (the first one to return a result successfully); the request is not fired at all sources simultaneously.

6. Whether a source script supports a given capability (`search` / `musicUrl`) on a given platform is determined entirely by the `send(EVENT_NAMES.inited, { sources: {...} })` it reports at initialization time — this is read at runtime, not guessed from the script's code.

### Startup self-test: after loading, first probe with a real song; sources that fail the probe never make it into the source list

A script merely running (its `inited` event firing normally) does not mean it actually works — the third-party endpoints that many source scripts depend on may themselves already be dead. So after each script loads successfully, `lx-go` uses a fixed test case (the 周杰伦 song 稻香) to **send one real network request** verifying that it actually works:

- Prefer the `search` self-test: for whichever platform's `search` the script declares support, search that platform for "稻香"; the check passes only if results come back.
- If the script does not support `search` at all (currently true of most third-party source scripts, which only implement `musicUrl`), fall back to calling `musicUrl` once with a known-good NetEase Cloud song ID (稻香 by 周杰伦); it passes only if a direct link is obtained.
- Scripts that support neither (e.g. lyrics/cover art only) cannot be verified with this test case and are simply admitted as-is.

**Sources that fail the self-test are not added to the source list**, and the error reason is printed clearly, making it easy to judge whether the problem is the script itself or the upstream API it depends on. Measured log output (the real scripts currently in the `js/` directory + 1 built-in search source, where lx-玉宁熙 was filtered out by the self-test because the upstream API returned "ID does not exist" for the test song):

```
🧪 [lx-go] 正在自检音源: HYWmusic_beta_公益测试 (文件: HYWmusic_beta_公益测试.js)，测试用例: 稻香/周杰伦 ...
✅ [lx-go] HYWmusic_beta_公益测试: 自检通过: musicUrl(wy, 稻香) 返回了有效直链
✅ [lx-go] 已加载音源: HYWmusic_beta_公益测试 (文件: HYWmusic_beta_公益测试.js)，支持平台: ...

🧪 [lx-go] 正在自检音源: lx-玉宁熙-Pro (文件: lx-玉宁熙V1.2.2.js)，测试用例: 稻香/周杰伦 ...
❌ [lx-go] 自检失败: musicUrl(wy, 稻香) 报错: JS Promise 被拒绝: Error: 网易云歌曲ID不存在，未加入音源列表: lx-玉宁熙-Pro (文件: lx-玉宁熙V1.2.2.js)，请检查该脚本或其上游接口是否可用

🧪 [lx-go] 正在自检音源: 星海音乐源 (文件: xinghai-music-sourcev2.3.11.js)，测试用例: 稻香/周杰伦 ...
✅ [lx-go] 星海音乐源: 自检通过: musicUrl(wy, 稻香) 返回了有效直链

✅ [lx-go] 已加载音源: 内置搜索源 (内置)，自检通过: search(wy, "稻香") 有返回结果，支持平台: kw[search], mg[search], wy[search]
```

As you can see, the "lx-玉宁熙-Pro" script itself threw no syntax errors, but the upstream API it requests returned "NetEase Cloud song ID does not exist" for this test song; the self-test ruled it unusable outright and did not add it to the final source list — exactly the situation the self-test is meant to guard against (a script that runs but does not actually work).

If you do not want a real network request on every startup (e.g. offline development/CI), you can skip the self-test by setting an environment variable:

```bash
LX_GO_SKIP_SELFTEST=1 go run ./cmd/lxgo-server
```

### Native search

Real lx-music third-party source scripts almost all implement only `musicUrl`, with searching done by the client itself. `lx-go` therefore calls each platform's official search APIs (`wy`/`tx`/`kw`/`kg`/`mg`) directly from the Go side, depending neither on the scripts nor on third-party aggregator sites.

Search priority: **native search > the script's own `search`**. Only when native search fails (network issues/API changes) does it fall back to the script's `search`. Scripts are only responsible for `musicUrl`.

## HTTP API

### `GET /api/music/search`

Music search, supporting `kw`, `kg`, `tx`, `wy`, `mg` (depending on which of the currently loaded source scripts declared the `search` capability).

| Parameter | Required | Description |
| --- | --- | --- |
| `name` | Yes (or use `q`) | Search keyword |
| `source` | Yes | Platform code: `wy`/`tx`/`kw`/`kg`/`mg` |
| `limit` | No | Number of results to return; by default the script decides for itself (usually 20) |

The response is a bare array (not wrapped in a `{list:[...]}` layer); each item looks like:

```json
[
  {
    "name": "稻香",
    "singer": "周杰伦",
    "albumName": "魔杰座",
    "id": "3357698666",
    "source": "wy",
    "interval": "03:43",
    "meta": { "wy": { "id": "3357698666" } }
  }
]
```

`404` is returned when no loaded source has declared the `search` capability for that `source`; `500` is returned when every source that supports it failed to search / found no results.

### `POST /api/music/url`

Fetch a direct music playback link, supporting `kw`, `kg`, `tx`, `wy`, `mg`.

Request body:

```json
{
  "songInfo": { "id": "3357698666", "name": "稻香", "singer": "周杰伦", "source": "wy" },
  "quality": "320k"
}
```

`songInfo` is passed through verbatim to the source script (usually one of the items returned by `GET /api/music/search`); `songInfo.source` decides which platform to resolve against; it can also be specified via the `?source=` query parameter.

Response:

```json
{ "url": "https://.../xxx.mp3", "type": "320k" }
```

If one source fails to resolve, the next one is tried automatically; `500` is returned when all of them fail.

#### Header: `x-req-id` (optional, pairs with SSE progress tracking)

Send `x-req-id: <any unique string>` with the request, and during resolution you can subscribe in real time via `GET /api/music/progress?reqId=<the same value>` to "which source is currently being tried, and whether it succeeded or failed". The two requests are sent concurrently (one `POST /api/music/url`, one `GET .../progress`), and `reqId` is the unique token that ties them together.

### `GET /api/music/progress?reqId=xxx`

An SSE (`text/event-stream`) endpoint for subscribing to the resolution progress of the `POST /api/music/url` request with the same `reqId`. Each event looks like:

```
data: {"stage":"trying","source":"星海音乐源","platform":"wy","message":"正在尝试音源 星海音乐源","done":false}

data: {"stage":"failed","source":"星海音乐源","platform":"wy","message":"xxx","done":false}

data: {"stage":"success","source":"内置搜索源","platform":"wy","message":"https://.../xxx.mp3","done":true}
```

`stage` values: `trying` (currently trying a source) / `failed` (that source failed, about to switch to the next) / `success` (resolution succeeded, with the final direct link attached) / `error` (all sources failed). `done: true` means this is the last event and the connection will then be closed. If no event arrives within 60 seconds, the connection is also disconnected automatically.

### `GET /api/music/download`

Proxy-download of a music file, with automatic ID3 tag injection.

| Parameter | Required | Description |
| --- | --- | --- |
| `url` | Yes | The direct link returned by `POST /api/music/url` |
| `filename` | No | Name of the saved file; guessed from `url` by default |
| `tag` | No | `1` (default) injects ID3 tags; `0` forwards as-is without processing |
| `name` | No | Written into the ID3 title |
| `singer` | No | Written into the ID3 artist |
| `album` | No | Written into the ID3 album |
| `pic` | No | Cover image URL; it is downloaded and embedded into the file as the ID3 cover (`APIC`) |

The response is a binary stream of the audio file (`Content-Disposition: attachment`). A tag injection failure (e.g. the cover download failing) does not fail the whole download; it degrades to continuing without that tag.

### `GET /api/music/switch-source`

Manually switch the "default search source" to the next one (cycling through the priority order of the loaded sources), printing in the response and in the logs which source was in use before and which one after the switch.

Every `GET /api/music/search` request moves the current default search source to the front of the fallback order so it is tried first (if it does not support the platform of that request, it is left untouched and the original order stands). This endpoint exists to manually intervene in "which search source gets priority" — for example, if the default source has been failing/being rate-limited a lot lately, you can call this endpoint to switch to the next one.

Response:

```json
{ "previous": "内置搜索源", "current": "其他搜索源", "pool": ["内置搜索源", "其他搜索源"] }
```

`pool` is the list of all sources that currently support `search` (in priority order). If no source supports `search`, `404` is returned.

> Early on, only the built-in search source supported `search`, so the pool had a single member; later, after the two scripts "溯音音源" and "非常刀" — which support `search` themselves — were added to the `js/` directory, the pool gained multiple members, and this endpoint started genuinely switching between several search sources. Which sources are in the pool is determined by the actual startup log output and the actual output of `GET /sources`.

## `/health` and `/sources`

For diagnostics: `/health` returns which sources are currently loaded; `/sources` returns the full `inited.sources` metadata reported by each source (platform names, the list of supported actions).

## How to test after startup: the full workflow of searching 稻香

```bash
go run ./cmd/lxgo-server
# 看到类似下面的日志说明启动成功（自检通过的音源才会出现在这里）：
#   ✅ [lx-go] 已加载音源: HYWmusic_beta_公益测试 ...
#   已加载 N 个音源，server started at :8080  （N 取决于 js/ 目录下有多少脚本自检通过）
```

**1. Search for "稻香"** (`source=wy` means searching the NetEase Cloud Music platform):

```bash
curl 'http://127.0.0.1:8080/api/music/search?name=稻香&source=wy'
```

Returns a bare array; under normal circumstances the first entry looks roughly like this:

```json
[
  {
    "name": "稻香",
    "singer": "周杰伦-/Montagem",
    "albumName": "青花瓷",
    "id": 3357698666,
    "source": "wy",
    "interval": "65:48",
    "meta": { "picture": "http://...", "wy": { "id": 3357698666 } }
  }
]
```

**2. Take the `id`/`name`/`singer` from the search results and fetch the playback direct link**:

```bash
curl -X POST 'http://127.0.0.1:8080/api/music/url' \
  -H 'Content-Type: application/json' \
  -d '{"songInfo":{"id":"3357698666","name":"稻香","singer":"周杰伦","source":"wy"},"quality":"320k"}'
```

Returns:

```json
{ "url": "https://.../xxx.mp3", "type": "320k" }
```

**3. (Optional) pass an `x-req-id`, and in a second terminal subscribe to the resolution progress**:

```bash
# 终端 A：先订阅（会一直挂着直到收到 done:true 的事件或者超时）
curl -N 'http://127.0.0.1:8080/api/music/progress?reqId=test-1'

# 终端 B：发起取直链请求，带上同一个 reqId
curl -X POST 'http://127.0.0.1:8080/api/music/url' \
  -H 'Content-Type: application/json' \
  -H 'x-req-id: test-1' \
  -d '{"songInfo":{"id":"3357698666","name":"稻香","singer":"周杰伦","source":"wy"},"quality":"320k"}'
```

Terminal A will see something like this in real time:

```
data: {"stage":"trying","source":"HYWmusic_beta_公益测试","platform":"wy","message":"正在尝试音源 HYWmusic_beta_公益测试","done":false}

data: {"stage":"success","source":"HYWmusic_beta_公益测试","platform":"wy","message":"https://.../xxx.mp3","done":true}
```

**4. Download the file using the direct link from step 2 (tagging it with ID3 along the way)**:

```bash
curl -o 稻香.mp3 'http://127.0.0.1:8080/api/music/download?url=<第2步返回的url，需要做URL编码>&name=稻香&singer=周杰伦&album=魔杰座'
```

**5. Manually switch the default search source**:

```bash
curl 'http://127.0.0.1:8080/api/music/switch-source'
# {"previous":"内置搜索源","current":"内置搜索源","pool":["内置搜索源"]}
```

**6. See which sources are currently loaded and what each one supports**:

```bash
curl 'http://127.0.0.1:8080/health'
curl 'http://127.0.0.1:8080/sources'
```

## Integrating with [pkg/music](../music)

`pkg/lx-go` can either run as a standalone service (see "How to test after startup" above) or be imported directly into another process as a Go library — `pkg/music` uses the latter approach, so you do not need to manually start a separate `lx-go` process/port.

### Embedded mode (recommended): no need to start a process manually

As long as `pkg/music` turns on `music.lx.embedded: true` in its config, it calls this package directly inside its own process (`import "github.com/cxjava/open-xiaoai/pkg/lx-go"`): loading the `js/` directory, running the self-test, and searching/fetching direct links are all in-process function calls — no HTTP, no ports, no loopback networking:

```yaml
music:
  lx:
    enabled: true
    embedded: true
    embedded_js_dir: "../lx-go/js"   # 相对/绝对路径都行，指向你的音源脚本（可以多个）目录
    download: true
    source: "wy"
    quality: "128k"
```

How exactly it is wired in:

- `pkg/music/go.mod` pulls this package in as a local module dependency via `replace github.com/cxjava/open-xiaoai/pkg/lx-go => ../lx-go`.
- The `EmbeddedLX` type in `pkg/music/lx_embedded.go` wraps a layer of `lxgo.LoadSources` + `Registry.Search`/`Registry.ResolveURL` and implements exactly the same `Resolve`/`Download` interface as `LXClient` (the HTTP variant); the two are interchangeable as far as `pkg/music` is concerned.
- `Module.New()` chooses automatically based on `cfg.LX.Embedded`: if `true`, it uses `EmbeddedLX` (this file); otherwise it falls back to `LXClient` (HTTP over `base_url`, see "Standalone service mode" below).

This wiring has also been verified in practice: `EmbeddedLX.Resolve()`/`Download()` were called directly inside the `pkg/music` process (without going through any HTTP/ports), and the complete flow ran through — loading 6 source scripts, self-testing, searching "周杰伦 稻香", fetching the direct link, and downloading to a local file — with the downloaded file being a real, playable mp3.

The two methods `Registry.Search`/`Registry.ResolveURL` exist precisely for this "import directly as a library" scenario: they use the same priority-based fallback logic as the `GET /api/music/search`/`POST /api/music/url` HTTP handlers, only without the HTTP layer's response caching and SSE progress streaming — if what you are integrating is not `pkg/music` but some other Go program, you can copy the approach taken in `lx_embedded.go` directly.

### Standalone service mode: run a separate process, talk over HTTP

If you do not want `pkg/music` to depend on this Go package directly (e.g. the two sides need to run on different machines, or what you are integrating is not a Go program), you can do it the old way: start a separate `lx-go` process, and have `pkg/music` talk to it over HTTP via `base_url`:

```bash
cd pkg/lx-go && go run ./cmd/lxgo-server   # 默认监听 :8080
```

```yaml
music:
  lx:
    enabled: true
    base_url: "http://127.0.0.1:8080"   # lx-go 默认监听 8080
    source: "wy"
    quality: "128k"
    download: true          # 可选：是否代理下载到本地再播放
    # username/password/user_token/frontend_auth 都不用填——
    # lx-go 本身不做鉴权，留空的话 pkg/music 也不会去调用 /api/user/login
```

`LXClient` in `pkg/music` (`pkg/music/lx.go`) was written against this exact protocol (`GET /api/music/search`, `POST /api/music/url`, `GET /api/music/download`); the two sides' interfaces already line up, so integrating in this mode requires no Go code changes. This path has also been verified in practice: search "周杰伦 稻香" → fetch the direct link → proxy-download to a local file; the whole flow went through in one pass, and the downloaded file was a real, playable mp3 (7MB+).

#### Does the port need to be changed?

No need to change it specially. `lx-go` listens on `:8080` by default, while `pkg/music`'s own file server listens on `18080` by default (see `HTTPConfig.Port` in `pkg/music/config.go`); the two ports do not conflict in the first place, so the defaults work as-is. If 8080 is already taken by something else in your environment, just add `-addr :其他端口` at startup (`go run ./cmd/lxgo-server -addr :9090`) and change `base_url` in the `pkg/music` config accordingly.

(This port note applies only to "standalone service mode"; the recommended "embedded mode" above involves no ports at all.)

### A pitfall found during integration testing, fixed along the way

Real load testing revealed that the NetEase Cloud CDN direct links resolved by free source scripts can have a very short actual validity window (in testing, within a minute or two the server would reject them with `auth failed - expired url`). Meanwhile, `lx-go` used to cache `/api/music/url` responses for 10 minutes (this cache is only hit in standalone service mode), which meant that if `pkg/music` sat a few minutes between searching/fetching the direct link and actually downloading/playing, it would use a direct link that had long expired, and the download would fail outright.

The cache time has been changed from 10 minutes to 20 seconds (`urlCacheTTL` in `pkg/lx-go/api.go`); it now serves only to deduplicate the case of "the same song requested several times within a short window" and no longer reuses direct links over long stretches. **Conclusion**: this is a normal property of the free public source APIs themselves (short-lived links), not a protocol compatibility problem in `lx-go` or `pkg/music`; `pkg/music`'s calling pattern — "fetch the direct link right after searching, download/play right after getting the link" — is inherently immediate and is unaffected. Embedded mode does not pass through this cache at all and is naturally unaffected.

## Sandbox environment provided to source scripts

To stay as compatible as possible with real, unmodified lx-music custom source scripts (including obfuscated ones), each script at runtime has access to:

- `globalThis.lx.request/send/on/EVENT_NAMES/env/version/currentScriptInfo/utils` (the standard interfaces of the `lx-music` custom source protocol)
- Global `Buffer` and `console` (provided via `goja_nodejs`, behavior aligned with Node)
- `lx.utils.buffer.from/bufToString` (utf-8/hex/base64 encoding/decoding)
- `lx.utils.crypto.md5/aesEncrypt/aesDecrypt` (needed by some sources when resolving encrypted NetEase Cloud endpoints such as `eapi`)

## Robustness / known issues

Because what runs here is third-party code written by others, of uneven quality (quite a few scripts swallow exceptions wholesale with `catch (e) {}` and reject with strings instead of `Error` objects), the hardening that has been done, and the trade-offs not yet addressed and deliberately left as they are, are documented here separately for future audits.

**Fixed:**

- **Unsafe type assertion in `formatJSValue` (could once panic and crash the process)**: when a script used `Promise.reject('一个字符串')` instead of `reject(new Error(...))`, the old `exported.(map[string]any)["message"]` would panic outright because the single-value type assertion failed; and since this happened on the event loop's dedicated goroutine, without a recover the entire process went down. It has been changed to a safe `, ok` assertion; see the regression test in `panic_safety_test.go` (before the fix, this test really did make `go test` crash and exit, not the ordinary FAIL of a failed assertion).
- **The same class of problem with `u.(string)` in `request()`**: a malformed call like `request({url: 123}, ...)` where the `url` field is not a string used to panic directly; it now degrades safely to an ordinary "URL is empty" error.
- **Global panic backstop**: all `loop.RunOnLoop` callbacks in the event loop (`runOnLoopSafe`) and all HTTP handlers (`recoverMiddleware`) are wrapped in recover; any unexpected panic on the JS side or inside goja now only fails "that one request", without affecting other requests being processed, let alone crashing the whole process.
- **Upstream response body size limit**: `request()` reads the upstream response body through an `io.LimitReader` (10MB cap), so a hijacked/spoofed domain returning a huge body can no longer blow out memory.
- **Requests genuinely follow timeout/cancellation**: under the hood `request()` now uses `http.NewRequestWithContext` bound to a `context.WithTimeout`; after the timeout the connection is interrupted immediately, so there are no dangling requests where "the Go side has already stopped waiting for the result, but the socket keeps dumbly waiting for its own Timeout before disconnecting".
- **Background cache cleanup**: the response caches of `/api/music/search` and `/api/music/url` previously only evicted expired entries incidentally when "the same key was queried again on a hit"; keys never revisited would sit in memory unreleased forever. Now a background goroutine (`cacheSweepInterval`, once a minute) periodically cleans up expired entries.
- **Graceful shutdown in standalone service mode (`cmd/lxgo-server`)**: previously `http.ListenAndServe` blocked forever, the outer `defer registry.Close()` never got a chance to run, and when the process was killed, the goja event loops of the individual source scripts were never properly stopped. It now listens for `SIGINT`/`SIGTERM`; upon receiving a signal, `http.Server.Shutdown()` and all the `defer`s run to completion normally.
- **`writeJSON` encode errors are no longer silently swallowed**: they are logged, making it easier to debug problems like "the client received truncated JSON".

**Deliberately left unfixed (engineering trade-offs, not oversights):**

- **No authentication/rate limiting on the endpoints**: `/api/music/*`, `/health`, and `/sources` currently run completely bare. This is designed around the usage scenario of "embedded in the `pkg/music` process, or deployed on your own intranet/loopback address" — embedded mode (the recommended usage, see "Integrating with pkg/music" below) does not even go through the network at all. If you are going to expose `cmd/lxgo-server` on its own to the public internet/an untrusted network, put nginx/Caddy in front of it yourself for IP allowlisting or rate limiting, or open an issue and we will add it.
- **A single source script is still single-threaded internally (one goja Runtime paired with one eventloop)**: goja's `Runtime` itself is not concurrency-safe, and this limitation cannot be bypassed. That said, under the current multi-source design every script is an independent `Engine`/`eventloop`, so different sources are naturally parallel and one stuck source does not slow the others — already much better than the earliest design of "a single engine, all platforms queuing in one eventloop". To really add throughput beyond that, the idea would be a "multi-instance pool + round-robin" even for a single script; not done for now.
- **`Registry.Search`/`ResolveURL` call `Engine.Call` with `context.WithTimeout(r.Context(), sourceRequestTime)` without a hard-wired guarantee that "if the outer HTTP request has disconnected, the current JS execution is cancelled immediately"**: the network requests inside `request()` are already bound to their own timeout context (see "Fixed" above), but if the caller disconnects while the JS script is in the middle of executing (not waiting on network IO, but running synchronous logic), that JS computation is not forcibly interrupted — goja itself does not support interrupting running synchronous code from the outside. The practical impact is small: the time-consuming parts of source scripts are almost all waiting on network IO (already protected by timeouts), and pure computation is fast.

## Development / testing

```bash
go test ./...
```

`api_test.go` / `engine_test.go` / `registry_test.go` / `switch_source_test.go` / `panic_safety_test.go` are all purely local tests with no network dependency. If you want to exercise the real source scripts placed in the `js/` directory (including the real network behavior of the startup self-test), you can write a temporary test yourself that calls `LoadSources("./js")` directly and just watch the log output; when you do not want to actually send network requests, set `LX_GO_SKIP_SELFTEST=1` to skip the startup self-test.
