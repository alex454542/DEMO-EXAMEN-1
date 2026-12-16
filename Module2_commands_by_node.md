# Модуль 2 (ДЭ 09.02.06-1-2026) — команды по узлам

Источник: практикум «Сетевое и системное администрирование. Подготовка к ДЭ 09.02.06-1-2026».

В стенде Модуля 2 уже преднастроены: IP-адреса, NAT, туннель, OSPF, пользователи sshuser / net_admin, SSH на порту 2026, DHCP, DNS. У HQ-SRV два дополнительных диска по 1 ГБ. Доп. образ `Additional.iso` монтируется обычно как `/dev/sr0`.

Адреса: ISP 172.16.1.1 (к HQ) и 172.16.2.1 (к BR); HQ-RTR 172.16.1.2; BR-RTR 172.16.2.2; HQ-SRV 192.168.100.2; HQ-CLI 192.168.200.0/24 (DHCP); BR-SRV 192.168.0.2.

Порядок: сначала Samba DC (BR-SRV) → ввод HQ-CLI в домен → RAID/NFS → chrony → ansible → docker → web на HQ-SRV → проброс портов → nginx → аутентификация → Яндекс Браузер.

---

## 1. BR-SRV

### 1.1 Samba DC (домен au-team.irpo)
```bash
apt-get update && apt-get install -y task-samba-dc

# остановить конфликтующие службы
for service in smb nmb krb5kdc slapd bind; do
  systemctl disable $service
  systemctl stop $service
done

# очистить старые базы и конфигурацию
rm -f /etc/samba/smb.conf
rm -rf /var/lib/samba /var/cache/samba
mkdir -p /var/lib/samba/sysvol
```
Развёртывание домена (интерактивно, на всё Enter, кроме пароля администратора, например `P@ssw0rd`; в DNS forwarder укажите внешний DNS, например 77.88.8.7):
```bash
samba-tool domain provision
```
Неинтерактивный вариант (то же самое):
```bash
samba-tool domain provision --realm=au-team.irpo --domain=au-team \
  --adminpass='P@ssw0rd' --dns-backend=SAMBA_INTERNAL --server-role=dc \
  --option="dns forwarder=77.88.8.7"
```
Дальше:
```bash
cp /var/lib/samba/private/krb5.conf /etc/krb5.conf
systemctl enable --now samba
```
Проверка (в `/etc/resolv.conf` должен быть `nameserver 127.0.0.1`):
```bash
samba-tool domain info 127.0.0.1
kinit administrator@AU-TEAM.IRPO
klist
host -t SRV _kerberos._udp.au-team.irpo
```

### 1.2 Пользователи hquser1–5 и группа hq
```bash
samba-tool group add hq
for i in 1 2 3 4 5; do
  samba-tool user add hquser$i 'P@ssw0rd'
  samba-tool user setexpiry hquser$i --noexpiry
  samba-tool group addmembers "hq" hquser$i
done
samba-tool group list
samba-tool group listmembers hq
```

### 1.3 Ansible
```bash
apt-get update && apt-get install -y ansible sshpass python3-module-pip
pip3 install ansible-pylibssh --break-system-packages
ansible-galaxy collection install ansible.netcommon
ansible-galaxy collection install cisco.ios
```
Инвентарь `/etc/ansible/hosts` (в книге дан скриншотом; ниже типовой вариант — подставьте свои имена, адреса и учётные данные HQ-CLI):
```ini
[servers]
hq-srv ansible_host=192.168.100.2 ansible_port=2026 ansible_user=sshuser ansible_password=P@ssw0rd
hq-cli ansible_host=192.168.200.2 ansible_user=<локальный_пользователь> ansible_password=<пароль>

[routers]
hq-rtr ansible_host=192.168.100.1
br-rtr ansible_host=192.168.0.1

[routers:vars]
ansible_connection=ansible.netcommon.network_cli
ansible_network_os=cisco.ios.ios
ansible_network_cli_ssh_type=libssh
ansible_user=net_admin
ansible_password=P@ssw0rd
```
`/etc/ansible/ansible.cfg` (тоже скриншот в книге; типовой минимум):
```ini
[defaults]
inventory = /etc/ansible/hosts
host_key_checking = False
interpreter_python = auto_silent
deprecation_warnings = False
```
Проверка (все должны ответить `pong`):
```bash
ansible all -m ping
```
Для маршрутизаторов нужно на них самих (HQ-RTR и BR-RTR) разрешить SSH: см. разделы 5 и 6 (`security none`).

