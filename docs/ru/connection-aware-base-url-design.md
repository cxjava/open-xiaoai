[简体中文](../connection-aware-base-url-design.md) | [English](../en/connection-aware-base-url-design.md) | **Русский**

# Дизайн-документ: base_url с учётом подключения

> Колонка XiaoAI может быть подключена через локальную сеть или увезена домой и подключена через Tailscale; URL воспроизведения музыки должен возвращать соответствующий адрес в зависимости от того, как подключён клиент.

---

## 1. Почему OnConnectionHost «как будто ничего не делает»?

**В apps/gemini / apps/chat уже интегрирован pkg/music**. При `music.enabled: true` в `startServer` передаётся не nil колбэк `OnConnectionHost`, который вызывается при каждом установлении соединения:

```go
onConnectionHost := func(host string) {
    if musicModule != nil {
        musicModule.SetBaseURLForConnection(host)
    }
}
startServer(ctx, cfg, onConnectionHost)
```

В этом случае при каждом установлении соединения host извлекается из `r.Host` и вызывается `musicModule.SetBaseURLForConnection(host)`, благодаря чему URL музыки автоматически выбирают host в зависимости от способа подключения (LAN / Tailscale).

**Итог**: при `music.enabled: true` колбэк устанавливает base_url для музыки; если музыка не включена, `musicModule` внутри колбэка равен nil и вызов не имеет побочных эффектов.

---

## 2. Требования

| Сценарий | Расположение колонки | Подключение | URL музыки должен использовать |
|------|----------|----------|-----------------|
| Дома | Локальная сеть | ws://192.168.1.100:4399 | http://192.168.1.100:18080 |
| Дома в другом городе | Удалённо | ws://100.64.0.1:4399 (Tailscale) | http://100.64.0.1:18080 |

**Суть**: Server должен знать «как клиент подключился», чтобы возвращать URL музыкальных файлов, доступные клиенту.

---

## 3. Ключевой вывод

**Достаточно использовать заголовок `Host` HTTP-запроса; определять диапазоны IP не нужно.**

- Клиент подключается к `ws://192.168.1.100:4399` → `r.Host = "192.168.1.100:4399"`
- Клиент подключается к `ws://100.64.0.1:4399` → `r.Host = "100.64.0.1:4399"`
- Клиент подключается к `ws://my-server:4399` (Tailscale MagicDNS) → `r.Host = "my-server:4399"`

По какому бы адресу клиент ни подключился, тот же host используется для построения URL музыки, поэтому клиент гарантированно сможет его загрузить.

---

## 4. Изменения в архитектуре

### 4.1 Поток данных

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

### 4.2 Точки изменений

| Компонент | Изменение |
|------|------|
| **pkg/music** | Добавлен `SetBaseURLForConnection(host string)`, устанавливающий base_url динамически для каждого подключения |
| **apps/gemini / apps/chat** | В `handleConnection` передаётся `r`; в `initConnection` base_url вычисляется по `r.Host` и устанавливается |
| **apps/client** | Поддержка подключения к нескольким адресам: сначала LAN, при неудаче — Tailscale |

---

## 5. Детальный дизайн

### 5.1 pkg/music

**Новый API**:

```go
// SetBaseURLForConnection 按当前连接设置 base_url，用于返回客户端可访问的音乐 URL
// host 为客户端连接时使用的 host（来自 r.Host），如 "192.168.1.100" 或 "my-server"
// 端口使用 music.http.port
func (m *Module) SetBaseURLForConnection(host string)
```

**Логика**:

- Если `host` не содержит порт, `http://host:port` собирается с использованием `music.http.port`
- Вызывается при установлении соединения; при разрыве соединения — на выбор: сохранить последнее значение или вернуть значение по умолчанию (конфигурация / автоопределение)

**FileServer**:

- `SetBaseURL` уже существует и может использоваться напрямую
- `SetBaseURLForConnection` внутри вызывает `fileSrv.SetBaseURL("http://" + host + ":port")`

### 5.2 apps/gemini / apps/chat

**Сигнатура handleConnection**:

```go
// 原
func handleConnection(conn *websocket.Conn, addr string, cfg *AppConfig)

// 改：增加 r *http.Request，用于取 r.Host
func handleConnection(conn *websocket.Conn, r *http.Request, cfg *AppConfig)
```

**В initConnection**:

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

**Место вызова**:

```go
handleConnection(conn, r, cfg)  // 传入 r 而非 r.RemoteAddr
```

### 5.3 apps/client

**Цель**: поддержать автоматическое переключение по схеме «сначала LAN, затем Tailscale».

**Конфигурация**:

```go
// 支持多地址，按顺序尝试
// 例如: ./client ws://192.168.1.100:4399 ws://my-server:4399
// 或配置文件: server_urls: ["ws://192.168.1.100:4399", "ws://my-server:4399"]
```

**Логика подключения**:

```
for each url in server_urls:
    try connect(url)
    if success: break, use this connection
    else: try next
```

**Рекомендуемое использование**:

1. **Tailscale MagicDNS**: настраивается только `ws://my-server:4399`; и дома, и вне дома трафик идёт через Tailscale с автоматическим выбором маршрута
2. **Несколько адресов**: `ws://192.168.1.100:4399 ws://my-server:4399` — дома предпочтителен LAN, вне дома используется Tailscale

---

## 6. Рекомендации по использованию Tailscale

### 6.1 На стороне сервера

- Установить Tailscale
- Получить Tailscale IP (например 100.64.0.1)
- Опционально: настроить MagicDNS, например `my-server`

### 6.2 Колонка XiaoAI

- Установить Tailscale (если поддерживается)
- Присоединиться к тому же Tailnet
- Адреса подключения:
  - Дома: `ws://192.168.1.100:4399` или `ws://my-server:4399`
  - Дома в другом городе: `ws://my-server:4399` (MagicDNS разрешается в Tailscale IP)

### 6.3 Порты

- WebSocket: 4399
- HTTP для музыки: 18080

Порт 18080 необходимо разрешить в Tailscale ACL или файрволе, иначе музыкальные файлы не будут загружаться удалённо.

---

## 7. Порядок реализации

| Этап | Содержание |
|------|------|
| 1 | pkg/music: `SetBaseURLForConnection(host string)` ✅ |
| 2 | apps/gemini / apps/chat: передать `r`, установить base_url в initConnection ✅ |
| 3 | apps/client: поддержка перебора нескольких server URL по порядку ✅ |

## 8. При интеграции music

Когда apps/gemini или apps/chat интегрирует pkg/music, достаточно передать колбэк в main:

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

## 9. Пограничные случаи

| Случай | Обработка |
|------|------|
| `r.Host` пуст | SetBaseURLForConnection не вызывается; используется base_url по умолчанию |
| Новое подключение после разрыва | `r.Host` нового подключения перезаписывает base_url |
| Модуль music отсутствует | SetBaseURLForConnection не вызывается |
| IPv6 | `net.SplitHostPort` поддерживает форматы вида `[::1]:4399` |
