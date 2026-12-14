[简体中文](../music-go-design.md) | [English](../en/music-go-design.md) | **Русский**

# Дизайн-документ модуля pkg/music

> ⚠️ Данный документ — эскиз дизайна (исторический документ); детали реализации могут отличаться от текущего кода. Конфигурацию, значения по умолчанию, ключевые фразы и семантику поведения сверяйте с [`pkg/music/README.md`](../../pkg/music/README_RU.md).
>
> Переиспользуемый модуль локального воспроизведения музыки; в настоящее время интегрируется в основном в apps/chat. Реализация на чистом Go без зависимости от ffmpeg; автоматическое переключение треков реализовано через прослушивание событий `playing`, отправляемых клиентом.

---

## Краткое описание дизайна

| Пункт | Решение |
|------|------|
| Путь пакета | `pkg/music` |
| Конфигурация | `music.enabled` + `music.dirs` + `music.http` и т.д. |
| Интеграция | В `OnEvent` родительского модуля сначала вызывается `music.OnEvent(event)`; если возвращено true, AI пропускается |
| Файловый сервер | Отдельный HTTP-порт 18080, `/file/{hex}/{filename}`, белый список |
| Метаданные | dhowden/tag, без ffmpeg |
| Автопереключение треков | Прослушивание события `playing`; при `Idle` воспроизводится следующий трек |
| Зависимости | apps/client (пакет connect), dhowden/tag |

---

## 1. Цели и объём

### 1.1 Цели

- **Самостоятельный модуль**: `pkg/music` как переиспользуемый пакет
- **Управление через конфигурацию**: достаточно добавить блок конфигурации `music` в config приложений apps/chat / apps/gemini
- **Статический HTTP-сервер**: локальные каталоги музыки отображаются в URL локальной сети, чтобы колонка могла их загружать
- **Автопереключение треков**: на основе события `playing`, отправляемого клиентом, отслеживается переход `Playing → Idle` и запускается следующий трек

### 1.2 Объём функциональности

| Функция | Описание |
|------|------|
| Индексация фонотеки | Рекурсивное сканирование настроенных каталогов, извлечение метаданных через dhowden/tag (название/исполнитель/альбом) |
| Поиск по ключевым словам | Нечёткое сопоставление по названию, исполнителю, альбому, имени файла |
| Голосовые команды | Воспроизведение, остановка, случайное воспроизведение, обновление фонотеки |
| HTTP-сервер файлов | `/file/{hex(path)}/{filename}`, белый список + поддержка Range |
| Очередь воспроизведения | Результаты поиска/случайного выбора ставятся в очередь и воспроизводятся по порядку |
| Автопереключение треков | Отслеживание события `playing` в состоянии Idle, запуск следующего трека |

### 1.3 Упрощения Phase 1

- **Перехват ответов**: в Phase 1 `stop_tts` вызывается один раз перед отправкой URL воспроизведения, чтобы уменьшить наложение объявлений и музыки. Полная версия (прослушивание TTS-событий и прерывание) может быть реализована в последующих итерациях.
- **Периодическое обновление**: поддерживается. При `refresh_interval_sec > 0` запускается фоновый цикл; значение 0 отключает его.

---

## 2. Структура каталогов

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

## 3. Дизайн конфигурации

### 3.1 Пример YAML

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

### 3.2 Структуры Go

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

**Значения по умолчанию**: при вызове `New` или `Start`, если `Extensions` пуст, он заполняется списком по умолчанию; если `base_url` пуст, LAN IP определяется автоматически.

---

## 4. API интеграции

### 4.1 Главная точка входа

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

### 4.2 Способ интеграции

Родительский модуль регистрирует обработчик событий при `initConnection` и хранит экземпляр `music.Module` (например, поле engine или переменную уровня пакета):

```go
connect.GetHandlers().SetEventHandler(func(event connect.Event) error {
    if musicModule != nil && musicModule.OnEvent(event) {
        return nil
    }
    engine.OnEvent(event)
    return nil
})
```

При запуске:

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

## 5. Дизайн основных модулей

### 5.1 HTTP-сервер статических файлов (server.go)

- **Маршрут**: `GET /file/{hexEncodedPath}/{filename}`
- **Безопасность**: путь кодируется в hex; допускаются только абсолютные пути из белого списка
- **Range**: поддержка `Range: bytes=0-` (докачка)
- **BaseURL**: если `base_url` пуст, локальный LAN IP определяется через UDP-зонд (например `connect("8.8.8.8", 80)`)

```go
func (s *FileServer) CreateFileURL(absPath string) string
func (s *FileServer) AllowFile(absPath string)
```

### 5.2 Индекс фонотеки (indexer.go)

- **Метаданные**: `github.com/dhowden/tag` читает ID3/FLAC/MP4 и т.д.
- **Инкрементальность**: проверка по path + size + mtime; неизменённые записи переиспользуются
- **Параллелизм**: извлечение метаданных несколькими горутинами через `errgroup`
- **Сохранение**: JSON записывается на диск и загружается при старте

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

### 5.3 Поиск (search.go)

- **Сопоставление**: ключевое слово приводится к нижнему регистру, затем `strings.Contains` по name/title/artist/album
- **Перемешивание**: `math/rand.Shuffle`
- **Ограничение**: берутся первые `max_results` треков

### 5.4 Очередь воспроизведения и RPC (player.go)

