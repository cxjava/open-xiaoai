[简体中文](../connection-aware-base-url-design.md) | **English** | [Русский](../ru/connection-aware-base-url-design.md)

# Connection-Aware base_url Design

> The XiaoAI speaker can be connected over the local network, or taken back home and connected via Tailscale; the music playback URL must return the matching address depending on how the client is connected.

---

## 1. Why Does OnConnectionHost "Seem to Do Nothing"?

**apps/gemini / apps/chat already integrate pkg/music**. When `music.enabled: true`, `startServer` is passed a non-nil `OnConnectionHost` callback, which is invoked every time a connection is established:

```go
onConnectionHost := func(host string) {
    if musicModule != nil {
        musicModule.SetBaseURLForConnection(host)
    }
}
startServer(ctx, cfg, onConnectionHost)
```

At that point, every time a connection is established, the host is extracted from `r.Host` and `musicModule.SetBaseURLForConnection(host)` is called, so music URLs automatically pick the host based on the connection type (LAN / Tailscale).

**Summary**: when `music.enabled: true`, the callback sets the music base_url; when music is not enabled, `musicModule` is nil inside the callback and the call has no side effects.

---

## 2. Requirements

| Scenario | Speaker location | Connection | Music URL must use |
|------|----------|----------|-----------------|
| At home | LAN | ws://192.168.1.100:4399 | http://192.168.1.100:18080 |
| Back home (remote) | Different network | ws://100.64.0.1:4399 (Tailscale) | http://100.64.0.1:18080 |

**Core**: the Server must know "how the client connected" in order to return music file URLs that the client can access.

---

## 3. Key Conclusion

**Just use the `Host` header of the HTTP request; there is no need to detect IP ranges.**

- The client connects to `ws://192.168.1.100:4399` → `r.Host = "192.168.1.100:4399"`
- The client connects to `ws://100.64.0.1:4399` → `r.Host = "100.64.0.1:4399"`
- The client connects to `ws://my-server:4399` (Tailscale MagicDNS) → `r.Host = "my-server:4399"`

Whichever address the client used to connect, that same host is used to build the music URL, so the client can definitely access it.

---

## 4. Architecture Changes

### 4.1 Data Flow

```
客户端连接 ws://<HOST>:4399
    ↓
Server 收到 HTTP 请求，r.Host = "<HOST>:4399"
    ↓
提取 host，base_url = "http://<HOST>:18080"
    ↓
initConnection 时设置到 music 模块
    ↓
CreateFileURL 使用该 base_url 生成 URL
    ↓
客户端用该 URL 拉取音频文件
```

### 4.2 Changes

| Component | Change |
|------|------|
| **pkg/music** | Added `SetBaseURLForConnection(host string)`, which sets base_url dynamically per connection |
| **apps/gemini / apps/chat** | `handleConnection` receives `r`; in `initConnection`, base_url is computed from `r.Host` and set |
| **apps/client** | Support connecting to multiple addresses: try LAN first, then Tailscale on failure |

---

## 5. Detailed Design

### 5.1 pkg/music

**New API**:

```go
// SetBaseURLForConnection 按当前连接设置 base_url，用于返回客户端可访问的音乐 URL
// host 为客户端连接时使用的 host（来自 r.Host），如 "192.168.1.100" 或 "my-server"
// 端口使用 music.http.port
func (m *Module) SetBaseURLForConnection(host string)
```

**Logic**:

- If `host` does not contain a port, `http://host:port` is built using `music.http.port`
- Called when a connection is established; on disconnect it is optional: either keep the last value, or restore the default (config / auto-detection)

**FileServer**:

- `SetBaseURL` already exists and can be reused directly
- `SetBaseURLForConnection` internally calls `fileSrv.SetBaseURL("http://" + host + ":port")`

### 5.2 apps/gemini / apps/chat

**handleConnection signature**:

```go
// 原
func handleConnection(conn *websocket.Conn, addr string, cfg *AppConfig)

// 改：增加 r *http.Request，用于取 r.Host
func handleConnection(conn *websocket.Conn, r *http.Request, cfg *AppConfig)
```

**In initConnection**:

```go
func initConnection(conn *websocket.Conn, r *http.Request, cfg *AppConfig) {
    // 从 r.Host 提取 host（不含端口）
    host, _, err := net.SplitHostPort(r.Host)
    if err != nil {
        host = r.Host // 无端口时
    }
    if host != "" && musicModule != nil {
        musicModule.SetBaseURLForConnection(host)
    }
    // ... 其余不变
}
```

**Call site**:

```go
handleConnection(conn, r, cfg)  // 传入 r 而非 r.RemoteAddr
```

### 5.3 apps/client

**Goal**: support automatic switching of "LAN first, then Tailscale".

**Configuration**:

```go
// 支持多地址，按顺序尝试
// 例如: ./client ws://192.168.1.100:4399 ws://my-server:4399
// 或配置文件: server_urls: ["ws://192.168.1.100:4399", "ws://my-server:4399"]
```

**Connection logic**:

```
for each url in server_urls:
    try connect(url)
    if success: break, use this connection
    else: try next
```

**Recommended usage**:

1. **Tailscale MagicDNS**: configure only `ws://my-server:4399`; traffic goes via Tailscale both at home and away, with automatic route selection
2. **Multiple addresses**: `ws://192.168.1.100:4399 ws://my-server:4399` — at home LAN is preferred, away Tailscale is used

---

## 6. Tailscale Usage Recommendations

### 6.1 Server Side

- Install Tailscale
- Get the Tailscale IP (e.g. 100.64.0.1)
- Optional: configure MagicDNS, e.g. `my-server`

### 6.2 XiaoAI Speaker

- Install Tailscale (if supported)
- Join the same Tailnet
- Connection addresses:
  - At home: `ws://192.168.1.100:4399` or `ws://my-server:4399`
  - Back home: `ws://my-server:4399` (MagicDNS resolves to the Tailscale IP)

### 6.3 Ports

- WebSocket: 4399
- Music HTTP: 18080

Port 18080 must be allowed in the Tailscale ACL or firewall; otherwise music files cannot be fetched remotely.

---

## 7. Implementation Order

| Phase | Content |
|------|------|
| 1 | pkg/music: `SetBaseURLForConnection(host string)` ✅ |
| 2 | apps/gemini / apps/chat: pass in `r`, set base_url in initConnection ✅ |
| 3 | apps/client: support trying multiple server URLs in order ✅ |

## 8. When Integrating music

When apps/gemini or apps/chat integrates pkg/music, simply pass the callback in main:

```go
// apps/gemini main.go
var musicModule *music.Module
if cfg.Music.Enabled {
    musicModule = music.New(&cfg.Music)
    musicModule.Start(ctx)
    defer musicModule.Stop()
}

onConnectionHost := func(host string) {
    if musicModule != nil {
        musicModule.SetBaseURLForConnection(host)
    }
}
startServer(ctx, cfg, onConnectionHost)
```

---

## 9. Edge Cases

| Case | Handling |
|------|------|
| `r.Host` is empty | SetBaseURLForConnection is not called; the default base_url is kept |
| A new connection after disconnect | The new connection's `r.Host` overwrites base_url |
| No music module | SetBaseURLForConnection is not called |
| IPv6 | `net.SplitHostPort` supports formats like `[::1]:4399` |
