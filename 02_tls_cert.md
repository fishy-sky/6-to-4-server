| № | Название |
| - | - |
| 0 | [Введение](00_introduction.md) |
| 1 | [Установка ОС](01_install_os.md) |
| 2 | TLS сертификат |
| 3 | [NAT64](03_nat64.md) |
| 4 | [DNS64](04_dns64.md) |
| 5 | [VPN](05_vpn.md) |

# TLS сертификат
> [!NOTE]
> Получение TLS сертификата по протоколу ACME через nginx.

В будущем нам понадобится [цифровой сертификат](https://wikipedia.org/wiki/Public_key_certificate), который позволит создавать защищённое соединение с нашим сервером (например по https). Обычно они [выдаются](https://wikipedia.org/wiki/Chain_of_trust) по официальному запросу [центрами сертификации](https://wikipedia.org/wiki/Certificate_authority) за приличную сумму, однако [Let's Encrypt](https://letsencrypt.org) выдает их бесплатно и автоматически, по [протоколу ACME](https://wikipedia.org/wiki/Automatic_Certificate_Management_Environment).

Когда ACME клиент запрашивает сертификат на IP адрес или доменное имя, ACME сервер, с целью подтвердить факт владения клиентом этого адреса или домена, запрашивает разместить на нём определённые файлы по фиксированному URL `/.well-known/acme-challenge/` по HTTP.

Получим сертификат на оба IP адреса сервера.

# Подготовка

Для получения сертификатов будем использовать `certbot`. Он умеет размещать ACME файлы сам, но в таком режиме он полностью занимает 80 порт только для этого, что неэффективно. Передадим эту зачаду серверу `nginx`, который в будущем можно настроить и для других целей. Установим пакеты:
```bash
pacman -S certbot nginx
```

Создадим директории, через которые certbot будет передавать файлы для nginx:
```bash
mkdir -p /var/www/certbot/4A.4B.4C.171
mkdir -p /var/www/certbot/6A:6B:6C:6D::
```

# nginx
Настроим nginx через `/etc/nginx/nginx.conf`:
```hcl
# Ограничение нагрузки
worker_processes 1;
events {
    worker_connections 1024;
}

http {
    # IPv4 сервер
    server {
        listen 4A.4B.4C.171:80;
        location /.well-known/acme-challenge/ {
            root /var/www/certbot/4A.4B.4C.171/;
        }
    }
    # IPv6 сервер
    server {
        listen [6A:6B:6C:6D::]:80;
        location /.well-known/acme-challenge/ {
            root /var/www/certbot/6A:6B:6C:6D::/;
        }
    }
}
```

И разрешим 80 порт в firewall (`/etc/nftables`):
```patch
-       tcp dport 22 accept
+       tcp dport {22,80} accept
```

Применим:
```
systemctl enable --now nginx
nft -f /etc/nftables.conf
```

> Проверим работу сервера. Установим HTTP клиент:
> ```bash
> pacman -S curl
> ```
> И сделаем запросы:
> ```bash
> curl http://4A.4B.4C.171 -I
> curl http://[6A:6B:6C:6D::] -I
> ```
> Должны получить 404 в обоих случаях.

# certbot
Для IP адресов можно получить только короткоживущие сертификаты. Получим оба командами (в первый раз будет нужно согласиться с условиями и создать аккаунт):
```bash
certbot certonly --webroot --webroot-path /var/www/certbot/4A.4B.4C.171/ --preferred-profile shortlived --ip-address 4A.4B.4C.171
certbot certonly --webroot --webroot-path /var/www/certbot/6A:6B:6C:6D::/ --preferred-profile shortlived --ip-address 6A:6B:6C:6D::
```
> Проверить наличие сертификатов (и путь до них) можно командой:
> ```bash
> certbot certificates
> ```

У всех сертификатов есть срок жизни (у нас они ещё и короткоживущие). Запустим сервис для их автоматического обновления:
```bash
systemctl enable --now certbot-renew.timer
```