### 1.4 Веб-приложение testapp в Docker
```bash
apt-get install -y docker-engine docker-compose-v2
systemctl enable --now docker.service
mount /dev/sr0 /mnt
docker load < /mnt/docker/site_latest.tar
docker load < /mnt/docker/mariadb_latest.tar
docker images           # посмотреть точные имена образов
cat /mnt/docker/readme.txt   # список переменных окружения
```
Файл `compose.yaml` (в книге дан скриншотом; шаблон по условиям задания — имена переменных и внутренний порт сверьте с readme.txt):
```yaml
services:
  db:
    image: mariadb:latest
    container_name: db
    restart: always
    environment:
      MARIADB_DATABASE: appdb_maria
      MARIADB_USER: webapp
      MARIADB_PASSWORD: P@ss2026-db
      MARIADB_ROOT_PASSWORD: P@ss2026-db
    volumes:
      - db_data:/var/lib/mysql
  testapp:
    image: site:latest
    container_name: testapp
    restart: always
    depends_on:
      - db
    ports:
      - "8080:8000"          # внутренний порт приложения — из readme.txt
    environment:
      DB_TYPE: maria
      DB_HOST: db
      DB_PORT: 3306
      DB_NAME: appdb_maria
      DB_USER: webapp
      DB_PASS: P@ss2026-db
volumes:
  db_data:
```
```bash
docker compose up -d
docker compose ps
```
`restart: always` обеспечивает работу после перезапуска узла и контейнеров. Проверка с HQ-CLI в браузере: `http://192.168.0.2:8080`.

---

## 2. HQ-CLI

### 2.1 Ввод в домен
DNS-сервером на клиенте должен быть BR-SRV (192.168.0.2). Проверьте: `host au-team.irpo`.
```bash
apt-get update && apt-get install -y task-auth-ad-sssd
```
Далее в ЦУС: Пользователи → Аутентификация → Домен Active Directory; заполнить Домен, Рабочая группа, Имя компьютера; выбрать SSSD; Применить; ввести Administrator и пароль. После успеха перезагрузить:
```bash
reboot
```
Права sudo для группы hq (только cat, grep, id):
```bash
apt-get install -y libnss-role
control libnss-role           # должен быть enabled
roleadd hq wheel              # доменная группа hq → локальная wheel
visudo
```
В sudoers (в книге скриншотом; типовой вариант): закомментировать строку `WHEEL_USERS ALL=(ALL:ALL) ALL` и добавить
```
WHEEL_USERS ALL=(ALL:ALL) /bin/cat, /bin/grep, /usr/bin/id
```
Пути проверьте через `which cat grep id`.

Проверка: войти как `hquser1`, затем `sudo cat /etc/shadow`, `sudo id` — работает; `sudo ls` — отказ.

### 2.2 NFS-клиент
```bash
apt-get install -y nfs-utils nfs-clients
mkdir /mnt/nfs
chmod -R 777 /mnt/nfs
echo "192.168.100.2:/raid/nfs /mnt/nfs nfs defaults 0 0" >> /etc/fstab
mount -av
touch /mnt/nfs/test     # проверка записи; файл должен появиться на HQ-SRV в /raid/nfs
```

### 2.3 Chrony-клиент
В `/etc/chrony.conf` добавить:
```
server 172.16.1.1 iburst
```
```bash
systemctl restart chronyd
chronyc sources
```

### 2.4 /etc/hosts для проверки reverse proxy
(в DNS домена Samba нет нужных записей, поэтому)
```
172.16.1.1 web.au-team.irpo docker.au-team.irpo
```

### 2.5 Яндекс Браузер
```bash
apt-get install -y yandex-browser-stable
```
(или через Центр приложений).

---

## 3. HQ-SRV

### 3.1 RAID 0 на /dev/md0, монтирование в /raid
```bash
lsblk                                   # найти два диска по 1 ГБ (например sdb, sdc)
apt-get install -y mdadm
mdadm --create --verbose /dev/md0 -l 0 -n 2 /dev/sdb /dev/sdc
mdadm --detail --scan --verbose | tee -a /etc/mdadm.conf
mkfs.ext4 /dev/md0
mkdir /raid
echo "/dev/md0 /raid ext4 defaults 0 0" >> /etc/fstab
mount -av
lsblk; blkid; df -h
```
Если задание требует именно раздел: создайте раздел (`parted /dev/md0 mklabel gpt mkpart primary ext4 0% 100%`), и форматируйте/монтируйте `/dev/md0p1`.

