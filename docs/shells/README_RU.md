[简体中文](README.md) | [English](README_EN.md) | **Русский**

# Шпаргалка по скриптам устройства колонки XiaoAI

Эта груда скриптов отобрана из squashfs в образе прошивки устройства XiaoAI —
расположены они в `tools/client-patch/temp/squashfs-root/{bin,usr/bin,usr/sbin}`; в исходном образе их несколько сотен.

В этом каталоге оставлена только та небольшая часть, которая **полезна для вторичной разработки**: скрипты, которые проект вызывает прямо сейчас,
те, что помогают понять, как устроен внутренний автомат состояний устройства, и несколько инструментов, которые можно сразу взять на вооружение для добавления новых функций.

> Исходная версия: L09A (колонка XiaoAI). Пути к скриптам на других моделях примерно те же, названия иногда немного отличаются.
> Копии здесь предназначены исключительно для чтения и справки — **не** следует менять их и заливать обратно на устройство поверх оригинальных файлов.

---

## 1. Скрипты, от которых проект зависит напрямую

### `mphelper` (путь: `/usr/bin/mphelper`)

Тонкая обёртка над mediaplayer, вызывается по всему проекту. Она оборачивает всю груду вызовов `ubus call mediaplayer`. Самые употребительные:

| Подкоманда | Фактический вызов ubus | Описание |
| --- | --- | --- |
| `play` | `player_play_operation {"action":"play","media":"common"}` | Возобновить воспроизведение |
| `pause` | `player_play_operation {"action":"pause","media":"common"}` | Пауза (именно этот вызов использует `Player.Stop()` в проекте) |
| `toggle` | `player_play_operation {"action":"toggle","media":"common"}` | Переключение воспроизведение/пауза |
| `next` / `prev` | `player_play_operation {"action":"next" / "prev",...}` | Переключение трека |
| `iot_next` / `iot_prev` | То же, но без звукового сигнала | Подходит для сценариев автоматизации |
| `mute_stat` | `player_get_play_status`, затем из JSON разбирается поле `status` | Возвращает `"1"`, если идёт воспроизведение |
| `volume_get` | `player_get_context`, взять `volume` | 0-100 |
| `volume_set N` | `player_set_volume {"volume":N}` | Со звуком beep |
| `volume_up` / `volume_down` | Прибавить/убавить `VOLUME_STEP` (на части моделей 8, на остальных 4) | |
| `continuous_volume_set N` | `player_set_continuous_volume` | Используется для плавного ползунка громкости |
| `tone URL` | `player_play_url {"url":...,"type":1}` | Воспроизведение одного URL |

Обратите внимание: `next` / `prev` заодно проигрывают «клик» через `qplayer play key_prev_next.opus` и
отправляют событие `mibrain aivs_track_post`; в автоматизации чаще нужна тихая версия — `iot_next` / `iot_prev`.

### `tts_play.sh` (путь: `/usr/sbin/tts_play.sh`)

Преобразует текст в локальный wav и проигрывает его через `miplayer`. Именно этим путём идёт `Player.Speak(text)` в проекте. Схема работы:

```
mphelper pause                     # 把当前歌暂停
ubus call mibrain text_to_speech   # 拿到 TTS 音频文件路径
miplayer -f <wav>                  # 直接 ALSA 播
[restore]                          # 原来是 Playing 的话再 mphelper play
```

**Подводные камни** (они же описаны в комментариях `pkg/music/player.go`):

- Блокирует синхронно на 3-5 секунд (возвращает управление только после окончания воспроизведения аудио)
- В середине вызывает `mphelper pause`, из-за чего PlayingMonitor сообщает «скачок» `Paused → Idle → Playing`
  — его ни в коем случае нельзя принимать за «трек закончился»; в проекте этот промежуток игнорируется окном `suppressUntil`
- Зависит от службы mibrain; когда `AbortXiaoAI` перезапускает `mico_aivs_lab`, она замолкает на 1-2 с
- Поддерживает `-l` для циклического воспроизведения, `-k` для сохранения аудиофайла, `-d` для принудительного удаления, `-n` для уведомления PNS

### `tts_play2.sh` (путь: `/usr/sbin/tts_play2.sh`)

