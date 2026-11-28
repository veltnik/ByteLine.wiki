# Архитектура

## Схема

```
┌─────────────────────┐    TCP   ┌────────────┐   UDP-чат   ┌─────────────────────┐
│  TUN-интерфейс      │◄────────►│  tailcat   │◄───────────►│  TUN-интерфейс      │
│  (pytap3-server)    │127.0.0.1 │  (serve)   │             │  (pytap3-client)    │
│  10.0.0.1/24        │  :9000   └────────────┘             │  10.0.0.2/24        │
│                     │                                    │                     │
│  ReliableChat       │◄──────── UDP :59999 ───────────────►│  ReliableChat       │
└─────────────────────┘                                    └─────────────────────┘
              сервер                                                  клиент
```

## Две независимые подсистемы

**1. Туннель.** `pytap3.TapDevice` ↔ TCP-соединение с локальным `tailcat`.
Каждый пакет в обе стороны передаётся с 2-байтовым big-endian префиксом длины
(см. [Протоколы](Protocols)). Переносят пакеты два потока на каждое соединение:
`pipe_to_tap` и `tap_to_pipe`. Оба проверяют `stop_event` и завершаются при
закрытии канала.

**2. Чат.** Отдельный UDP-сокет на `chat_port` (по умолчанию 59999).
Класс `ReliableChat` отвечает за приём, отправку, ACK и повторы. Живёт
в своём наборе потоков, не пересекаясь с туннелем.

Подсистемы независимы: можно запустить только туннель (`run_server` /
`run_client` с `console=False`) или только чат (`start_chat`).

## Потоки

### Сервер

| Поток | Что делает |
|---|---|
| Основной | ждёт `stop_event` / Ctrl+C, следит за `server.is_running` |
| `_accept_loop` | принимает TCP-соединения от `tailcat` на `127.0.0.1:serve_port` |
| `pipe_to_tap` (×N) | переносит кадры из TCP в TUN |
| `tap_to_pipe` (×N) | переносит кадры из TUN в TCP |
| `stderr_reader` | читает stderr `tailcat serve` |
| `ReliableChat._receive_loop` | UDP-приём |
| `ReliableChat._retry_loop` | повторные отправки |
| `ReliableChat._input_loop` | чтение stdin (если `console=True`) |

### Клиент

| Поток | Что делает |
|---|---|
| Основной | ждёт `stop_event` / Ctrl+C, следит за `process.poll()` |
| `pipe_to_tap` | переносит кадры из stdout клиента `tailcat` в TUN |
| `tap_to_pipe` | переносит кадры из TUN в stdin клиента `tailcat` |
| `stderr_reader` | читает stderr клиента `tailcat` |
| `ReliableChat.*` | то же, что у сервера |

## Жизненный цикл

### Запуск сервера (`run_server`)

1. `config.validate()` → `ConfigError` при некорректных параметрах.
2. `stop_event.clear()` — сброс прошлой остановки.
3. `ensure_key(...)` — создаёт/перегенерирует сохранённый ключ
   (только если это `ServerConfig` и не `ephemeral_key`).
4. `ensure_ip_available(...)` — проверка `virtual_ip`.
5. `create_tap(...)` — создаёт и настраивает TUN, добавляет маршрут подсети.
6. `_bind_listener(serve_port)` — слушающий TCP-сокет на `127.0.0.1`.
7. `ServerProcess(serve=..., key=...)` → `server.start()` → токен.
8. Токен сохраняется в `token_file`.
9. Запуск `_accept_loop` и `start_chat(...)`.
10. Ожидание `stop_event` / Ctrl+C / завершения `tailcat`.
11. `finally`: `chat.close()`, закрытие листенера, `server.stop()`.

### Запуск клиента (`run_client`)

1. `config.validate()`.
2. `stop_event.clear()`.
3. `resolve_token(config)` → env → конфиг → файл → stdin.
4. `ensure_ip_available(...)`.
5. `create_tap(...)`.
6. `Client(token).connect(port=serve_port)` — запуск `tailcat`-клиента.
7. Проверка `process.poll()` — не завершился ли сразу.
8. Запуск двух потоков прокачки и `start_chat(...)`.
9. Ожидание `stop_event` / Ctrl+C / завершения `tailcat`.
10. `finally`: `chat.close()`, `process.terminate()`.

## Почему постоянный токен

`tailcat genkey --fixed-region` закрепляет DERP-регион в сохранённом ключе.
Без этого токен менялся бы при каждом выборе ближайшего релея по латентности.
С закреплённым ключом токен остаётся одним и тем же между перезапусками
(и клиенты могут сохранить его один раз).

`--ephemeral-key` возвращает старое поведение (новый токен при каждом запуске),
`--rotate-key` перегенерирует ключ явно.

См. также: [Протоколы](Protocols) · [API Reference](API-Reference)