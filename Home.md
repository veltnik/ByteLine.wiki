# ByteLine

**TUN-туннель через Tailcat и надёжный чат по UDP — в одном файле.**

`byteline.py` одновременно является:

- **приложением** с командой `byteline server` / `byteline client <token>`;
- **библиотекой** — импортируемые конфиги, функции запуска и класс надёжного UDP-чата.

Работает на Windows и Linux/macOS. Если прав администратора нет — приложение само
перезапускается через UAC (Windows) или `sudo` (Linux/macOS).

Текущая версия — **0.3.1**.

---

## Возможности

- TUN-интерфейс через `pytap3`, туннель через `tailcat` из `tailkitty`.
- **Постоянный токен сервера**: сохранённый ключ Tailcat, DERP-регион закрепляется
  один раз, токен не меняется между перезапусками.
- **Надёжный UDP-чат** с подтверждениями (ACK) и повторной отправкой.
- **Программный API**: `start_chat`, `run_server`, `run_client`, глобальный `stop_event`.
- Единый журнал через `log` / `set_logger`.

---

## Навигация

| Страница | Что внутри |
|---|---|
| [Установка](Installation) | pip, git, зависимости, платформенные требования |
| [Быстрый старт](Quickstart) | CLI и Python — минимальные рабочие примеры |
| [Архитектура](Architecture) | как устроены туннель и чат, схема потоков |
| [Конфигурация](Configuration) | все dataclass-конфиги с таблицами полей |
| [API Reference](API-Reference) | исключения, модульные функции, `ReliableChat`, `ChatMessage` |
| [CLI](CLI) | все флаги `byteline server` / `byteline client` |
| [Протоколы](Protocols) | формат кадров туннеля и сообщений чата |
| [Примеры](Examples) | готовые рецепты: колбэк, очередь, остановка по таймеру |

---

## Ссылки

- Исходный код: [github.com/veltnik/ByteLine](https://github.com/veltnik/ByteLine)
- Проблемы и предложения: [Issues](https://github.com/veltnik/ByteLine/issues)