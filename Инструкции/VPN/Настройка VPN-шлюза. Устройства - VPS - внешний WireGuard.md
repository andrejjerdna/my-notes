
> Проверено на Ubuntu 26.04 (kernel 7.x), `wireguard-tools 1.0.20250521`. Схема разворачивалась и тестировалась целиком, включая перезагрузку.
## 1. Что должно получиться

```
телефон/ноутбук ──wg1 (10.10.10.0/24, UDP 51821)──┐
                                                  ├──► этот VPS ──peer11──► 95.140.152.46 ──► интернет
телефон (резерв) ──wg2 (10.20.20.0/24, UDP 443)───┘        (NAT+MSS)      (внешний IP = 95.140.152.46)
```

- `wg1` / `wg2` — **серверные** интерфейсы для клиентов (два порта на случай блокировок).
- `peer11` — **клиентский** интерфейс к внешнему серверу; через него уходит весь трафик клиентов.
- Собственный трафик VPS (SSH, apt) **никогда** не идёт в туннель → доступ к серверу не теряется.
- Если аплинк упал, трафик клиентов **блокируется**, а не утекает напрямую с IP сервера.

## 2. Требования

| что | значение |
|---|---|
| ОС | Ubuntu 22.04+ / Debian 12+ |
| доступ | root по SSH |
| внешний IP | статический (здесь `194.32.241.116`) |
| от апстрима нужно | его публичный ключ, наш адрес в его сети, PSK (если есть), endpoint |
| пакеты | `wireguard qrencode` |

## 3. Быстрый путь (если есть доступ к этому серверу)

```bash
# на новом сервере
scp root@194.32.241.116:/root/wg-bundle.tar.gz /root/
tar xzf /root/wg-bundle.tar.gz -C /root
apt update && apt install -y wireguard qrencode
install -m755 /root/wg-bundle/bin/wg-user /root/wg-bundle/bin/wg-chain /root/wg-bundle/bin/wg-add /usr/local/bin/
install -m644 /root/wg-bundle/etc/wg-user.conf /usr/local/etc/wg-user.conf
install -m644 /root/wg-bundle/units/* /etc/systemd/system/
mkdir -p /etc/wireguard/clients/qr && chmod 700 /etc/wireguard /etc/wireguard/clients
# дальше — разделы 4.2–4.5 (ключи и конфиги), затем:
systemctl daemon-reload
systemctl enable --now wg-quick@wg1 wg-quick@wg2 wg-quick@peer11 wg-chain wg-sync.timer
```

Ниже — полный ручной путь, он же служит документацией.

## 4. Пошагово

### 4.1 Подготовка системы

```bash
apt update && apt install -y wireguard qrencode
modprobe wireguard && lsmod | grep wireguard      # модуль ядра должен быть

# маршрутизация
cat >> /etc/sysctl.conf <<'EOF'
net.ipv4.ip_forward=1
net.ipv4.ip_unprivileged_port_start=443
EOF
sysctl -p

# если файрвол не настроен — порты открыты и так (проверить: iptables -S | head)
# если ufw активен:
ufw allow 22/tcp && ufw allow 51821/udp && ufw allow 443/udp
```

> `ip_unprivileged_port_start=443` нужен, потому что в Ubuntu 26.04 на `wg-quick` висит **AppArmor-профиль**, который запрещает `net_bind_service` — без этой настройки интерфейс на порту 443 не поднимется (`RTNETLINK: Permission denied`).

### 4.2 Аплинк `peer11` (VPS как клиент внешнего сервера)

```bash
mkdir -p /etc/wireguard/clients/qr
chmod 700 /etc/wireguard /etc/wireguard/clients
cd /etc/wireguard
umask 077

# наши ключи для апстрима
wg genkey | tee client_private.key | wg pubkey > client_public.key
cat client_public.key        # ← этот ключ сообщить админу апстрима
```

Конфиг `/etc/wireguard/peer11.conf`:

