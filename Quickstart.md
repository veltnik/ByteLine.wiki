# Быстрый старт

## CLI

### Сервер

```bash
byteline server
```

Сервер:

1. создаёт/проверяет сохранённый ключ Tailcat (`--key byteline`);
2. поднимает TUN-интерфейс `10.0.0.1/24`;
3. запускает локальный `tailcat serve` на `127.0.0.1:9000`;
4. сохраняет токен `tc...` в `token.txt` и печатает его в консоль;
5. запускает UDP-чат на `:59999` и ждёт подключений.

С постоянным ключом токен **не меняется между перезапусками**.

### Клиент

```bash
byteline client tc...
# или флагом
byteline client --server tc... --virtual-ip 10.0.0.2
```

Клиент:

1. читает токен из аргумента / `TUNNEL_TOKEN` / `token.txt` / stdin;
2. поднимает TUN `10.0.0.2/24`;
3. подключается к `tailcat serve` на сервере;
4. запускает UDP-чат на `:59999`.

## Python

### Надёжный чат

```python
from byteline import ChatConfig, start_chat

def on_message(message):
    print(f"<{message.sender}> {message.text}")

with start_chat(
    ChatConfig(peer_ip="10.0.0.1", on_message=on_message)
) as chat:
    chat.send("привет")                    # без ожидания ACK
    chat.send_and_wait("как дела?", 10)    # отправить и дождаться ACK
    reply = chat.receive(timeout=30)       # получить ответ программно
    print(reply.text if reply else "нет ответа")
```

### Только туннель, без чата

```python
from byteline import ServerConfig, run_server
from byteline import ClientConfig, run_client

run_server(ServerConfig(virtual_ip="10.0.0.1", console=False))
run_client(ClientConfig(token="tc...", virtual_ip="10.0.0.2", console=False))
```

### Остановка из другого потока

```python
from byteline import stop_event
stop_event.set()
```

`run_server` / `run_client` реагируют на это и завершаются штатно.
Перед запуском они **сбрасывают** `stop_event`, так что повторный вызов
после остановки работает как обычно.

## Минимальный рабочий сценарий

1. На сервере: `byteline server` → получить токен `tc...`.
2. На клиенте: `byteline client tc...`.
3. В консоли обеих сторон набирать текст → собеседник его увидит.
4. Проверить сеть: `ping 10.0.0.1` с клиента.

См. также: [Архитектура](Architecture) · [Конфигурация](Configuration) · [Примеры](Examples)