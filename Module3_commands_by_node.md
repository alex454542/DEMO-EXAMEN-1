# Модуль 3 (ДЭ 09.02.06-1-2026) — команды по узлам

Источник: практикум «Сетевое и системное администрирование. Подготовка к ДЭ 09.02.06-1-2026».

Задачи: импорт пользователей → ЦС с ГОСТ и HTTPS → IPsec-туннель → межсетевой экран → CUPS → rsyslog и ротация → мониторинг → ansible-инвентаризация → fail2ban → резервное копирование.

Адреса: HQ-SRV 192.168.100.2; BR-SRV 192.168.0.2; HQ-RTR 172.16.1.2 (туннель 10.10.10.1); BR-RTR 172.16.2.2 (туннель 10.10.10.2); ISP 172.16.1.1 / 172.16.2.1.

---

## 1. BR-SRV

### 1.1 Импорт пользователей из users.csv
(по книге выполняется на контроллере домена BR-SRV, проверка на HQ-CLI)
```bash
mount /dev/sr0 /mnt
cp /mnt/Users.csv /root
iconv -f UTF-8 -t UTF-8//IGNORE /root/Users.csv > /root/Users_fixed.csv
head -3 /root/Users_fixed.csv        # проверьте, есть ли строка-заголовок; если есть — удалите её
```
Скрипт `/root/import.sh`:
```bash
#!/bin/bash
while IFS=';' read -r first last role phone ou street zip city country pass; do
  username="${first:0:1}$last"
  samba-tool user create "${username,,}" "$pass" --given-name="$first" --surname="$last" --job-title="$role" --telephone-number="$phone"
  [[ -n "$ou" ]] && samba-tool ou create "OU=$ou" 2>/dev/null
  [[ -n "$ou" ]] && samba-tool user move "${username,,}" "OU=$ou" 2>/dev/null
done < Users_fixed.csv
```
```bash
cd /root && bash import.sh
```
Проверка на HQ-CLI: `kinit Administrator@AU-TEAM.IRPO`, затем ADMC; также войдите под одним из импортированных пользователей.

### 1.2 Rsyslog-клиент
```bash
apt-get install -y rsyslog
```
В `/etc/rsyslog.d/remote.conf`:
```
*.warn @@192.168.100.2:514
```
```bash
systemctl enable --now rsyslog
logger -p user.warning "test from br-srv"
```

### 1.3 Prometheus node_exporter (для мониторинга)
```bash
apt-get install -y prometheus-node_exporter
systemctl enable --now prometheus-node_exporter
```

### 1.4 Ansible-инвентаризация
```bash
mkdir -p /etc/ansible/PC-INFO
cd /etc/ansible
# заготовка плейбука также есть на Additional.iso в каталоге playbook
```
`/etc/ansible/get_hostname_address.yml`:
```yaml
- name: Get_hostname
  hosts: hq-srv,hq-cli
  tasks:
    - name: Save hostname ip
      copy:
        dest: /etc/ansible/PC-INFO/{{ ansible_hostname }}.yml
        content: |
          Hostname: {{ ansible_hostname }}
          IP_Address: {{ ansible_default_ipv4.address }}
      delegate_to: localhost
```
```bash
ansible-playbook get_hostname_address.yml
ls /etc/ansible/PC-INFO
cat /etc/ansible/PC-INFO/*.yml
```

---

## 2. HQ-SRV

### 2.1 Центр сертификации ГОСТ
```bash
control openssl-gost enabled

# корневой ЦС
openssl genpkey -algorithm gost2012_256 -pkeyopt paramset:TCB -out ca.key
openssl req -new -x509 -md_gost12_256 -days 90 -key ca.key -out ca.crt -subj "/CN=AU-TEAM CA"

# сертификат для web
openssl genpkey -algorithm gost2012_256 -pkeyopt paramset:A -out web.au-team.irpo.key
openssl req -new -md_gost12_256 -key web.au-team.irpo.key -out web.au-team.irpo.csr -subj "/CN=web.au-team.irpo"
openssl x509 -req -in web.au-team.irpo.csr -CA ca.crt -CAkey ca.key -CAcreateserial -out web.au-team.irpo.crt -days 30

# сертификат для docker
openssl genpkey -algorithm gost2012_256 -pkeyopt paramset:A -out docker.au-team.irpo.key
openssl req -new -md_gost12_256 -key docker.au-team.irpo.key -out docker.au-team.irpo.csr -subj "/CN=docker.au-team.irpo"
openssl x509 -req -in docker.au-team.irpo.csr -CA ca.crt -CAkey ca.key -CAcreateserial -out docker.au-team.irpo.crt -days 30

# раздать
scp *.key *.crt root@172.16.1.1:/etc/nginx/
scp ca.crt root@hq-cli:/etc/pki/ca-trust/source/anchors/
```
Сертификаты серверов — 30 дней, как в задании (срок самого ЦС 90 дней — как в книге).