```ini
[Interface]
PrivateKey = <client_private.key>
Address = 10.13.13.12/32          # адрес, выданный апстримом
ListenPort = 50800                # ⚠️ НЕ 51820 — см. грабли №9
Table = 100                       # ⚠️ критично: маршруты только для клиентов

[Peer]
PublicKey = <публичный ключ апстрима>
PreSharedKey = <PSK, если выдан>
Endpoint = 95.140.152.46:51820
AllowedIPs = 0.0.0.0/0
PersistentKeepalive = 25
```

```bash
chmod 600 /etc/wireguard/peer11.conf
```

**На стороне апстрима** (там же, где живёт их `[Interface]`, например `wg0`):

```bash
wg set wg0 peer '<НАШ client_public.key>' \
       preshared-key <(echo '<PSK>') \
       allowed-ips 10.13.13.12/32
sysctl -w net.ipv4.ip_forward=1
iptables -t nat -A POSTROUTING -s 10.13.13.0/24 -o <WAN> -j MASQUERADE
# и обязательно вписать [Peer] в их wg0.conf, иначе после рестарта пропадёт
```

Проверка (должен появиться handshake):

```bash
systemctl enable --now wg-quick@peer11
sleep 6; wg show peer11
```

### 4.3 Сервер для устройств `wg1`

```bash
cd /etc/wireguard
wg genkey | tee server_private.key | wg pubkey > server_public.key
cat server_public.key       # попадёт в клиентские конфиги
```

`/etc/wireguard/wg1.conf`:

```ini
[Interface]
PrivateKey = <server_private.key>
Address = 10.10.10.1/24
ListenPort = 51821
MTU = 1320
SaveConfig = false
# ⚠️ Никаких PostUp/PostDown со скриптами — AppArmor их блокирует.
#    Правила живут в отдельном юните wg-chain.service (см. 4.5).
```

```bash
chmod 600 wg1.conf
```

### 4.4 Резервный вход `wg2` на 443/udp

```bash
cd /etc/wireguard
wg genkey | tee wg2_private.key | wg pubkey > wg2_public.key
```

`/etc/wireguard/wg2.conf`:

```ini
[Interface]
PrivateKey = <wg2_private.key>
Address = 10.20.20.1/24
ListenPort = 443
MTU = 1320
SaveConfig = false
```

```bash
chmod 600 wg2.conf
```

### 4.5 Правила маршрутизации и NAT

Ставим скрипт `/usr/local/bin/wg-chain` (полный листинг — раздел 5.1) и юниты:

```bash
cat > /etc/systemd/system/wg-chain.service <<'EOF'
[Unit]
Description=WireGuard chain: NAT/forwarding rules for wg1 -> peer11
After=network-online.target wg-quick@wg1.service wg-quick@peer11.service
Wants=network-online.target

[Service]
Type=oneshot
RemainAfterExit=yes
ExecStart=/usr/local/bin/wg-chain up
ExecStop=/usr/local/bin/wg-chain down
TimeoutStartSec=30

[Install]
WantedBy=multi-user.target
EOF

cat > /etc/systemd/system/wg-sync.service <<'EOF'
[Unit]
Description=WireGuard: re-apply wg1 peers, refresh NAT rules, keep uplink alive
After=network-online.target wg-chain.service
Wants=network-online.target

[Service]
Type=oneshot
ExecStart=/usr/local/bin/wg-user sync
Nice=10

[Install]
WantedBy=multi-user.target
EOF

cat > /etc/systemd/system/wg-sync.timer <<'EOF'
[Unit]
Description=Keep WireGuard uplink handshake fresh

[Timer]
OnBootSec=60
OnUnitActiveSec=60
AccuracySec=15
Unit=wg-sync.service

[Install]
WantedBy=timers.target
EOF

chmod 755 /usr/local/bin/wg-chain
systemctl daemon-reload
systemctl enable --now wg-quick@wg1 wg-quick@wg2 wg-quick@peer11
systemctl enable --now wg-chain wg-sync.timer
```

### 4.6 Создание пользователей

```bash
install -m755 wg-add /usr/local/bin/wg-add     # листинг — раздел 5.5
# один раз указать свой внешний адрес:
sed -i 's/^ENDPOINT=.*/ENDPOINT=194.32.241.116:51821/' /usr/local/bin/wg-add

wg-add phone          # создаёт клиента + печатает QR + PNG в /etc/wireguard/clients/qr/
wg-add ls             # кто есть, трафик
wg-add rm phone
```

