| № | Название |
| - | - |
| 0 | [Введение](00_introduction.md) |
| 1 | Установка ОС |
| 2 | [TLS сертификат](02_tls_cert.md) |
| 3 | [NAT64](03_nat64.md) |
| 4 | [DNS64](04_dns64.md) |
| 5 | [VPN](05_vpn.md) |

# Установка ОС
> [!NOTE]
> Здесь я настрою свой сервер с нуля. С одной стороны, этот раздел вам скорее всего не нужен, так как рабочая машина у вас уже наверняка есть (даже если и нету, то процесс будет отличаться из-за иной конфигурации железа). С другой - здесь я создам чистое и предпопределённое окружение, которое буду предполагать в следующих. Если вам интересно только оно - [пропустите установку ОС](#настройка-сети). Если вы готовы адаптировать мои команды и файлы конфигурации - пропустите этот раздел полностью.

# Перед запуском
В качестве дистрибутива я выбрал Arch - мне нравится его DIY идеология и остутствие всего, что не нужно явно. Текущий раздел по большей части основан на [официальной инструкции](https://wiki.archlinux.org/title/Installation_guide), но с адаптацией под моё "железо" и удалением всего ненужного.

На моём сервере, кроме описанной во [вступлении](./00_introduction.md#что-имеется) сети, имеется 30ГБ диска, 2ГБ оперативной памяти и прямой доступ к UEFI.

Скачиваем, записываем и запускаемся с установочного диска. 

## Настройка диска
Для запуска через UEFI нужен небольшой FAT32 раздел, на котором будут храниться ядро Linux и его загрузочные образы. Всё оставшееся место доступно для использования. Я использую BTRFS: он современный и поддерживает создание подтомов, не имеющих фиксированного размера, но при этом подключаемых как настоящий раздел. Я создам два - для корня и swapfile.

### Разметка
<table>
  <tr>
    <th>Размер</th>
    <th>FS</th>
    <th>Подраздел</th>
    <th>mount</th>
  </tr>
  <tr>
    <td>256МиБ</td>
    <td>FAT32</td>
    <td></td>
    <td><code>/boot</code></td>
  </tr>
  <tr>
    <td rowspan="2">Остаток</td>
    <td rowspan="2">BTRFS</td>
    <td>sv_root</td>
    <td><code>/</code></td>
  </tr>
  <tr>
    <td>sv_swap</td>
    <td><code>/swap</code></td>
  </tr>
</table>

Запустим разметку и очистим диск: 
```bash
fdisk /dev/sda
g
```
Создадим раздел для запуска (здесь и далее пустые строки - Enter без ввода):
```bash
n


+256M
t

1
```
И основной раздел:
```bash
n



```
> Проверим:
> ```bash
> p
> ```
> Получится примерно такая разметка:
> ```
> Disk /dev/sda: 30 GiB, 32212254720 bytes, 62914560 sectors
> Disk model: Virtual disk
> Units: sectors of 1 * 512 = 512 bytes
> Sector size (logical/physical): 512 bytes / 512 bytes
> I/O size (minimum/optimal): 512 bytes / 512 bytes
> Disklabel type: gpt
> Disk identifier: 01A21EF9-BB19-7A79-B9EB-BEC6F14CBFFA
> 
> Device      Start      End  Sectors  Size Type
> /dev/sda1      34   524287   524254  256M EFI System
> /dev/sda2  524288 62912511 62388224 29.7G Linux filesystem
> ```
Запишем разметку и выйдем:
```bash
w
```

### Подключение
Отформатируем оба раздела:
```bash
mkfs.fat -F 32 /dev/sda1
mkfs.btrfs /dev/sda2
```
Временно подключим BTRFS и создадим подтома:
```bash
mount /dev/sda2 /mnt
btrfs subvolume create /mnt/sv_root
btrfs subvolume create /mnt/sv_swap
umount /mnt
```
Подключим наш корень `/`:
```bash
mount /dev/sda2 /mnt -o subvol=sv_root
```
Затем `/boot`:
```bash
mkdir /mnt/boot
mount /dev/sda1 /mnt/boot
```
И `/swap`:
```bash
mkdir /mnt/swap
mount /dev/sda2 /mnt/swap -o subvol=sv_swap
```
Создадим swapfile на 2ГиБ:
```bash
btrfs filesystem mkswapfile --size 2g --uuid clear /mnt/swap/swapfile
swapon /mnt/swap/swapfile
```

## Первичные пакеты
Для первичной установки нужен выход в сеть, IPv4 будет достаточно:
```bash
ip addr add 4A.4B.4C.171/24 dev ens192
ip route add default via 4A.4B.4C.1
```

Нам понадобятся следующие пакеты для:
* Загрузки
  * `linux-lts` - ядро Linux. LTS вместо актуальной для одного будущего пакета
  * `systemd` - менеждер "всего"
* Настройки
  * `bash` - командная оболочка
  * `coreutils` - базовые команды типа `cat`, `ls` и других
  * `nano` - текстовый редактор
* Выхода в сеть
  * (`systemd` уже предоставляет сервисы сети `systemd-networkd` и `systemd-resolved`)
  * `nftables` - firewall. Ставим сразу, потому-что настроить надо до выхода в сеть
* Установки пакетов
  * `pacman` - менеждер пакетов
  * `archlinux-keyring` - ключи для скачивания пакетов
* Необязательно, но полезно
  * `intel-ucode` - обновления микрокода для процессоров Intel (у меня на сервере такой). Там есть обновления безопасности
  * `btrfs-progs` - утилиты для работы с BTRFS. Если что-то случится с диском, мы сможем починить его из загрузочного образа

Установим всё это:
```bash
pacstrap -K /mnt linux-lts systemd bash coreutils nano nftables pacman archlinux-keyring intel-ucode btrfs-progs
```

## Завершение настройки
Запишем разметку диска в установленную систему:
```bash
genfstab -U /mnt >> /mnt/etc/fstab
```

Зададим пароль для root:
```bash
arch-chroot -S /mnt
passwd
$ПАРОЛЬ$
$ПАРОЛЬ$
exit
```

Перезагрузимся:
```bash
reboot
```

## Настройка загрузки
Зайдём в UEFI Shell. Наш `/boot` раздел доступен ему как `fs0:\`, где находятся:
* `vmlinuz-linux-lts` - ядро Linux
* `intel-ucode.img` - образ с обновлениями микрокода
* `initramfs-linux-lts.img` - загрузочный образ

Для загрузки ядро должно:
* Загрузить оба образа
* Подключить `\`, которым у нас является подраздел `sv_root` на `/dev/sda2`
* Запустить systemd, который находится по пути `/usr/lib/systemd/systemd`

Итоговый запуск будет: `fs0:\vmlinuz-linux` с аргументами `initrd=\intel-ucode.img initrd=\initramfs-linux-lts.img root=/dev/sda2 rootflags=subvol=sv_root init=/usr/lib/systemd/systemd`

Создадим временный файл только с аргументами:
```bash
edit fs0:\args.txt
```
Создадим запись для загрузки:
```bash
bcfg boot add 0 fs0:\vmlinuz-linux-lts "Arch Linux"
bcfg boot -opt 0 fs0:\args.txt
```
> Проверим новую запись:
> ```bash
> bcfg boot dump -v -b
> ```
Удалим файл с параметрами (он нужен был только для передачи данных):
```bash
del fs0:\args.txt
```
Перезагрузимся:
```bash
exit
```

# Настройка сети
Назначим нашему серверу единственный IPv4 адрес и нулевой адрес IPv6 подсети `6A:6B:6C:6D::` - в IPv6 он зарезервирован не под саму сеть, а под маршрутизатор этой сети ([RFC 4291, 2.6.1](https://www.rfc-editor.org/info/rfc4291/#section-2.6.1)), коим наш сервер скоро будет являться.

## firewall

Настроим firewall. Запретим весь входящий трафик, кроме:
* Трафика по loopback интерфайсу - внутри сервера "все свои"
* Связанного с нашим исходящим - например ответные TCP пакеты
* ICMP - полезно для IPv4 (пинг например), обязательно для IPv6

Настроим в `/etc/nftables.conf`:
```hcl
# Удаляем старые настройки при применении этого файла
flush ruleset

table inet filter {
    chain input {
        # Фильтруем входящий трафик
        type filter hook input priority filter
        # По умолчанию блокируем
        policy drop
        # Разрешаем loopback
        iifname "lo" accept
        # Разрешаем связанные
        ct state established,related accept
        # Разрешаем ICMP
        ip protocol icmp accept
        ip6 nexthdr icmpv6 accept
    }
}
```

Запустим `nftables`:
```bash
systemctl enable --now nftables
```

## Подключение
Сконфигурируем сетевой интерфейс в 
`/etc/systemd/network/10-interface.network`, где также проришем DNS сервера:
```ini
[Match]
Name=ens192

[Network]
# IPv4
Address=4A.4B.4C.171/24
Gateway=4A.4B.4C.1
# IPv6
Address=6A:6B:6C:6D::/64
Gateway=fe80::1
# DNS IPv6 (Google + Cloudflare)
DNS=2001:4860:4860::8888
DNS=2606:4700:4700::1111
# DNS IPv4
DNS=8.8.8.8
DNS=1.1.1.1
```
Включим службы сети:
```
systemctl enable --now systemd-networkd systemd-resolved
```
`systemd-resolved` объединяет и кэширует все внешние DNS сервера локально и поддерживает соответствующую конфигурацию `resolv.conf`. Подключим её:
```
ln -sf /run/systemd/resolve/stub-resolv.conf /etc/resolv.conf
```

> Проверим сеть обновлением списка пакетов:
> ```bash
> pacman -Syu
> ```

# SSH сервер
Настроим SSH+SFTP сервер на вход к `root` (вообще так делать не рекомендуют, ну и ладно) только по ключу. Установим:
```bash
pacman -S openssh
```

Настроим его в `/etc/ssh/sshd_config`:
```
# Вход только по ключу
PermitRootLogin prohibit-password
PubkeyAuthentication yes
PasswordAuthentication no
KbdInteractiveAuthentication no
UsePAM no
# Доступ к файлам SFTP
Subsystem sftp /usr/lib/ssh/sftp-server
```

Разрешим 22 порт в `/etc/nftables.conf`:
```patch
    chain input {
        ...
+       tcp dport 22 accept
    }
```
Применим изменения:
```
systemctl enable --now sshd
nft -f /etc/nftables.conf
```

> Подключимся к серверу: на клиенте создадим ключ командой `ssh-keygen` и добавим его публичную часть (в `.pub`) на сервер в файл `~/.ssh/authorized_keys`
>
> Подключимся:
> ```bash
> ssh root@4A.4B.4C.171 -i $ПРИВАТНЫЙ_КЛЮЧ$
> ```

# AUR помощник
В будущем нам понадобятся пакеты, которых нет в официальном репозитории Arch, но есть в пользовательских git-репозиториях в виде исходного кода и скриптов сборки. Установим пакеты:
```bash
pacman -S git base-devel
```

Группа пользователей `wheel` создана специально для того, чтобы выдавать пользователям право на использование `sudo`, но в Arch это право по умолчанию не выдано самой группе. Выдадим через `/etc/sudoers`:
```patch
-#%wheel ALL=(ALL:ALL) ALL
+%wheel ALL=(ALL:ALL) ALL
```

Сборка пакетов запрещена от `root`, поэтому создадим пользователя `builder` с паролем:
```
useradd -m -G wheel builder
passwd builder
```

A затем установим популярный AUR помощник, `yay`, от его имени:
```
sudo -su builder
cd ~
git clone https://aur.archlinux.org/yay.git
cd yay
makepkg -si
cd ..
rm -rf yay
exit
```
