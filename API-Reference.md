# API Reference

## Ресурсы модуля

### `stop_event: threading.Event`

Глобальный флаг остановки. Взводится:

- из `run_server` / `run_client` при Ctrl+C;
- вручную — тогда `run_server` / `run_client` завершаются штатно.

Перед запуском `run_server` / `run_client` **сбрасывают** его автоматически.

```python
from byteline import stop_event
stop_event.set()
```

### `log(tag, message)`

Печатает `"[тег] сообщение"` в stdout (или в подменённый приёмник).

```python
from byteline import log
log("Чат", "тестовое сообщение")
```

### `set_logger(logger | None)`

Подменяет приёмник журнала. Принимает `(tag, message) -> None`. `None`
возвращает вывод в stdout.

```python
from byteline import set_logger

def my_logger(tag, message):
    with open("byteline.log", "a", encoding="utf-8") as fh:
        fh.write(f"[{tag}] {message}\n")

set_logger(my_logger)
```

Теги: `TUN`, `IP`, `Чат`, `Сервер`, `Туннель`, `Ключ`, `Права`,
`tailcat(stderr)`, `Чат-><peer_label>`, `Чат<-<peer_label>`,
`Туннель->TUN`, `TUN->Туннель`.

## Исключения

Все наследуются от `ByteLineError` — достаточно ловить одну.

```python
from byteline import ByteLineError, run_server, ServerConfig

try:
    run_server(ServerConfig())
except ByteLineError as exc:
    print("Не удалось:", exc)
```

| Класс | Когда выбрасывается |
|---|---|
| `ByteLineError` | База |
| `ConfigError` | Некорректные параметры `validate()` |
| `PrivilegesError` | Не удалось получить UAC / sudo |
| `PlatformError` | Нет TUN (WSL1) или нужных утилит |
| `TunError` | Не удалось создать/настроить TUN |
| `IPUnavailableError` | Некорректный или (при `strict_ip`) занятый IP |
| `PortInUseError` | Порт занят другим процессом |
| `TunnelError` | Ошибка запуска/работы tailcat, ключа или туннеля |

## Права и платформа

```python
is_admin() -> bool
```
`True`, если процесс запущен с правами администратора/root.

```python
relaunch_as_admin(argv: list[str] | None = None) -> None
```
Перезапускает приложение с правами администратора (UAC / `sudo`). Управление
не возвращается: `SystemExit(0)` или `PrivilegesError`.

```python
require_admin(argv: list[str] | None = None) -> None
```
Требует права администратора, при необходимости перезапуская процесс. При
повторном запуске с `--elevated-attempt` выбрасывает `PrivilegesError`
с подсказкой.

```python
check_platform_support() -> None
```
Проверяет наличие TUN и утилит. На Linux — `/dev/net/tun`, `ifconfig`,
`ip`. Выбрасывает `PlatformError` с подсказками (включая WSL1).

## IP-адреса

```python
ping_ip(ip, timeout_s=1.0) -> bool | None
```
`True` — отвечает, `False` — нет, `None` — утилита `ping` недоступна.

```python
is_local_ip(ip) -> bool
```
`True`, если адрес уже назначен локальному интерфейсу (проверка через `bind`).

```python
ensure_ip_available(ip, check=True, timeout_s=1.0, strict=False) -> None
```
Проверяет корректность и (если `check`) занятость пингом.

- некорректный адрес → `IPUnavailableError`;
- отвечает и `strict=True` → `IPUnavailableError`;
- отвечает и `strict=False` → предупреждение в лог;
- адрес уже локальный → запись в лог, продолжает (переиспользование адаптера).

```python
ensure_subnet_route(adapter, virtual_ip, netmask="255.255.255.0") -> None
```
Добавляет маршрут подсети: `netsh` на Windows, `ip route add` на Linux.
«Маршрут уже существует» — норма, не ошибка.

## TUN и перекачка

```python
read_exact(stream, size) -> bytes | None
```
Читает ровно `size` байт или возвращает `None` при конце потока.

```python
create_tap(adapter, virtual_ip, netmask="255.255.255.0", mtu=1200) -> TapDevice
```
Создаёт и настраивает TUN-адаптер. `TunError` при ошибке прав или настройки.

```python
pipe_to_tap(reader, tap, mtu=1200) -> None
```
Цикл «поток → TUN». Читает кадры с префиксом `>H` длины.