Или расширенная версия `wg-user` (из бандла) с `port scan`, `test`, `doctor`, `fallback`:

```bash
wg-user add laptop --dns 1.1.1.1     # минимальный по умолчанию
wg-user test                         # self-test всей цепочки в изолированном netns
wg-user doctor                       # что сломано и как починить
wg-user port scan                    # подобрать рабочий исходящий порт аплинка
```

### 4.7 Проверка «всё работает»

```bash
# 1) интерфейсы и порты
wg show
ss -lun | grep -E ':(443|51821)'

# 2) правила
ip -4 rule show                 # должна быть строка: from all iif wg1 lookup 100
ip -4 route show table 100      # default dev peer11 + on-link подсети клиентов
iptables -t nat -S POSTROUTING | grep MASQUERADE
iptables -t mangle -S FORWARD | grep TCPMSS

# 3) собственный трафик VPS идёт напрямую (SSH не сломается)
ip -4 route get 8.8.8.8         # via <gw> dev ens3

# 4) главное: подключить телефон и проверить внешний IP
#    на телефоне открыть https://ifconfig.me → должен быть IP апстрима
```

Эталонный результат:

```
пинг через туннель : 3/3, 0% потерь
внешний IP         : ip=95.140.152.46
HTTPS через туннель: HTTP 200
утечки мимо аплинка: 0 пакетов
```

### 4.8 Перезагрузка — обязательный тест

```bash
systemctl reboot
# после возврата:
systemctl is-active wg-quick@wg1 wg-quick@wg2 wg-quick@peer11 wg-chain wg-sync.timer
ip -4 rule show; ip -4 route show table 100
```

---

## 5. Файлы целиком

### 5.1 `/usr/local/bin/wg-chain`