### 2.2 CUPS (принт-сервер)
```bash
apt-get update && apt-get install -y cups cups-pdf
vim /etc/cups/cupsd.conf
```
В секциях `<Location />`, `<Location /admin>`, `<Location /admin/conf>` добавить строку `Allow all` (в `<Location />` перед ней `Order allow,deny`).
```bash
systemctl enable --now cups
```
Веб-интерфейс: `https://hq-srv:631/admin/` — Cups-PDF должен быть в статусе ожидания.

### 2.3 Rsyslog-сервер (HQ-SRV не шлёт логи самому себе)
```bash
apt-get install -y rsyslog
mkdir -p /opt/hq-rtr /opt/br-rtr /opt/br-srv
```
`/etc/rsyslog.d/server.conf` (в книге вместо imtcp только imudp, а BR-SRV шлёт по TCP `@@` — поэтому включены оба):
```
module(load="imudp")
module(load="imtcp")
input(type="imudp" port="514")
input(type="imtcp" port="514")

if $fromhost-ip == '192.168.100.1' then {
  *.warn /opt/hq-rtr/router.log
  stop
}
if $fromhost-ip == '10.10.10.2' then {
  *.warn /opt/br-rtr/router.log
  stop
}
if $fromhost-ip == '192.168.0.2' then {
  *.warn /opt/br-srv/server.log
  stop
}
```
```bash
systemctl enable --now rsyslog
```
Адрес-источник BR-RTR (10.10.10.2 в книге) сверьте по факту: посмотрите `tcpdump -ni any port 514` или содержимое каталогов в /opt.

### 2.4 Ротация логов
```bash
apt-get install -y logrotate
```
В `/etc/logrotate.conf` (или `/etc/logrotate.d/opt`):
```
/opt/*/*.log
{
    weekly
    compress
    minsize 10M
    missingok
}
```
```bash
logrotate -d /etc/logrotate.conf
```

### 2.5 Мониторинг (Grafana + Prometheus)
```bash
apt-get install -y grafana prometheus prometheus-node_exporter
```
В `/etc/prometheus/prometheus.yml` в `static_configs` → `targets`:
```yaml
 - targets: ['localhost:9090','hq-srv:9100','br-srv:9100']
```
```bash
systemctl enable --now prometheus prometheus-node_exporter grafana-server
grafana-cli admin reset-admin-password 'P@ssw0rd'
```
Grafana: порт 3000, логин `admin`, пароль `P@ssw0rd`. Порт 80 занят Apache, поэтому URL будет `http://mon.au-team.irpo:3000`. В Grafana: Data source → Prometheus → `http://localhost:9090`; Dashboards → Import → `11074`.

DNS: в прямую зону `/var/lib/bind/etc/zone/au-team.irpo` добавить запись и увеличить serial:
```
mon   IN A   192.168.100.2
```
```bash
rndc reload
host mon.au-team.irpo localhost
```
Доступ только из HQ — внешний проброс порта 3000 не делать.

### 2.6 fail2ban для SSH
```bash
apt-get install -y fail2ban iptables
vim /etc/openssh/sshd_config
#   SyslogFacility AUTHPRIV
#   LogLevel INFO
systemctl restart sshd
```
Убедитесь, что в rsyslog есть `authpriv.* /var/log/auth.log`. В `/etc/fail2ban/jail.conf` (или безопаснее в `jail.local`):
```ini
[sshd]
enabled = yes
port = 2026
logpath = /var/log/auth.log
backend = %(sshd_backend)s
maxretry = 3
bantime = 1m
```
```bash
systemctl enable --now fail2ban
fail2ban-client status sshd
fail2ban-client unban all
```
Проверка: 3 неудачных входа с BR-SRV на `ssh -p 2026 sshuser@192.168.100.2`.

