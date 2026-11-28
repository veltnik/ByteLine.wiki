# Конфигурация

Все конфиги — `@dataclass`. Общий признак: `validate()` выбрасывает
`ConfigError` при некорректных параметрах.

```python
from byteline import TunnelConfig, ConfigError

cfg = TunnelConfig()
try:
    cfg.validate()
except ConfigError as exc:
    print("Плохо:", exc)
```

## `TunnelConfig`

Базовый класс — общие параметры туннеля и чата.

| Поле | Тип | По умолчанию | Описание |
|---|---|---|---|
| `adapter` | `str` | `"pytap3"` | Имя TUN-интерфейса (Linux ≤ 15 символов) |
| `virtual_ip` | `str` | `"10.0.0.1"` | IP виртуального интерфейса |
| `netmask` | `str` | `"255.255.255.0"` | Маска |
| `mtu` | `int` | `1200` | MTU интерфейса |
| `serve_port` | `int` | `9000` | Порт локального `tailcat` (TCP) |
| `chat_port` | `int` | `59999` | UDP-порт чата |
| `peer_ip` | `str` | `"10.0.0.2"` | IP собеседника в туннеле |
| `token_file` | `str \| Path` | `"token.txt"` | Файл токена |
| `check_ip` | `bool` | `True` | Проверять занятость IP пингом |
| `ping_timeout` | `float` | `1.0` | Таймаут ping, с |
| `strict_ip` | `bool` | `False` | Считать отвечающий IP ошибкой |
| `reliable` | `bool` | `True` | ACK + повторная отправка чата |
| `ack_timeout` | `float` | `2.5` | Ожидание ACK, с |
| `ack_retries` | `int` | `8` | Всего попыток отправки |
| `max_message` | `int` | `900` | Максимум байт UTF-8 (1..1100) |
| `console` | `bool` | `True` | Читать stdin и отправлять строки |

Проверки `validate()`:

- `ack_timeout > 0`;
- `ack_retries >= 1`;
- `1 <= max_message <= 1100`;
- `ping_timeout > 0`;
- `0 < mtu <= 65535`;
- `0 < serve_port <= 65535`;
- `0 < chat_port <= 65535`.

## `ServerConfig(TunnelConfig)`

Дополнительные поля (для стороны с публичным адресом).

| Поле | Тип | По умолчанию | Описание |
|---|---|---|---|
| `adapter` | `str` | `"pytap3-server"` | |
| `virtual_ip` | `str` | `"10.0.0.1"` | |
| `peer_ip` | `str` | `"10.0.0.2"` | |
| `key` | `str` | `"byteline"` | Имя сохранённого ключа Tailcat |
| `ephemeral_key` | `bool` | `False` | Новый одноразовый токен при каждом запуске |
| `rotate_key` | `bool` | `False` | Перегенерировать ключ |
| `region` | `str` | `""` | DERP-регион, например `"303"`, `"frankfurt"` |
| `full_address` | `bool` | `True` | Полный токен (~232 симв.) или короткий (~154) |

`ensure_key` с пустым `region` добавляет `--fixed-region` — регион закрепляется
один раз, токен остаётся постоянным.

## `ClientConfig(TunnelConfig)`

| Поле | Тип | По умолчанию | Описание |
|---|---|---|---|
| `adapter` | `str` | `"pytap3-client"` | |
| `virtual_ip` | `str` | `"10.0.0.2"` | |
| `peer_ip` | `str` | `"10.0.0.1"` | |
| `token` | `str` | `""` | Адрес сервера `tc...` |

Токен также читается из `TUNNEL_TOKEN` и `token_file`. См. `resolve_token()`
в [API Reference](API-Reference).

## `ChatConfig`

Настройки надёжного UDP-чата (используется `start_chat`).

| Поле | Тип | По умолчанию | Описание |
|---|---|---|---|
| `chat_port` | `int` | `59999` | UDP-порт |
| `peer_ip` | `str` | `"10.0.0.2"` | IP собеседника |
| `peer_label` | `str` | `"Собеседник"` | Метка для логов |
| `reliable` | `bool` | `True` | ACK + повторы |
| `ack_timeout` | `float` | `1.5` | Ожидание ACK, с |
| `ack_retries` | `int` | `5` | Всего попыток |
| `max_message` | `int` | `900` | Максимум байт UTF-8 |
| `bind_ip` | `str` | `"0.0.0.0"` | Адрес прослушивания UDP |
| `console` | `bool` | `False` | Читать stdin и отправлять строки |
| `on_message` | `Callable \| None` | `None` | Колбэк на каждое входящее (фоновый поток) |
| `queue_messages` | `bool` | `True` | Складывать сообщения в `ReliableChat.inbox` |

## `ChatMessage`

```python
@dataclass
class ChatMessage:
    text: str
    sender: str
    message_id: str = ""
    timestamp: float = 0.0
    peer_label: str = ""
```

| Поле | Описание |
|---|---|
| `text` | текст сообщения |
| `sender` | IP-адрес отправителя |
| `message_id` | id сообщения (пусто при `reliable=False`) |
| `timestamp` | `time.time()` получения |
| `peer_label` | метка собеседника из конфига |

`str(message)` → `"<sender> text"`.

## Константы модуля

| Имя | Значение | Назначение |
|---|---|---|
| `__version__` | `"0.3.1"` | Версия |
| `NETMASK` | `"255.255.255.0"` | Маска по умолчанию |
| `DEFAULT_MTU` | `1200` | MTU по умолчанию |
| `DEFAULT_SERVE_PORT` | `9000` | Порт `tailcat` |
| `DEFAULT_CHAT_PORT` | `59999` | UDP-порт чата |
| `DEFAULT_SERVER_IP` | `"10.0.0.1"` | IP сервера |
| `DEFAULT_CLIENT_IP` | `"10.0.0.2"` | IP клиента |
| `DEFAULT_TOKEN_FILE` | `"token.txt"` | Файл токена |
| `DEFAULT_KEY_NAME` | `"byteline"` | Имя ключа Tailcat |
| `TOKEN_ENV` | `"TUNNEL_TOKEN"` | Имя переменной окружения с токеном |
| `IFNAMSIZ` | `16` | Ограничение имени TUN на Linux |
| `ELEVATED_FLAG` | `"--elevated-attempt"` | Внутренний флаг перезапуска |
| `IS_WINDOWS` | `os.name == "nt"` | Платформа |

См. также: [API Reference](API-Reference) · [CLI](CLI)