Тонкая обёртка над `tts_play.sh -n` — по умолчанию включает уведомления о событиях PNS. В остальном поведение идентично.

---

## 2. Обязательное чтение для понимания автомата состояний устройства

### `wakeup.sh` (путь: `/bin/wakeup.sh`)

Главный диспетчерский скрипт конвейера пробуждения/голоса, вызываемый `mico_aivs_lab` при различных событиях. **Настоятельно
рекомендуем прочитать его целиком** — видно, какие именно вызовы ubus делает XiaoAI в каждом состоянии, какие звуковые сигналы проигрывает
и какие LED зажигает.

Краткая сводка ключевых веток:

| `$1` | Что делает |
| --- | --- |
| `WuW` / `WuW_first` / `WuW_oneshot` | Сработало слово пробуждения. `player_wakeup action:start` переводит в состояние буферизации wakeup — **в этом состоянии `player_play_url` не воспроизводит сразу, а кладёт URL в PlayList и сбрасывает его в воспроизведение только при `ready`**. Это правило — ключевое ограничение для реализации PlayURL в `pkg/music/player.go`. |
| `WuW_uploading` | Упаковывает многоканальное аудио (nuance/soundai/gmems/horizon/xiaomi) за 1-2 с до и после пробуждения и передаёт его `pns_upload_helper` для обучения облачных моделей |
| `ready` / `ready_delay` | Облачное решение NLP получено; `player_wakeup action:stop` выходит из буферизации wakeup, и забуферизированные только что URL действительно начинают воспроизводиться |
| `stop` | Пробуждение не распознано/истёк таймаут, возврат в состояние покоя. Включает `shut_led 9` — выключение светового кольца |
| `bf` / `bf_end` | Визуализация угла beamforming; LED 1 мигает в направлении источника звука |
| `think` / `speek` / `asrstart` / `asrend` | Автомат состояний LED: думает / говорит / идёт запись звука / запись завершена |
| `wifi_disconnect` / `mibrain_*` | Различные звуки ошибок (`/usr/share/sound/*.opus`) |
| `welcome` / `welcome_sync` | Приветствие при включении |
| `command_timeout` | Подсказка «я не расслышала» |

> Если нужно «полностью заблокировать облачную реакцию на пробуждение», по сути придётся перехватывать ветку `wakeup.sh ready` —
> `AbortXiaoAI()` в проекте действует радикально, перезапуская `mico_aivs_lab`; это проще, чем патчить `wakeup.sh`,
> и не требует root для OTA.

---

## 3. Звуковые сигналы / небольшие утилиты прямого воспроизведения

### `notify.sh` (путь: `/bin/notify.sh`)

Очень тонкий: три системных звуковых уведомления:

```sh
notify.sh shutdown   # /usr/share/common_sound/shutdown.opus
notify.sh ble        # /usr/share/sound/ble.mp3
notify.sh setup      # /usr/share/sound/setupdone.mp3
```

Удобно для короткого отклика «операция выполнена/не удалась» в скриптах.

### `easy_play` (путь: `/bin/easy_play`)

```sh
easy_play <sound_file> [volume]
```

Проигрывает напрямую через `aplay`. Необязательный второй аргумент задаёт громкость (по окончании восстанавливается автоматически). Эта утилита **не проходит
через mediaplayer**, поэтому не трогает PlayList и не конфликтует с текущим треком.

### `tplay` (путь: `/bin/tplay`)

```sh
tplay <raw_pcm_file>     # 假定 16kHz mono S16_LE
```

Самое простое воспроизведение raw PCM; сначала вызывает `ubus call mediaplayer player_play_operation pause`,
уступая основную звуковую карту. Для низколатентного, чисто локального PCM.

---

## 4. Системные помощники / отладка

### `network_probe.sh` (путь: `/usr/sbin/network_probe.sh`)

Запускается периодически crond'ом, записывает состояние в `/tmp/network_status`:

```
wireless=0;dns=0;internet=0
```

`0` означает «в порядке», `1` — «плохо». Логика:

1. `gateway_check` — ping шлюза + arping как запасной вариант
2. `dns_check` — nslookup для `www.mi.com / baidu.com / taobao.com / qq.com`
3. `internet_check` — ping тех же нескольких доменов