```bash
#!/usr/bin/env bash
# wg-chain — правила маршрутизации/NAT: устройства -> wg1/wg2 -> peer11 -> интернет
#   wg-chain up | down | status
set -uo pipefail

UPLINK_IF=${UPLINK_IF:-peer11}
TABLE=${TABLE:-100}
RULE_PRIO=${RULE_PRIO:-100}
MSS=${MSS:-1240}
VPN_NETS=${VPN_NETS:-"wg1:10.10.10.0/24 wg2:10.20.20.0/24"}

has_iface() { [[ -d /sys/class/net/$1 ]]; }
add() { $CMD -C "$@" 2>/dev/null || $CMD -A "$@"; }
del() { while $CMD -D "$@" 2>/dev/null; do :; done; }

chain_if() { # $1=iface $2=net
  local ifc=$1 net=$2
  # Трафик, ПРИШЕДШИЙ на интерфейс клиентов, — в таблицу 100 (default через аплинк).
  # Матчим по iif, а не по source: иначе ответы самого VPS тоже уходили бы в туннель.
  ip -4 rule show | grep "iif $ifc lookup $TABLE" >/dev/null \
    || ip -4 rule add iif "$ifc" lookup "$TABLE" priority "$RULE_PRIO"
  # On-link маршрут подсети в таблице 100 ОБЯЗАТЕЛЕН, иначе ответы VPS клиентам
  # уходят в туннель вместо интерфейса клиентов.
  ip -4 route show table "$TABLE" 2>/dev/null | grep "^$net " >/dev/null \
    || ip -4 route add "$net" dev "$ifc" table "$TABLE" scope link
  CMD=iptables
  add FORWARD -i "$ifc" -o "$UPLINK_IF" -j ACCEPT
  add FORWARD -i "$ifc" '!' -o "$UPLINK_IF" -j DROP          # анти-утечка
  add FORWARD -o "$ifc" -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
  iptables -t nat -C POSTROUTING -s "$net" -o "$UPLINK_IF" -j MASQUERADE 2>/dev/null \
    || iptables -t nat -A POSTROUTING -s "$net" -o "$UPLINK_IF" -j MASQUERADE
  # Зажим MSS: клиенту MTU в конфиге не нужен, крупные пакеты не зависают
  iptables -t mangle -C FORWARD -i "$ifc" -p tcp --tcp-flags SYN,RST SYN -j TCPMSS --set-mss "$MSS" 2>/dev/null \
    || iptables -t mangle -A FORWARD -i "$ifc" -p tcp --tcp-flags SYN,RST SYN -j TCPMSS --set-mss "$MSS"
}

up() {
  sysctl -q net.ipv4.ip_forward=1 net.ipv4.conf.all.forwarding=1
  local pair ifc net
  for pair in $VPN_NETS; do
    ifc=${pair%%:*}; net=${pair##*:}
    has_iface "$ifc" || continue
    sysctl -q "net.ipv4.conf.$ifc.send_redirects=0" 2>/dev/null
    chain_if "$ifc" "$net"
  done
  return 0
}

down() {
  local pair ifc net
  for pair in $VPN_NETS; do
    ifc=${pair%%:*}; net=${pair##*:}
    CMD=iptables
    del FORWARD -i "$ifc" -o "$UPLINK_IF" -j ACCEPT
    del FORWARD -i "$ifc" '!' -o "$UPLINK_IF" -j DROP
    del FORWARD -o "$ifc" -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
    while iptables -t nat -D POSTROUTING -s "$net" -o "$UPLINK_IF" -j MASQUERADE 2>/dev/null; do :; done
    while iptables -t mangle -D FORWARD -i "$ifc" -p tcp --tcp-flags SYN,RST SYN -j TCPMSS --set-mss "$MSS" 2>/dev/null; do :; done
    while ip -4 rule show | grep "iif $ifc lookup $TABLE"; do
      ip -4 rule del iif "$ifc" lookup "$TABLE"
    done
  done
  return 0
}

status() {
  echo "ip_forward = $(sysctl -n net.ipv4.ip_forward)"
  echo "ip rule:"; ip -4 rule show | sed 's/^/   /'
  echo "table $TABLE:"; ip -4 route show table "$TABLE" 2>/dev/null | sed 's/^/   /'
  echo "FORWARD:"; iptables -S FORWARD | grep -E -- "-[io] (wg|peer)" | sed 's/^/   /' || echo "   (нет)"
  echo "POSTROUTING:"; iptables -t nat -S POSTROUTING | grep -E "MASQUERADE" | sed 's/^/   /' || echo "   (нет)"
  echo "route для клиента 8.8.8.8: $(ip -4 route get 8.8.8.8 from 10.10.10.11 2>&1 | head -1)"
  echo "route для VPS     8.8.8.8: $(ip -4 route get 8.8.8.8 | head -1)"
}

case ${1:-} in
  up) up ;;
  down) down ;;
  status) status ;;
  *) echo "использование: wg-chain up|down|status" >&2; exit 1 ;;
esac
```

### 5.2 `/etc/wireguard/peer11.conf` (шаблон)

```ini
[Interface]
PrivateKey = <client_private.key>
Address = 10.13.13.12/32
ListenPort = 50800
Table = 100

[Peer]
PublicKey = <публичный ключ апстрима>
PreSharedKey = <PSK, если выдан>
Endpoint = 95.140.152.46:51820
AllowedIPs = 0.0.0.0/0
PersistentKeepalive = 25
```

### 5.3 `/etc/wireguard/wg1.conf`

```ini
[Interface]
PrivateKey = <server_private.key>
Address = 10.10.10.1/24
ListenPort = 51821
MTU = 1320
SaveConfig = false

# Ниже блоки [Peer], которые добавляет wg-add / wg-user (вручную не редактируй)
```

### 5.4 `/etc/wireguard/wg2.conf`

```ini
[Interface]
PrivateKey = <wg2_private.key>
Address = 10.20.20.1/24
ListenPort = 443
MTU = 1320
SaveConfig = false
```

### 5.5 `/usr/local/bin/wg-add` — компактный менеджер клиентов