```python
tap_to_pipe(tap, writer, mtu=1200) -> None
```
Цикл «TUN → поток». Пропускает кадры больше `mtu`.

```python
stderr_reader(stream) -> None
```
Построчно перекладывает stderr дочернего процесса в лог (тег `tailcat(stderr)`).

## Чат

```python
start_chat(config: ChatConfig) -> ReliableChat
```
Создаёт UDP-сокет, биндит на `config.bind_ip:config.chat_port`, включает
`SO_REUSEADDR`, ставит `timeout=0.5` и запускает `ReliableChat`.
Возвращает готовый объект, поддерживает контекстный менеджер.

```python
resolve_token(config: ClientConfig, ask=True) -> str
```
Порядок: `TUNNEL_TOKEN` → `config.token` → `config.token_file` → stdin
(если `ask=True`).

## Ключи Tailcat

```python
list_keys() -> list[str]
```
Список сохранённых ключей (`tailcat genkey --list`). Пустой при ошибке.

```python
key_exists(name) -> bool
```
`True`, если ключ с таким именем существует.

```python
ensure_key(name, rotate=False, region="") -> bool
```
Создаёт ключ, если его нет, или перегенерирует при `rotate=True`. Если
`region=""`, добавляет `--fixed-region`. Возвращает `True`, если ключ был
создан/перегенерирован. `TunnelError` при ошибке.

## Запуск

```python
run_server(config: TunnelConfig) -> None
run_client(config: ClientConfig) -> None
```
Полный цикл запуска и блокирующее ожидание. Останавливаются по
`stop_event.set()` или Ctrl+C. Все ошибки — подклассы `ByteLineError`.

Подробнее о шагах — в [Архитектуре](Architecture).

## Класс `ReliableChat`

Надёжный UDP-чат. Обычно создаётся через `start_chat(...)`, но можно
инстанцировать с готовым сокетом.

### Конструктор

```python
ReliableChat(
    sock, peer_ip, chat_port,
    peer_label="Собеседник",
    reliable=True,
    ack_timeout=1.5,
    ack_retries=5,
    max_message=900,
    on_message=None,
    queue_messages=True,
)
```

### Методы

| Метод | Описание |
|---|---|
| `__enter__() / __exit__()` | Контекстный менеджер: `__exit__` вызывает `close()` |
| `start(console=False)` | Запускает потоки: приём, повторы, (опц.) stdin |
| `close()` | Останавливает чат и закрывает сокет |
| `send(text) -> bool` | Псевдоним `send_message` |
| `send_message(text) -> bool` | Отправляет, не ждёт ACK |
| `send_and_wait(text, timeout=None) -> bool` | Отправляет и ждёт ACK |
| `receive(timeout=None) -> ChatMessage \| None` | Следующее входящее из очереди |
| `messages() -> Iterator[ChatMessage]` | Итератор входящих |
| `wait_pending(timeout=None) -> bool` | Ждёт, пока все отправленные получат ACK |

Поведение `send_and_wait`:

- `reliable=True` → `True`, если получен ACK до истечения `timeout`;
- `reliable=False` → `True`, если удалось отправить;
- `False` — таймаут, слишком длинный текст или ошибка сети.

### Атрибуты

| Атрибут | Тип | Назначение |
|---|---|---|
| `inbox` | `queue.Queue[ChatMessage]` | Очередь входящих |
| `pending` | `dict[str, dict]` | Ожидающие ACK |
| `seen` | `deque[str]` | Последние 4096 id — защита от дублей |
| `running` | `bool` | `False` после `close()` |
| `peer` | `(str, int)` | Адрес собеседника |

> Примечание: в исходном коде `wait_pending` объявлен дважды — в публичной
> секции и во внутренней. Вторая версия перекрывает первую, поведение
> идентично. Считайте метод единым.

## CLI-утилиты

```python
build_parser() -> argparse.ArgumentParser
config_from_args(args) -> TunnelConfig
main(argv=None) -> None
```

`main` возвращает управление только при штатной остановке. При
`ByteLineError` печатает сообщение в stderr и вызывает `sys.exit(1)`.
Чтобы ловить ошибки программно, используйте `run_server` / `run_client`,
а не `main`.

См. также: [Конфигурация](Configuration) · [CLI](CLI)