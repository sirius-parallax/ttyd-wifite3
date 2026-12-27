m# ttyd Web Terminal с сохранением сессии

Веб-терминал на базе [ttyd](https://github.com/tsl0922/ttyd) для запуска CLI-утилит в браузере с гарантированным сохранением сессии. Процесс не перезапускается при обновлении страницы или переподключении клиента.

## 🚀 Особенности

- ✅ Запуск любой CLI-утилиты через веб-браузер
- ✅ **Сохранение сессии** при обновлении страницы (процесс работает в фоне через `tmux`)
- ✅ Автоматический запуск и восстановление через `systemd`
- ✅ Поддержка архитектур ARM64 (aarch64) и x86_64
- ✅ Встроенная поддержка базовой HTTP-аутентификации

## 📋 Требования

- ОС: Linux (протестировано на Debian/Ubuntu/Kali)
- Права: `root` или доступ через `sudo`
- Установленные пакеты: `git`, `build-essential`, `tmux`

---

## ⚙️ Установка и настройка

### Шаг 1: Установка зависимостей для сборки

Установите необходимые библиотеки и инструменты для компиляции `ttyd`, а также `tmux` для управления сессиями:

```bash
apt update
apt install -y build-essential cmake libssl-dev libjson-c-dev zlib1g-dev libuv1-dev libwebsockets-dev tmux git
```

### Шаг 2: Сборка и установка ttyd

Собираем актуальную версию из исходного кода (это гарантирует совместимость с ARM-устройствами, такими как NanoPi, Raspberry Pi и др.):

```bash
cd ~
git clone https://github.com/tsl0922/ttyd.git
cd ttyd
mkdir build && cd build
cmake ..
make
make install
```

Проверьте успешность установки:
```bash
ttyd --version
```

### Шаг 3: Подготовка целевой утилиты

Убедитесь, что ваш исполняемый файл имеет права на выполнение. Замените путь на актуальный:

```bash
chmod +x /root/wifit3-linux-arm64
```

### Шаг 4: Создание systemd-сервиса

Создаем единый сервис, который сначала запускает утилиту в фоновой сессии `tmux`, а затем подключает к ней `ttyd`.

Скопируйте и выполните следующую команду целиком (она создаст файл сервиса):

```bash
cat > /etc/systemd/system/ttyd.service << 'EOF'
[Unit]
Description=ttyd with persistent CLI session
After=network.target

[Service]
Type=simple
# Ключевой параметр: systemd убивает только ttyd, не трогая фоновый tmux
KillMode=process

# 1. При старте убиваем старую сессию (если осталась) и создаем новую с вашей утилитой
ExecStartPre=/bin/bash -c '/usr/bin/tmux kill-session -t cli_session 2>/dev/null; /usr/bin/tmux new-session -d -s cli_session /root/wifit3-linux-arm64'

# 2. Запускаем ttyd и подключаем его к существующей сессии tmux
# Добавьте -c login:password перед --writable для включения авторизации
ExecStart=/usr/local/bin/ttyd -p 8080 --writable --check-origin=false /usr/bin/tmux attach -t cli_session

Restart=on-failure
RestartSec=5
WorkingDirectory=/root

[Install]
WantedBy=multi-user.target
EOF
```
> **⚠️ Важно:** Замените `/root/wifit3-linux-arm64` в строке `ExecStartPre` на реальный путь к вашей утилите или скрипту.

### Шаг 5: Активация и запуск сервиса

Примените изменения в systemd и запустите сервис:

```bash
systemctl daemon-reload
systemctl enable ttyd
systemctl start ttyd
```

Проверьте статус:
```bash
systemctl status ttyd
```

---

## 💻 Использование

### Доступ через браузер
Откройте в браузере адрес:
```text
http://<IP_ВАШЕГО_СЕРВЕРА>:8080
```
Попробуйте обновить страницу (F5) несколько раз. Утилита **не должна** перезапускаться, а интерфейс мгновенно подключится к текущему состоянию процесса.

### Управление сервисом
```bash
# Перезапустить (утилита также перезапустится)
systemctl restart ttyd

# Остановить
systemctl stop ttyd

# Посмотреть логи в реальном времени
journalctl -u ttyd -f

# Посмотреть последние 50 строк логов
journalctl -u ttyd -n 50 --no-pager
```

### Прямой доступ к сессии через SSH
Если нужно подключиться к той же сессии напрямую из терминала (без браузера):
```bash
tmux attach -t cli_session
```
*Чтобы отключиться от сессии, не закрывая её, нажмите `Ctrl+B`, отпустите, затем нажмите `D`.*

---

## 🔒 Настройка безопасности

По умолчанию терминал открыт для всех в сети без пароля. Настоятельно рекомендуется ограничить доступ.

### Вариант 1: Добавление логина и пароля (Рекомендуется)
Отредактируйте файл сервиса:
```bash
nano /etc/systemd/system/ttyd.service
```
Найдите строку `ExecStart` и добавьте параметр `-c логин:пароль` (например, `admin:MySecretPass`):
```ini
ExecStart=/usr/local/bin/ttyd -p 8080 --writable --check-origin=false -c admin:MySecretPass /usr/bin/tmux attach -t cli_session
```
Примените изменения:
```bash
systemctl daemon-reload
systemctl restart ttyd
```

### Вариант 2: Ограничение доступа по IP (через iptables)
Если доступ нужен только из вашей локальной сети (например, `192.168.77.0/24`):

```bash
# Установить пакет для сохранения правил
apt install -y iptables-persistent

# Разрешить доступ к порту 8080 только из локальной подсети
iptables -I INPUT -p tcp --dport 8080 -s 192.168.77.0/24 -j ACCEPT

# Запретить доступ к порту 8080 отовсюду остальным
iptables -I INPUT -p tcp --dport 8080 -j DROP

# Сохранить правила
netfilter-persistent save
```
*(Замените `192.168.77.0/24` на вашу реальную подсеть).*

---

## 🔧 Как это работает (Архитектура)

1. **`tmux`** создает фоновую сессию (`cli_session`) с вашей утилитой при старте сервиса (`ExecStartPre`).
2. **`ttyd`** запускает веб-сервер и подключается к этой *уже существующей* сессии `tmux` (`ExecStart`).
3. При обновлении страницы в браузере или разрыве соединения `ttyd` просто отключается, но `tmux` продолжает работать в фоне.
4. Параметр `KillMode=process` гарантирует, что при остановке сервиса `systemd` убивает только процесс `ttyd`, оставляя `tmux` и вашу утилиту нетронутыми (до явного рестарта).

---

## 🐛 Устранение неполадок

| Проблема | Решение |
| :--- | :--- |
| **ttyd не запускается** | Проверьте логи: `journalctl -u ttyd -n 50 --no-pager` |
| **Не могу вводить команды в браузере** | Убедитесь, что в `ExecStart` присутствует флаг `--writable` |
| **Утилита завершается сразу после старта** | Проверьте права: `chmod +x /путь/к/утилите`. Убедитесь, что утилита не требует интерактивного ввода *до* своего основного цикла. |
| **Ошибка "command not found" для tmux** | Установите tmux: `apt install -y tmux` и проверьте путь: `which tmux` |
| **Сборка cmake падает с ошибкой "Could NOT find ..."** | Установите недостающую библиотеку: `apt install zlib1g-dev libuv1-dev libwebsockets-dev libjson-c-dev libssl-dev` |

---

## 📄 Лицензия и ссылки

- Данная инструкция предоставляется "как есть" (MIT).
- Оригинальный проект [ttyd](https://github.com/tsl0922/ttyd) распространяется под лицензией MIT.
- [Документация tmux](https://github.com/tmux/tmux/wiki)

> 💡 **Совет:** Если вы используете этот репозиторий для своего проекта, не забудьте заменить `/root/wifit3-linux-arm64` на путь к вашему исполняемому файлу в файле `ttyd.service`.