### 2.7 Резервное копирование (Кибер Бэкап)
```bash
update-kernel && reboot
apt-get update
apt-get install kernel-source-6.12 kernel-headers-modules-6.12 gcc make
# версия пакетов должна совпадать с версией ядра: uname -r
mount /dev/sr1 /mnt
bash /mnt/CyberBackup_18_64-bit.x86_64
```
В установщике выбрать: Management Server, Agent for Linux, Agent for MySQL/MariaDB.

Веб-консоль с HQ-CLI: `http://hq-srv:9877`, вход `root` с паролем локального root. Настройки → Учётные записи: создать подразделение `irpo`, в нём пользователя `irpoadmin` / `P@ssw0rd` с правами администратора.

Каталог для копий БД:
```bash
mkdir /backup_db
```
Планы: (1) `/etc` целиком → хранилище на узле HQ-CLI; (2) БД `webdb` (MySQL) → `/backup_db`. Запустить оба плана вручную.

---

## 3. HQ-CLI

### 3.1 Доверие сертификату и проверка
```bash
update-ca-trust
# CryptoPro CSP 5 (версия с графикой, галочка «Копировать корневые сертификаты»):
bash linux-amd64/install_gui.sh
openssl s_client -connect web.au-team.irpo:443
```
Открыть в Яндекс Браузере `https://web.au-team.irpo` и `https://docker.au-team.irpo` без предупреждений. Если сертификата нет в списке доверенных (Инструменты КриптоПро → Сертификаты), добавьте `ca.crt` вручную.

### 3.2 Принтер по умолчанию
Через веб `https://hq-srv:631/admin/` или в консоли:
```bash
lpadmin -p Cups-PDF -E -v ipp://hq-srv:631/printers/Cups-PDF -m everywhere
lpoptions -d Cups-PDF
lpstat -p -d
```

### 3.3 Узел хранилища Кибер Бэкап
```bash
mount /dev/sr0 /mnt
bash /mnt/CyberBackup_18_64-bit.x86_64
# компоненты: Agent for Linux, Storage Node
mkdir /backup
```
В консоли добавить узел в сервер управления и создать хранилище на `/backup`.

### 3.4 Проверка входа импортированных пользователей
Выйти и зайти под доменным пользователем из `users.csv`.

---

## 4. ISP — nginx на HTTPS

Ключи и сертификаты уже в `/etc/nginx/` (из п. 2.1). В `http { ... }` добавить к существующим серверам:
```nginx
server {
    listen 443 ssl;
    server_name web.au-team.irpo;
    ssl_certificate     /etc/nginx/web.au-team.irpo.crt;
    ssl_certificate_key /etc/nginx/web.au-team.irpo.key;
    ssl_ciphers GOST2012-KUZNYECHIK-KUZNYECHIKOMAC;
    ssl_protocols TLSv1.2;
    ssl_prefer_server_ciphers on;
    location / {
        proxy_pass http://172.16.1.2:8080;
        auth_basic "Authorized access";
        auth_basic_user_file /etc/nginx/.htpasswd;
    }
}
server {
    listen 443 ssl;
    server_name docker.au-team.irpo;
    ssl_certificate     /etc/nginx/docker.au-team.irpo.crt;
    ssl_certificate_key /etc/nginx/docker.au-team.irpo.key;
    ssl_ciphers GOST2012-KUZNYECHIK-KUZNYECHIKOMAC;
    ssl_protocols TLSv1.2;
    ssl_prefer_server_ciphers on;
    location / {
        proxy_pass http://172.16.2.2:8080;
    }
}
```
```bash
nginx -t
systemctl reload nginx
```
Для ГОСТ нужно, чтобы на ISP был установлен/включён openssl-gost (`control openssl-gost enabled`) и nginx собран с поддержкой ГОСТ-движка.

---

## 5. HQ-RTR (EcoRouterOS)

