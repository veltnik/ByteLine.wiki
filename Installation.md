# Установка

## Как библиотека

```bash
pip install byteline
# или напрямую из git-репозитория
pip install git+https://github.com/veltnik/ByteLine
```

После установки появляется консольная команда `byteline`.

## Без установки

```bash
python byteline.py server
python byteline.py client tc...
```

## Зависимости

Библиотека опирается на два пакета Python:

| Пакет | Назначение |
|---|---|
| `pytap3` | создание и настройка TUN-адаптера |
| `tailkitty` | клиент и сервер Tailcat (бинарник `tailcat`) |

Устанавливаются автоматически как зависимости пакета.

## Платформенные требования

### Windows

Отдельных зависимостей сверх `pytap3` и `tailkitty` нет. При запуске без прав
администратора приложение запросит UAC-подтверждение и перезапустится.

### Linux / macOS

Кроме Python-зависимостей нужны:

- `/dev/net/tun` — устройство TUN. В WSL1 его нет; переведите дистрибутив
  на WSL2 (`wsl --set-version <distro> 2`) или используйте обычный Linux.
  Если устройства нет, создайте его:  
  `sudo mknod /dev/net/tun c 10 200 && sudo chmod 666 /dev/net/tun`
- `ifconfig` — используется `pytap3`: `sudo apt install net-tools`
- `ip` — используется для маршрутов: `sudo apt install iproute2`
- `ping` — опционально, для проверки занятости IP.

Отсутствие утилит проверяется при запуске (`check_platform_support()`)
и приводит к `PlatformError` с подсказкой.

## Ограничения

- Имя TUN-интерфейса на Linux не должно быть длиннее **15 символов**
  (`IFNAMSIZ - 1`). Более длинное имя даст `TunError` ещё до создания
  адаптера.
- `max_message` ограничен **1100 байтами** сверху — из-за MTU туннеля.
- `chat_port` и `serve_port` должны быть свободны. Если порт занят,
  `run_server` / `run_client` выбрасывают `PortInUseError` с подсказкой,
  какая команда (`netstat` / `ss`) поможет найти виновника.

## Права администратора

Если процесс запущен без нужных прав, `require_admin()` перезапускает его:

- на Windows — через UAC (`ShellExecuteW` с `"runas"`);
- на Linux/macOS — через `sudo -E`.

Управление не возвращается: функция либо завершает текущий процесс
(`SystemExit(0)`), либо выбрасывает `PrivilegesError`.

См. также: [Быстрый старт](Quickstart) · [Конфигурация](Configuration)