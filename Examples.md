# Примеры

## Чат с колбэком и очередью

```python
from byteline import ChatConfig, start_chat

received = []

def on_message(message):
    received.append(message.text)
    print(f"<{message.sender}> {message.text}")

with start_chat(ChatConfig(
    peer_ip="10.0.0.1",
    peer_label="Сервер",
    on_message=on_message,
    console=False,
)) as chat:
    ok = chat.send_and_wait("ping", timeout=5)
    print("доставлено:", ok)
    chat.wait_pending(timeout=10)

print("получено:", received)
```

## Ручное получение сообщений

```python
with start_chat(ChatConfig(peer_ip="10.0.0.1", queue_messages=True)) as chat:
    while True:
        msg = chat.receive(timeout=0.5)
        if msg is not None:
            print(msg)
```

## Свой обработчик логов

```python
import logging
from byteline import set_logger, ServerConfig, run_server

logging.basicConfig(level=logging.INFO)
set_logger(lambda tag, msg: logging.info("[%s] %s", tag, msg))

run_server(ServerConfig(console=False))
```

## Программная остановка по таймеру

```python
import threading, time
from byteline import ClientConfig, run_client, stop_event

def stopper():
    time.sleep(30)
    stop_event.set()

threading.Thread(target=stopper, daemon=True).start()
run_client(ClientConfig(token="tc..."))
```

## Обработка ошибок

```python
from byteline import (
    ByteLineError, ClientConfig, run_client,
    ConfigError, TunnelError, PortInUseError,
)

try:
    run_client(ClientConfig(token="tc...", chat_port=59999))
except ConfigError as exc:
    print("Плохой конфиг:", exc)
except PortInUseError as exc:
    print("Порт занят:", exc)
except TunnelError as exc:
    print("Туннель не поднялся:", exc)
except ByteLineError as exc:
    print("Прочее:", exc)
```

## Работа с ключами Tailcat

```python
from byteline import ensure_key, key_exists, list_keys

print("сохранённые ключи:", list_keys())
if not key_exists("byteline"):
    ensure_key("byteline")             # создаст с закреплённым регионом
ensure_key("byteline", rotate=True)    # перегенерировать и получить новый токен
```

## Только чат, без туннеля

Полезно, если TUN-сеть уже поднята другим способом (например, вручную):

```python
from byteline import ChatConfig, start_chat

with start_chat(ChatConfig(
    peer_ip="10.0.0.2",
    chat_port=59999,
    bind_ip="10.0.0.1",     # слушать на своём виртуальном IP
)) as chat:
    chat.send("привет")
    print(chat.receive(timeout=10))
```

## Только туннель, без чата

```python
from byteline import ServerConfig, run_server

run_server(ServerConfig(console=False))
```

## Кастомный логгер и метка собеседника

```python
from byteline import set_logger, ChatConfig, start_chat

set_logger(lambda tag, msg: print(f"({tag}) {msg}", flush=True))

with start_chat(ChatConfig(
    peer_ip="10.0.0.1",
    peer_label="Иван",
)) as chat:
    chat.send_and_wait("привет, Иван", timeout=5)
```

В логах будет `Чат->Иван` / `Чат<-Иван`.

## Как поймать «сообщение не доставлено»

```python
from byteline import ChatConfig, start_chat, set_logger

def watch(tag, message):
    if "не доставлено" in message:
        print("!!!", message)

set_logger(watch)

with start_chat(ChatConfig(peer_ip="10.0.0.1", ack_retries=3)) as chat:
    chat.send_and_wait("важное", timeout=20)
```

Если собеседник недоступен, `_retry_loop` после 3 попыток удалит сообщение
из `pending` и запишет в лог «не доставлено после 3 попыток».

См. также: [API Reference](API-Reference) · [Протоколы](Protocols)