### 5.1 IPsec (GRE over IPsec)
```
enable
configure terminal
crypto-ipsec ike enable
crypto-ipsec profile IPSEC ike-v2
 mode tunnel
 nat-traversal
 ike-phase1
  proposal aes256-sha256-modp2048
  auth pre-shared-key P@ssw0rd
  exit
 ike-phase2
  protocol esp
  proposal aes256-sha256
  local-ts 172.16.1.2
  remote-ts 172.16.2.2
  exit
 exit
crypto-map CMAP 10
 match peer 172.16.2.2
 set crypto-ipsec profile IPSEC
 exit
filter-map ipv4 FMAP 10
 match gre host 172.16.1.2 host 172.16.2.2
 set crypto-map CMAP peer 172.16.2.2
 exit
filter-map ipv4 FMAP 20
 match udp host 172.16.2.2 eq 4500 host 172.16.1.2 eq 4500
 set crypto-map CMAP peer 172.16.2.2
 exit
filter-map ipv4 FMAP 30
 match any any any
 set accept
 exit
interface tunnel.0
 ip mtu 1360
 set filter-map in FMAP 10
 exit
write memory
```
Проверка: `ping 10.10.10.2`, `show crypto-ipsec ike security-associations` (state ESTABLISHED), `show ip ospf neighbor`. OSPF-настройка с MD5 остаётся прежней. Если IPsec не поднимается, сверьтесь с книгой: фильтр `set filter-map in FMAP 10` по логике нужен на внешнем интерфейсе (isp), а книга указывает его под `interface tunnel.0`.

### 5.2 Межсетевой экран (в сторону ISP)
```
configure terminal
no filter-map ipv4 FMAP 30
filter-map ipv4 FMAP 21
 match tcp any any eq 88
 match udp any any eq 88
 match udp any any eq dns
 match tcp any any range 3268 3269
 match tcp any any eq dns
 match tcp any any eq 389
 match udp any any eq 464
 match tcp any any eq 636
 match tcp any any eq 445
 match udp any any range 137 138
 set accept
 exit
filter-map ipv4 FMAP 22
 match icmp any any
 match ospf any any
 match tcp any any eq 8080
 match tcp any any eq http
 match tcp any any eq https
 match udp any any eq 123
 match tcp any any eq 2026
 match tcp any any range 32768 60999
 match udp any any range 32768 60999
 set accept
 exit
write memory
```
Диапазон 32768–60999 нужен для ответного трафика клиентских соединений (DNS, HTTP/HTTPS и т.д.).

### 5.3 Rsyslog
```
configure terminal
rsyslog host 192.168.100.2
write memory
```

---

## 6. BR-RTR (EcoRouterOS)

### 6.1 IPsec
В книге блок BR-RTR совпадает с блоком HQ-RTR; логично зеркалить адреса (local/remote и peer меняются местами), как ниже. Если по методичке иначе — сверьтесь с ней.
```
enable
configure terminal
crypto-ipsec ike enable
crypto-ipsec profile IPSEC ike-v2
 mode tunnel
 nat-traversal
 ike-phase1
  proposal aes256-sha256-modp2048
  auth pre-shared-key P@ssw0rd
  exit
 ike-phase2
  protocol esp
  proposal aes256-sha256
  local-ts 172.16.2.2
  remote-ts 172.16.1.2
  exit
 exit
crypto-map CMAP 10
 match peer 172.16.1.2
 set crypto-ipsec profile IPSEC
 exit
filter-map ipv4 FMAP 10
 match gre host 172.16.2.2 host 172.16.1.2
 set crypto-map CMAP peer 172.16.1.2
 exit
filter-map ipv4 FMAP 20
 match udp host 172.16.1.2 eq 4500 host 172.16.2.2 eq 4500
 set crypto-map CMAP peer 172.16.1.2
 exit
filter-map ipv4 FMAP 30
 match any any any
 set accept
 exit
interface tunnel.0
 ip mtu 1360
 set filter-map in FMAP 10
 exit
write memory
```
Проверка: `show crypto-ipsec ike security-associations`, `ping 10.10.10.1`.

### 6.2 Межсетевой экран
Те же команды, что в п. 5.2 (`no filter-map ipv4 FMAP 30`, затем FMAP 21 и FMAP 22).

### 6.3 Rsyslog
```
configure terminal
rsyslog host 192.168.100.2
write memory
```