```bash
#!/usr/bin/env bash
# wg-add <имя> [--ip 10.10.10.N] | wg-add rm <имя> | wg-add ls
set -euo pipefail

IFACE=${IFACE:-wg1}
CONF=/etc/wireguard/${IFACE}.conf
DIR=/etc/wireguard/clients
ENDPOINT=${ENDPOINT:-CHANGE.ME:51821}     # ← внешний адрес этого сервера
BASE=${BASE:-10.10.10.}
FIRST=${FIRST:-10}
LAST=${LAST:-200}

die() { echo "!! $*" >&2; exit 1; }
[[ $EUID -eq 0 ]] || die "нужен root"
[[ -f $CONF ]] || die "нет $CONF"
command -v qrencode >/dev/null || die "apt install qrencode"
SPUB=$(wg show "$IFACE" public-key 2>/dev/null) || die "$IFACE не поднят"
mkdir -p "$DIR"; chmod 700 "$DIR"

used_ips() {
  { grep -hoE "AllowedIPs = ${BASE//./\\.}[0-9]+/32" "$CONF" || true
    grep -hoE "Address = ${BASE//./\\.}[0-9]+/32" "$DIR"/*.conf 2>/dev/null || true
  } | grep -oE '[0-9]+' | sort -n -u
}

case ${1:-} in
  ls)
    printf '%-16s %-14s %s\n' ИМЯ "VPN IP" "ТРАФИК ↓/↑"
    for f in "$DIR"/*.conf; do
      [[ -e $f ]] || { echo "(пользователей нет)"; exit 0; }
      n=$(basename "${f%.conf}")
      ip=$(grep -oE '^Address = [0-9.]+' "$f" | awk '{print $3}')
      pub=$(awk -v x="$n" '$0=="# BEGIN client: "x{f=1;next} f&&/^PublicKey = /{print $3;exit}' "$CONF")
      tr=$(wg show "$IFACE" transfer 2>/dev/null | awk -v k="$pub" '$1==k{print $2" / "$3}')
      printf '%-16s %-14s %s\n' "$n" "$ip" "${tr:-нет данных}"
    done
    ;;
  rm)
    n=${2:-}; [[ -n $n ]] || die "wg-add rm <имя>"
    pub=$(awk -v x="$n" '$0=="# BEGIN client: "x{f=1;next} f&&/^PublicKey = /{print $3;exit}' "$CONF")
    [[ -n $pub ]] && wg set "$IFACE" peer "$pub" remove 2>/dev/null || true
    awk -v x="$n" '$0=="# BEGIN client: "x{s=1} s{if($0=="# END client: "x)s=0; next} 1' "$CONF" > "$CONF.new" \
      && mv "$CONF.new" "$CONF"
    rm -f "$DIR/$n.conf" "$DIR/qr/$n.png"
    wg syncconf "$IFACE" <(wg-quick strip "$CONF")
    echo "++ удалён: $n"
    ;;
  ""|--help|-h) sed -n '2,3p' "$0" | sed 's/^# \{0,1\}//' ;;
  *)
    name=$1; shift || true
    ip=""
    while [[ $# -gt 0 ]]; do
      case $1 in
        --ip) ip=${2:-}; shift 2 ;;
        *) die "неизвестный параметр: $1" ;;
      esac
    done
    [[ $name =~ ^[A-Za-z0-9][A-Za-z0-9._-]{0,31}$ ]] || die "плохое имя: $name"
    [[ -f $DIR/$name.conf ]] && die "$name уже есть (удали: wg-add rm $name)"
    if [[ -z $ip ]]; then
      used=$(used_ips)
      for h in $(seq "$FIRST" "$LAST"); do
        grep -qx "$h" <<<"$used" && continue
        ip="${BASE}${h}"; break
      done
      [[ -n $ip ]] || die "адреса в ${BASE}0/24 кончились"
    fi
    priv=$(wg genkey); pub=$(printf '%s' "$priv" | wg pubkey)
    umask 077
    cat > "$DIR/$name.conf" <<EOF
[Interface]
PrivateKey = $priv
Address = $ip/32

[Peer]
PublicKey = $SPUB
Endpoint = $ENDPOINT
AllowedIPs = 0.0.0.0/0
PersistentKeepalive = 25
EOF
    printf '\n# BEGIN client: %s\n[Peer]\nPublicKey = %s\nAllowedIPs = %s/32\n# END client: %s\n' \
      "$name" "$pub" "$ip" "$name" >> "$CONF"
    # wg syncconf УДАЛЯЕТ peers, которых нет в файле → сначала пишем файл
    wg syncconf "$IFACE" <(wg-quick strip "$CONF")
    mkdir -p "$DIR/qr"
    qrencode -l M -s 12 -m 4 -o "$DIR/qr/$name.png" < "$DIR/$name.conf"
    chmod 600 "$DIR/$name.conf" "$DIR/qr/$name.png" "$CONF"
    echo "++ $name -> $ip   (конфиг: $DIR/$name.conf)"
    qrencode -t ansiutf8 < "$DIR/$name.conf"
    ;;
esac
```