### 3.2 NFS-сервер
```bash
apt-get install -y nfs-server nfs-utils
mkdir /raid/nfs
chmod 777 /raid/nfs
echo "/raid/nfs 192.168.200.0/24(rw,no_root_squash)" >> /etc/exports
systemctl enable --now nfs-server
exportfs -ra
```
Параметры для отчёта: общий ресурс `/raid/nfs`, клиентская сеть 192.168.200.0/24, `rw`, `no_root_squash`.

### 3.3 Chrony-клиент
В `/etc/chrony.conf`: `server 172.16.1.1 iburst`
```bash
systemctl restart chronyd
chronyc sources
```

### 3.4 Веб-приложение (Apache + MariaDB)
```bash
apt-get install -y lamp-server
mount /dev/sr0 /mnt
cp /mnt/web/index.php /var/www/html/
cp -r /mnt/web/images /var/www/html/
rm -f /var/www/html/index.html           # если есть стандартная заглушка
systemctl enable --now mariadb
mariadb -u root
```
В консоли MariaDB:
```sql
CREATE DATABASE webdb;
CREATE USER 'web'@'localhost' IDENTIFIED BY 'P@ssw0rd';
GRANT ALL PRIVILEGES ON webdb.* TO 'web'@'localhost' WITH GRANT OPTION;
EXIT;
```
Импорт дампа:
```bash
cp /mnt/web/dump.sql ./
mariadb -u web -p -D webdb < dump.sql
# если dump.sql в UTF-16:
iconv -f UTF-16LE -t UTF-8 dump.sql -o dump_new.sql
mariadb -u web -p -D webdb < dump_new.sql
```
В `/var/www/html/index.php` указать: БД `webdb`, пользователь `web`, пароль `P@ssw0rd`, хост `localhost`.
```bash
systemctl enable --now httpd2
```
Проверка с HQ-CLI в браузере: `http://192.168.100.2`.

---

## 4. ISP

### 4.1 Chrony-сервер (stratum 5)
`/etc/chrony.conf` (в книге скриншот; типовой вариант):
```
server <вышестоящий_ntp, на выбор, напр. ntp1.vniiftri.ru> iburst
local stratum 5
allow 172.16.1.0/28
allow 172.16.2.0/28
```
```bash
systemctl restart chronyd
chronyc sources
chronyc tracking
```

### 4.2 Nginx — обратный прокси
```bash
apt-get install -y nginx
```
`/etc/nginx/sites-available.d/default.conf` (в книге скриншот; вариант по условиям задания):
```nginx
server {
    listen 80;
    server_name web.au-team.irpo;
    location / {
        proxy_pass http://172.16.1.2:8080;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
server {
    listen 80;
    server_name docker.au-team.irpo;
    location / {
        proxy_pass http://172.16.2.2:8080;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```
```bash
ln -s /etc/nginx/sites-available.d/default.conf /etc/nginx/sites-enabled.d/
nginx -t
systemctl enable --now nginx
```

### 4.3 Web-аутентификация для web.au-team.irpo
```bash
apt-get install -y apache2
htpasswd -c /etc/nginx/.htpasswd WEB       # пароль P@ssw0rd
```
В server-блок `web.au-team.irpo` добавить:
```nginx
    auth_basic "Authorized access";
    auth_basic_user_file /etc/nginx/.htpasswd;
```
```bash
nginx -t
systemctl restart nginx
```
Проверка на HQ-CLI: `http://web.au-team.irpo` запрашивает логин WEB / P@ssw0rd; `http://docker.au-team.irpo` открывается без запроса.

---

## 5. HQ-RTR (EcoRouterOS)

```
enable
configure terminal
! SSH для ansible (только для экзамена, в проде не рекомендуется)
security none
! проброс портов
ip nat source static tcp 192.168.100.2 80 172.16.1.2 8080
ip nat source static tcp 192.168.100.2 2026 172.16.1.2 2026
write memory
```
Проверка: `show ip nat translations`; с ISP — `curl http://172.16.1.2:8080`, `ssh -p 2026 sshuser@172.16.1.2`.

*(NTP на HQ-RTR по заданию не требуется.)*

---

## 6. BR-RTR (EcoRouterOS)

```
enable
configure terminal
security none
ntp server 172.16.2.1
ip nat source static tcp 192.168.0.2 8080 172.16.2.2 8080
ip nat source static tcp 192.168.0.2 2026 172.16.2.2 2026
write memory
```
Проверка: `show ntp status`, `show ip nat translations`; с ISP — `curl http://172.16.2.2:8080`, `ssh -p 2026 sshuser@172.16.2.2`.
