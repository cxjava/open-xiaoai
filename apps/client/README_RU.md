[简体中文](README.md) | [English](README_EN.md) | **Русский**

# Open-XiaoAI Client (Go)

Патч для колонки XiaoAI, написанный на Go. Работает на самой колонке и через WebSocket предоставляет Server-стороне возможности колонки: микрофон, состояние воспроизведения, shell и т.д.

## Возможности

- **Обмен по WebSocket**: двусторонняя связь с Server-стороной в реальном времени
- **Пересылка аудио**: поток записи с микрофона → Server; аудиопоток от Server → воспроизведение на колонке
- **Отправка событий**: результаты распознавания речи, состояние воспроизведения, слово активации и другие события → Server
- **Ответы на RPC**: выполнение команд вроде запуска скриптов, воспроизведения аудио, управления системой

## Быстрый старт

> [!NOTE]
> Сначала необходимо перепрошить колонку XiaoAI и подключиться к ней по SSH. 👉 [Инструкция по прошивке](../../docs/flash.md)

```shell
# 创建目录
mkdir /data/open-xiaoai

# 下载 client（小爱音箱 Pro / ARMv7）
curl -L -o /tmp/client.tar.gz \
  https://github.com/cxjava/open-xiaoai/releases/latest/download/client_Linux_armv7.tar.gz
tar -xzf /tmp/client.tar.gz -C /data/open-xiaoai
chmod +x /data/open-xiaoai/client

# 运行（替换成你的 server 地址；默认保持 noop 采集行为）
/data/open-xiaoai/client ws://你的server地址:4399

# 可选：接管固件 speech.usock（需 root；运行时 bind mount /tmp 副本，不写固件）
/data/open-xiaoai/client -capture-backend usock ws://你的server地址:4399

# 多地址：按顺序尝试，支持 LAN + Tailscale 等场景（在家用 LAN，带回老家用 Tailscale）
/data/open-xiaoai/client ws://192.168.1.100:4399 ws://my-server:4399

# 切换模式：apps/gemini 与 apps/chat 语音切换
/data/open-xiaoai/client -switch ws://你的IP:4399 ws://你的IP:4400

# 若服务端启用了认证，在 URL 中携带用户名和密码：
/data/open-xiaoai/client "ws://你的server地址:4399?username=admin&password=123"
# 或使用简写参数：
/data/open-xiaoai/client "ws://你的server地址:4399?u=admin&p=123"
```

### Скрипт запуска

`init.sh` только запускает уже скачанный `/data/open-xiaoai/client` и не скачивает и не перезаписывает бинарник автоматически.

```shell
# 保存 server 地址，启动脚本不传参时会读取该文件
echo "ws://你的server地址:4399" > /data/open-xiaoai/server.txt

# 下载启动脚本
curl -L -o /data/open-xiaoai/init.sh \
  https://raw.githubusercontent.com/cxjava/open-xiaoai/main/apps/client/init.sh
chmod +x /data/open-xiaoai/init.sh

# 启动
/data/open-xiaoai/init.sh

# 也可以直接传参，传参时会忽略 server.txt
/data/open-xiaoai/init.sh ws://你的server地址:4399

# 多地址或切换模式同样支持
/data/open-xiaoai/init.sh ws://192.168.1.100:4399 ws://my-server:4399
/data/open-xiaoai/init.sh -switch ws://你的IP:4399 ws://你的IP:4400
```

`init.sh` — это лаунчер (без аргументов / только адрес = `start`; поведение совместимо со старым вариантом использования):

```sh
init.sh start|daemon|stop|restart|status
init.sh upgrade /path/to/new-client   # 自检 → 替换 → 重启，失败自动回滚到 client.bak
```

- Предварительные проверки: исполняемость бинарника, формат адреса, TCP-проверка доступности server (при наличии `nc`/`wget`); при `OPEN_XIAOAI_STRICT=1` запуск отклоняется, если server недоступен.
- Один экземпляр: взаимное исключение через lock-каталог `/tmp/xiaoai-client`; повторный запуск завершается явной ошибкой.
- Демон: клиент автоматически поднимается через 5 секунд после выхода; после `OPEN_XIAOAI_MAX_CRASH` (по умолчанию 10) быстрых падений подряд он сдается и оставляет запись в журнале.
- `status` выводит `running` / `degraded` / `stopped`, включая pid, server, uptime, restarts.
- Журнал пишется в `/tmp/xiaoai-client.log` (автоматически обрезается при превышении 1 МБ) и не пишется в `/data`.

Если нужен автозапуск при включении питания, скачайте `boot.sh` в `/data/init.sh` и перезапустите колонку XiaoAI. `boot.sh` дождется доступности сети, после чего выполнит `/data/open-xiaoai/init.sh` в фоновом режиме.