### 5.6 `/usr/local/etc/wg-user.conf` (настройки `wg-user`)

```bash
ENDPOINT=194.32.241.116:51821

NET=10.10.10.0/24
BASE=10.10.10.
IP_FIRST=10
IP_LAST=200
TEST_IP=10.10.10.250

# Минимальный конфиг клиента: без DNS и MTU (иначе некоторые приложения
# пишут «невозможно разобрать IP-адрес»). MTU не нужен — MSS зажимается.
CLIENT_DNS=""
CLIENT_MTU=""
ALLOW_V6=0

UPLINK_IF=peer11
VPN_IF=wg1
UPLINK_CONF=/etc/wireguard/peer11.conf
VPN_CONF=/etc/wireguard/wg1.conf

# Исходящие порты аплинка (апстрим фильтрует по исходному порту)
UPLINK_PORTS="50800 51822 51280 51000 60000"
```

### 5.7 Клиентский конфиг (эталон)

```ini
[Interface]
PrivateKey = <ключ клиента>
Address = 10.10.10.10/32

[Peer]
PublicKey = <server_public.key от wg1>
Endpoint = 194.32.241.116:51821
AllowedIPs = 0.0.0.0/0
PersistentKeepalive = 25
```

---

## 6. Грабли, на которые я уже наступил (не повторяй)

| № | Симптом | Причина | Решение |
|---|---|---|---|
| 1 | `wg-quick: Permission denied` при старте, `status=126` | AppArmor-профиль `wg-quick` в Ubuntu 26.04 не даёт запускать внешние скрипты из `PostUp` | Никаких скриптов в `PostUp` — отдельный юнит `wg-chain.service` |
| 2 | `wg setconf: Line unrecognized: Address=...` | `Address` понимает только `wg-quick`, не `wg` | В `wg setconf` подавать конфиг **без** `Address`/`DNS`/`MTU` |
| 3 | `fopen: Permission denied` при `wg setconf /tmp/x.conf` | тот же AppArmor не даёт `wg` читать `/tmp` | подавать через process substitution: `wg setconf wg0 <(printf ...)` |
| 4 | Проверки периодически «ломаются» без причины | `set -o pipefail` + `grep -q`: `grep -q` выходит раньше, источник получает SIGPIPE (141) | `grep ... >/dev/null` вместо `grep -q` |
| 5 | Добавил peer через `wg set`, через минуту пропал | `wg syncconf` **удаляет** всё, чего нет в конфиг-файле | Всегда писать peer в файл, потом `wg syncconf` |
| 6 | Handshake есть, а трафик не идёт; ответы уходят «в никуда» | два peer'а с одинаковым `AllowedIPs` | следить за уникальностью IP; при удалении чистить и файл, и живой интерфейс |
| 7 | Клиенты не пингуют шлюз, хотя туннель поднят | правило `ip rule from 10.10.10.0/24` захватывает и ответы самого VPS | матчить по `iif wg1`, а не по source |
| 8 | Пинг шлюза работает частично, дальше — тишина | в таблице 100 нет on-link маршрута подсети → ответы уходят в туннель | `ip route add 10.10.10.0/24 dev wg1 table 100 scope link` |
| 9 | Handshake не поднимается вообще, хотя конфиг «рабочий» | апстрим фильтрует по **исходному порту** клиента | не ставить `ListenPort = <их порт>`; подбирать порт (`wg-user port scan`) |
| 10 | Импорт конфига: «Невозможно разобрать IP адрес» | `DNS` с двумя серверами / `::/0` / `MTU` в клиентском конфиге | минимальный конфиг; MTU не нужен (MSS-зажим на сервере) |
| 11 | QR не сканируется телефоном | PNG 219×219 px (по умолчанию 3 px/модуль) | `qrencode -l M -s 12 -m 4` → ~780 px |
| 12 | `RTNETLINK: Permission denied` при подъёме интерфейса на 443 | AppArmor запрещает `net_bind_service` | `sysctl -w net.ipv4.ip_unprivileged_port_start=443` |
| 13 | «Туннель подключён, а сайты не грузятся» | двойная инкапсуляция, крупные TCP-пакеты теряются | `TCPMSS --set-mss 1240` на FORWARD |
| 14 | Self-test в netns «не работает», хотя всё настроено | udev меняет MAC у veth после переноса в netns → фреймы не доходят | фиксировать MAC обеих сторон + статические ARP |
| 15 | `latest handshake` не отличить от «никогда» | в новых `wireguard-tools` машиночитаемый вывод печатает `0` и там, и там | брать возраст из человекочитаемого вывода `wg show` |
| 16 | Таймер каждую минуту перезапускает интерфейс | «нет handshake» трактуется как «упало» | перезапускать только если handshake **был** и пропал, не чаще 1 раза в 5 мин |
| 17 | `wg2.conf` с `PrivateKey` доступен на чтение всем | создавали без `umask 077` | `chmod 600`, каталоги `700` |