- **Очередь**: `[]SongItem`, `currentSong *SongItem`, защита через `sync.Mutex`
- **Воспроизведение**: `ubus call mediaplayer player_play_url '{"url":"...","type":1}'`
- **Остановка**: `mphelper pause`
- **Объявления**: `/usr/sbin/tts_play.sh '...'`

```go
func (p *Player) PlayURL(url string) error
func (p *Player) Stop() error
func (p *Player) Speak(text string) error
```

### 5.5 Автопереключение трека при Idle (player.go)

**Состояния**:

```go
type PlaybackState int
const (
    StateIdle    PlaybackState = iota
    StatePlaying
)
```

**Логика**:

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

**Антидребезг**: после переключения трека сразу устанавливается `state=StateIdle`, чтобы кратковременный Idle при загрузке следующего трека не вызывал повторное срабатывание.

### 5.6 Разбор команд (commands.go)

**Нормализация текста**: `strings.TrimSpace` плюс удаление крайних знаков препинания `：:，,。！？!？`. При сравнении дополнительно применяется `strings.ReplaceAll(_, " ", "")`, давая `normalized`.

**Правила сопоставления**:

| Команда | Правило |
|------|------|
| stop | `normalized` точно совпадает с stop_keywords |
| refresh | `normalized` точно совпадает с refresh_keywords |
| random | `normalized` точно совпадает с random_play_keywords |
| play | сопоставление по префиксу play_keywords; извлечённый суффикс — поисковый запрос |

**Формат данных instruction**: совместим с Go-клиентом `{Type:"NewLine", Line:"..."}` и Rust-клиентом `{NewLine:"..."}`. Во внутреннем JSON требуется `header.namespace=="SpeechRecognizer"`, `name=="RecognizeResult"`, `payload.is_final==true`; берётся `results[0].text`.

**Порядок обработки**: определяется по приоритету stop > refresh > random > play. Если музыкальная команда не распознана, pkg/music сам не останавливает и не возобновляет воспроизведение — решение о прерывании принимает AI engine верхнего уровня.

---

## 6. Поток событий

### 6.1 instruction → воспроизведение

```
用户「播放许嵩」→ 解析 text → 提取关键词「许嵩」→ 搜索 → 构建队列
→ Speak("好的，找到N首") → stop_tts（可选）→ PlayURL(第一首) → 返回 true
```

### 6.2 playing → автопереключение трека

```
歌曲结束 → Client 上报 Idle → state==StatePlaying && queue 非空
→ playNext() → 发送下一首 URL → state=StateIdle
```

### 6.3 instruction → остановка

```
匹配 stop_keywords → clearQueue() + Stop() → 返回 true
```

---

## 7. Тексты объявлений

| Сценарий | Текст объявления |
|------|----------|
| Каталог не настроен | Локальный каталог музыки ещё не настроен |
| Нет результатов поиска | Не найдено песен, содержащих {keyword} |
| Фонотека пуста (случайное воспроизведение) | Фонотека пуста, случайное воспроизведение невозможно |
| Есть результаты поиска | Хорошо, найдено {N} песен |
| Случайное воспроизведение | Хорошо, воспроизвожу {N} песен в случайном порядке |
| Обновление уже идёт (задача запущена) | Фонотека обновляется, пожалуйста, подождите |
| Начало обновления | Обновляю фонотеку, пожалуйста, подождите |
| Обновление завершено | Обновление фонотеки завершено: всего {N} песен, заняло {X} с |
| Ошибка обновления | Не удалось обновить фонотеку, попробуйте позже |

---

## 8. Конфликты команд

Когда пользователь говорит «播放今天天气» («включи сегодняшнюю погоду»), извлекается «今天天气» («сегодняшняя погода») и выполняется поиск. Если результатов нет, произносится «没有找到包含今天天气的歌曲» («не найдено песен, содержащих сегодняшнюю погоду») и возвращается `false`, а родительский модуль передаёт запрос AI. Если результаты есть, воспроизведение идёт как обычно. В дальнейшем можно добавить список «исключаемых ключевых слов», чтобы подходящие запросы сразу передавались AI.

---

## 9. Порядок реализации

| Этап | Содержание |
|------|------|
| 1 | config, значения по умолчанию, indexer, search, normalize |
| 2 | HTTP server, player (PlayURL/Stop/Speak) |
| 3 | разбор commands, обработка instruction, управление очередью |
| 4 | событие playing, автопереключение трека при Idle |
| 5 | Цикл периодического обновления |
| 6 | Интеграция и совместная отладка apps/chat / apps/gemini |

---

## 10. Зависимости

```go
module github.com/cxjava/open-xiaoai/pkg/music

require (
    github.com/dhowden/tag v0.0.0-20240417053706-3d75831295e8
    github.com/cxjava/open-xiaoai/apps/client v0.0.0
)
```

В apps/chat / apps/gemini добавляются `require pkg/music` и директива `replace` на `../../pkg/music`.

---

## 11. Открытые вопросы

1. **base_url**: автоопределение + переопределение через конфигурацию. Рекомендуется указать в README, что при нескольких сетевых интерфейсах или сложной сети лучше задавать значение явно.
2. **Структура события playing**: `SendEvent("playing", status)` в apps/client передаёт строку `PlayingStatus`, поэтому `event.Data` — это JSON-строка `"Playing"`/`"Paused"`/`"Idle"`.
3. **Несколько подключений**: сейчас дизайн рассчитан на одно подключение; расширение на сценарий с несколькими колонками и per-connection очередями — при необходимости.