Раздел «ожидание готовности сети» в `apps/client/boot.sh` построен ровно на этой идее.

### `getmac.sh` (путь: `/bin/getmac.sh`)

```sh
getmac.sh           # WiFi MAC
getmac.sh sn        # 序列号
getmac.sh did       # MIoT did + key
getmac.sh miio_did  # 只要 did
getmac.sh miio_key  # 只要 key
getmac.sh mac_bt    # 蓝牙 MAC
```

По сути объединяет в цепочку набор бинарников `micocfg_*`. Удобно, когда нужно промаркировать устройство / передать данные / найти его удалённо.

### `reboot.sh` (путь: `/usr/bin/reboot.sh`)

Стандартная последовательность корректной перезагрузки:

```
mphelper pause               # 暂停播放
easy_logcut                  # 滚动一次日志
touch /data/status/upload_log
qplayer play shutdown.opus   # 关机音
killall -USR2 udhcpc         # 主动释放 DHCP 租约（USR2 是 udhcpc 的 release 信号）
reboot
```

Когда требуется перезагрузить устройство, прямой вызов `ssh root@音箱 /usr/bin/reboot.sh` даёт гораздо лучший результат, чем голый `reboot`.

### `silentboot.sh` (путь: `/bin/silentboot.sh`)

Переключатель тихой загрузки; записывает переменную окружения u-boot + `/tmp/silent.flag`:

```sh
silentboot.sh set     # 下次启动不放欢迎语
silentboot.sh get     # 查询当前 flag (echo 0 或 1)
silentboot.sh clear   # 关闭
```

Удобно при разработке, когда вы часто перезагружаетесь и не хотите каждый раз слушать «XiaoAI подключилась к WiFi».

---

## 5. Полный список методов ubus интерфейса `mediaplayer`

Извлечено из strings бинарника `/usr/bin/mediaplayer` на устройстве; **официальной документации нет**, параметры определены подбором и по исходникам. Наиболее употребительные:

| Метод | Назначение |
| --- | --- |
| `player_play_url` | Проиграть один URL; `type:1` означает интерактивное воспроизведение (используется чаще всего)|
| `player_play_album_playlist` | Поставить целый альбом/плейлист (результаты облачного поиска идут через него) |
| `player_play_resource` | Проиграть указанный resource id |
| `player_play_music` | Включить музыку напрямую (с метаданными) |
| `player_play_index` | Перейти к N-му элементу текущего списка |
| `player_play_operation` | `{action: play/pause/toggle/next/prev/channel, media: common/wakeup_local/...}` |
| `player_play_private_fm` | Персональное радио |
| `player_play_alarm_reminder` | Будильник/напоминание |
| `player_get_play_status` | Прочитать `status` (1 = воспроизведение)|
| `player_get_context` | Прочитать весь контекст, включая `volume` |
| `player_get_latest_playlist` | Прочитать текущий PlayList |
| `player_set_volume` | `{volume: 0-100, beep: 0/1}` |
| `player_set_continuous_volume` | Ползунок громкости |
| `player_set_loop` | Режим повтора |
| `player_set_positon` | Перемотка позиции (обратите внимание на написание: `positon`, а не `position` — опечатка в прошивке)|
| `player_set_shutdown_timer` | Таймер выключения |
| `player_wakeup` | `{action: start/stop/multistart}` — управление состоянием буферизации wakeup |
| `player_mode` | Режим воспроизведения |
| `player_reset` | **Сносит всё к чертям**: очищает mibrain_list / track_list / внутренний автомат состояний / удаляет файл tts / сбрасывает last_dialog_id. `ResetMediaPlayer()` в `pkg/music/player.go` использует именно его |
| `player_aux` / `player_aux_operation` | Внешний AUX-вход |
| `player_bt` / `player_airplay` / `player_dlna` / `player_usbaudio` | Различные внешние источники |
| `player_miplay_cast` | Трансляция Mi Home |

> `player_reset` — ключ к диагностике проблем вида «после окончания трека управление перехватывает облачный PlayList» —
> даже если вы убили облачный NLP через `AbortXiaoAI`, PlayList, который он **уже** успел отправить в mediaplayer,
> продолжает жить; очистить его можно только явным reset.

## 6. Краткая памятка по самым частым командам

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