---

## 7. Диагностика: симптом → что делать

| Симптом | Команда | Что смотреть |
|---|---|---|
| аплинк молчит | `wg show peer11` | `transfer: 0 B received` → проблема на стороне апстрима (peer не добавлен / PSK / AllowedIPs) |
| аплинк молчит, но порт открыт | `wg-user port scan` | подобрать рабочий исходный порт |
| клиент подключился, интернета нет | `wg-user test` | какой внешний IP: если IP сервера — маршруты/NAT, если апстрима — ок |
| не работает после ребута | `systemctl is-active wg-chain wg-sync.timer` | включён ли `enable` |
| правила пропали | `wg-chain up` | идемпотентно восстанавливает |
| клиент «не в конфиге» | `wg-user ls` | peer есть в файле, но нет на интерфейсе → `wg syncconf` |
| SSH к серверу пропал | — | проверь, что `Table = 100` в `peer11.conf` и нет маршрутов в main |

Проверка «не утекло ли»:

```bash
ip -4 rule show | grep "iif wg1 lookup 100"          # должно быть
iptables -S FORWARD | grep '! -o peer11 -j DROP'      # должно быть
ip -4 route get 8.8.8.8                               # должно быть via <gw> dev ens3
```

---

## 8. Чек-лист приёмки

- [ ] `wg show` — два серверных (`wg1`, `wg2`) и один клиентский (`peer11`) интерфейс
- [ ] `peer11`: `latest handshake` обновляется, `transfer` растёт в обе стороны
- [ ] `ip rule` содержит `from all iif wg1 lookup 100`
- [ ] `table 100`: `default dev peer11` + on-link маршруты подсетей клиентов
- [ ] `POSTROUTING`: MASQUERADE для обеих подсетей через `peer11`
- [ ] `FORWARD`: ACCEPT `-i wg1 -o peer11` и DROP `-i wg1 ! -o peer11`
- [ ] `mangle FORWARD`: TCPMSS `--set-mss 1240`
- [ ] собственный трафик VPS идёт напрямую (SSH не зависит от туннеля)
- [ ] на телефоне `https://ifconfig.me` показывает IP апстрима
- [ ] `systemctl reboot` → всё поднялось само
- [ ] `/etc/wireguard`, `clients`, `qr` — `700`; конфиги и ключи — `600`
- [ ] конфиг клиента минимальный (без `DNS`/`MTU`/`::0`), QR ≥ 780 px

---

Бандл с готовыми файлами лежит на текущем сервере: `/root/wg-bundle.tar.gz` (в нём `wg-user` целиком — 659 строк, с `test`/`doctor`/`port scan`/`fallback`, плюс шаблоны конфигов и юниты).