```shell
# 下载 boot.sh 文件到 /data/init.sh 开机时自启动
curl -L -o /data/init.sh \
  https://raw.githubusercontent.com/cxjava/open-xiaoai/main/apps/client/boot.sh
chmod +x /data/init.sh

# 重启小爱音箱
reboot
```

> [!IMPORTANT]
> Сначала запустите Server-сторону (например, apps/chat, apps/gemini), чтобы получить адрес, и лишь затем запускайте Client. Не подключайтесь к server неизвестного происхождения 🚨

## Сборка

### Требования к окружению

- Go 1.27+

### Локальная сборка

```shell
cd apps/client

# 构建（当前平台）
go build -o client ./cmd/client/

# 或使用 build.sh（同时生成 ARM 交叉编译版本）
bash build.sh
```

### Кросс-компиляция (колонка XiaoAI, ARM)

```shell
CGO_ENABLED=0 GOOS=linux GOARCH=arm GOARM=7 \
  go build -ldflags="-s -w" -o client-arm7 ./cmd/client/
```

### Развертывание на колонке XiaoAI

```shell
# 方式一：dd + ssh 直接传输（build.sh 输出在 dist/）
dd if=dist/client-arm7 \
  | ssh -o HostKeyAlgorithms=+ssh-rsa root@音箱IP "dd of=/data/open-xiaoai/client"

# 方式二：先上传到可下载地址，再在音箱上 curl 下载

# 在音箱上授权并运行
chmod +x /data/open-xiaoai/client
/data/open-xiaoai/client ws://你的server地址:4399
# 若服务端启用认证，在 URL 中携带 ?username=admin&password=123 或 ?u=admin&p=123
```

## Несколько адресов: два режима

При нескольких адресах нужно различать их назначение; выбор выполняется параметром `-switch`:

### Режим удаленного подключения (по умолчанию): отказоустойчивость LAN + Tailscale

Без `-switch` несколько адресов пробуются по порядку, пока подключение не увенчается успехом:

```shell
# 先试 LAN，失败再试 Tailscale MagicDNS
./client ws://192.168.1.100:4399 ws://my-server:4399
```

Подходит для случая, когда колонка дома подключена к локальной сети, а в другом месте подключается через Tailscale. Server возвращает музыкальные URL в соответствии со способом подключения клиента; подробности см. в [connection-aware-base-url-design](../../docs/connection-aware-base-url-design.md).

### Режим переключения: голосовое переключение apps/gemini / apps/chat

С `-switch` несколько адресов используются для разных Server (например, apps/gemini и apps/chat); для переключения достаточно произнести команду переключения:

```shell
# apps/gemini 默认 4399，apps/chat 需配置为 4400
./client -switch ws://你的IP:4399 ws://你的IP:4400
```

Команды переключения по умолчанию: `小智模式`, `对话模式`. Можно задать свои:

```shell
./client -switch -switch-keywords="小智,对话" ws://IP:4399 ws://IP:4400
```

| Режим | Параметр | Значение нескольких адресов |
|------|------|------------|
| Удаленное подключение | без `-switch` | пробуются по порядку, с отказоустойчивостью |
| Переключение | `-switch` | циклическое подключение; произнесенная команда переключения выполняет переключение |

## Аутентификация

Если на Server-стороне (apps/chat / apps/gemini) включена аутентификация (`auth.users` не пуст), клиент должен передать действительные учетные данные в URL подключения:

```
ws://server地址:4399?username=alice&password=password123
```

или использовать сокращенные параметры `u` / `p`:

```
ws://server地址:4399?u=alice&p=password123
```

Без параметров аутентификации аутентификация пропускается.

## Примечания

- `-capture-backend usock` — явный opt-in; по умолчанию остается `noop`. Режим подходит только для прошивок с совместимым `/tmp/mico_aivs_lab/usock/speech.usock` и требует root и прав `mount` / `umount` во время выполнения. При запуске временно останавливаются `pns` и `mico_aivs_lab`, создается runtime-копия PCM и перехватывается socket; после успеха socket защищается через bind-mount, затем восстанавливаются службы TTS и сети. При выходе, сбое регистрации или обнаружении аномалии client/mount демоном-надзирателем предпринимается попытка восстановить штатные `pns` и `mico_aivs_lab`.
- PCM-бэкенд пересылает отправляемый прошивкой через `speech.usock` S16LE-поток с тегом `record`; прежний путь текстового журнала instruction сохраняется. Сейчас поддерживаются только **XiaoAI Speaker Pro (LX06)** и **Xiaomi Smart Speaker Pro (OH2P)**; для других моделей/прошивок сначала проверьте параметры `pns` и протокол socket.
- При развертывании в публичном интернете соблюдайте меры безопасности: по умолчанию предоставляется возможность выполнять произвольные скрипты
