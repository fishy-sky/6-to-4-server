| № | Название |
| - | - |
| 0 | [Введение](00_introduction.md) |
| 1 | [Установка ОС](01_install_os.md) |
| 2 | [TLS сертификат](02_tls_cert.md) |
| 3 | [NAT64](03_nat64.md) |
| 4 | [DNS64](04_dns64.md) |
| 5 | VPN |

# VPN
> [!NOTE]
> Настройка VPN для маршрутизации IPv6 подсетей из нашей сети.

[VPN](https://www.wikipedia.org/wiki/VPN) - принцип расширения и маршрутизации локальной сети через глобальную. Трафик сетевого уровня оборачивается клиентом в протокол, передаётся серверу, который достаёт неизменные IP пакеты и маршрутизирует их как обычно.

Наш случай - передача IPv6 трафик поверх IPv4, является именно им. Для большей гибкости передачу пакетов и их обработку настроим отдельно. Также будем различать пользователей, выдавая каждому отдельную, меньшую подсеть из нашей `/64`.

# Транспорт
В качестве транспорта будем использовать Cloak - он оборачивает произвольные данные в безопасный туннель, извне выглядящий как обычное HTTPS соединение. Если попытается подключиться иное лицо, то его прозрачно перенаправит на другой сайт (выберите какой-нибудь).

Скачаем [последний релиз](https://github.com/cbeuw/Cloak/releases) сервера и распакуем:
```bash
mkdir /opt/cloak
curl https://github.com/cbeuw/Cloak/releases/download/v2.12.0/ck-server-linux-amd64-v2.12.0 -L --output /opt/cloak/ck-server
chmod +x /opt/cloak/ck-server
```

## Проверка

Сгенерируем пару ключей (запомните вывод: `$ПУБЛИЧНЫЙ$,$ПРИВАТНЫЙ$`):
```bash
./ck-server -k
```
И одного пользователя:
```bash
./ck-server -u
```

Создадим простую конфигурацию `/opt/cloak/ck-server.json`:
```json
{
  "ProxyBook": {
    "test": [
      "udp",
      "[::1]:9000"
    ]
  },
  "BindAddr": [
    ":443"
  ],
  "BypassUID": [
    "$ПОЛЬЗОВАТЕЛЬ$"
  ],
  "RedirAddr": "$ДОМЕН$",
  "PrivateKey": "$ПРИВАТНЫЙ$"
}
```
Запустим сервер и `netcat` в разных терминалах:
```bash
./ck-server -c ck-server.json
nc -6lvn ::1 9000
```

На клиенте аналогичным образом установим `ck-client` и создадим конфигурацию `ck-client.json`:
```json
{
  "Transport": "direct",
  "ProxyMethod": "test",
  "EncryptionMethod": "aes-gcm",
  "UID": "$ПОЛЬЗОВАТЕЛЬ$",
  "PublicKey": "$ПУБЛИЧНЫЙ$",
  "ServerName": "$ДОМЕН$",
  "NumConn": 2,
  "BrowserSig": "chrome",
  "StreamTimeout": 300
}
```
Запустим клиент и `netcat` в разных терминалах:
```json
./ck-client -c ck-client.json -s 4A.4B.4C.171 -l 9000
nc -vn 127.0.0.1 9000
```

Проверьте доставку сообщений, закройте все четыре программы и удалите файлы конфигурации.

## Передача IP трафика

Сгенерируем пару ключей (запомните вывод: `$ПУБЛИЧНЫЙ$,$ПРИВАТНЫЙ$`):
```bash
./ck-server -k
```

Создадим пустую конфигурацию `/opt/cloak/ck-server.json`:
```json
{
  "ProxyBook": {
  },
  "BindAddr": [
    ":443"
  ],
  "BypassUID": [
  ],
  "RedirAddr": "$ДОМЕН$",
  "PrivateKey": "$ПРИВАТНЫЙ$"
}
```

Создадим systemd сервис для `ck-server` в файле `/opt/cloak/ck-server.service`:
```ini
[Unit]
Description=Cloak Server
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
User=root
Group=root
WorkingDirectory=/opt/cloak
ExecStart=/opt/cloak/ck-server -c /opt/cloak/ck-server.json
Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
```
Включим и запустим его:
```bash
systemctl enable --now /opt/cloak/ck-server.service
```

Как было сказано ранее, cloak перенаправляет невалидные запросы на выбранный домен. Чтобы поведение на 80 и 443 портах было однородно, добавим такое же перенаправление в `/etc/nginx/nginx.conf`:
```patch
http {
+   proxy_pass_header Server;
+   proxy_pass_header Date;
    server {
        ...
+       location / {
+           proxy_pass http://dl.google.com;
+       }
    }
    server {
        ...
+       location / {
+           proxy_pass http://dl.google.com;
+       }
    }
}
```
И перезапустим его.

`socat` (`so`cket `cat`) - утилита, способная перенаправлять различные данные, в том числе пакеты с сетевого интерфейса, в сокеты:
```bash
pacman -S socat
```

## Подключение одного пользователя (сервер)

Сгенерируем ID одного пользователя:
```bash
./ck-server -u
```
И придумаем название его подключения (до 12 ASCII символов, кроме верхнего регистра). Также выделим свободный порт. Обновим конфигурацию сервера `ck-server.json`:
```patch
  "ProxyBook": {
+   "$ПОДКЛЮЧЕНИЕ$": [
+     "udp",
+     "[::1]:$ПОРТ_СЕРВЕР$"
+   ]
  },
  "BypassUID": [
+   "$ПОЛЬЗОВАТЕЛЬ$"
  ],
```
И перезапустим сервис:
```bash
systemctl restart ck-service
```

Создадим TUN интерфейс с выдуманным именем и свободной подсетью. Создадим `/etc/systemd/network/50-$СЕТЕВОЙ_ИНТЕРФЕЙС$.netdev`:
```ini
[NetDev]
Name=$СЕТЕВОЙ_ИНТЕРФЕЙС$
Kind=tun

[Tun]
PacketInfo=no
```
А также `/etc/systemd/network/50-$СЕТЕВОЙ_ИНТЕРФЕЙС$.network`:
```ini
[Match]
Name=$СЕТЕВОЙ_ИНТЕРФЕЙС$

[Network]
ConfigureWithoutCarrier=yes

[Route]
Destination=$ПОДСЕТЬ$
```

Подключим этот интерфейс:
```bash
networkctl reload
```

Создадим systemd сервис, зависящий от этого устройства, и переводящий пакеты в UDP соединение cloak в файле `/opt/cloak/socat-$СЕТЕВОЙ_ИНТЕРФЕЙС$.service`:
```ini
[Unit]
Description=Forward TUN '$СЕТЕВОЙ_ИНТЕРФЕЙС$' to cloak
BindsTo=sys-subsystem-net-devices-$СЕТЕВОЙ_ИНТЕРФЕЙС$.device
After=sys-subsystem-net-devices-$СЕТЕВОЙ_ИНТЕРФЕЙС$.device systemd-networkd.service

[Service]
Type=simple
ExecStart=/usr/bin/socat UDP6-LISTEN:$ПОРТ_СЕРВЕР$,bind=[::1],reuseaddr TUN,tun-name=$СЕТЕВОЙ_ИНТЕРФЕЙС$,iff-no-pi
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
```
И запустим его:
```bash
systemctl enable --now /opt/cloak/socat-$СЕТЕВОЙ_ИНТЕРФЕЙС$.service
```

## Подключение одного пользователя (клиент)
> [!WARNING]
> Этот раздел, хоть и повторяем, ещё сыроват.

Конфигурация клиента `ck-client.json`:
```json
{
  "Transport": "direct",
  "ProxyMethod": "$ПОДКЛЮЧЕНИЕ$",
  "EncryptionMethod": "aes-gcm",
  "UID": "$ПОЛЬЗОВАТЕЛЬ$",
  "PublicKey": "$ПУБЛИЧНЫЙ$",
  "ServerName": "$ДОМЕН$",
  "NumConn": 2,
  "BrowserSig": "chrome",
  "StreamTimeout": 300
}
```

Запустим туннель и виртуальный интерфейс в разных терминалах:
```bash
./ck-client -c ck-client.json -s 4A.4B.4C.171 -l 9000 -u
socat TUN,tun-name=tun-cloak,iff-no-pi,up UDP4:127.0.0.1:9000
```

Настроим созданный `socat` интерфейс. Самый простой вариант - выбрать произвольный адрес в выделенной подсети (но можно и настроить сложную маршрутизацию и передать адреса кому-то дальше по сети):
```bash
ip link set dev tun-cloak mtu 1350
ip addr add $АДРЕС_В_ПОДСЕТИ$ dev tun-cloak
ip -6 route add default dev tun-cloak
```

Чтобы наш IPv6 использовался системой по умолчанию, можно оставить `route` только до IPv4 нашего сервера:

`ip route`:
```
$ШЛЮЗ_ТЕКУЩЕЙ_СЕТИ$ dev eth0 scope link
4A.4B.4C.171 via $ШЛЮЗ_ТЕКУЩЕЙ_СЕТИ$ dev eth0
```

`ip -6 route`:
```
default dev tun-cloak metric 1024 pref medium
```

А также добавить наш сервер в `/etc/resolv.conf`:
```
nameserver 6A:6B:6C:6D::
```

Теперь клиентские приложения, запрашивая домены, будут получать только IPv6 адреса, и всё уйдет в наш VPN. Если какие-то приложения имеют прибитые гвоздями IPv4 адреса, то можно поднять на клиенте Stateless NAT64 в обратную сторону - такая схема называется 464XLAT и описана в [RFC 6877](https://www.rfc-editor.org/info/rfc6877/).
