# ПЗ 1.18. FortiGate NGFW

## 1. Схема мережі

![Топологія](01-topology.jpg)

*Рис. 1. Топологія лабораторної мережі*

| Вузол | Інтерфейс | Адреса | Призначення |
|---|---|---|---|
| FortiGate | port1 (WAN) | 10.0.137.220/24 (DHCP) | вихід в Інтернет (NAT) |
| FortiGate | port2 | 192.168.1.99/24 | адміністрування |
| FortiGate | port3, VLAN 10 | 192.168.10.1/24 | шлюз клієнтів |
| Switch | e0/0 | trunk 802.1Q | до FortiGate |
| Switch | e0/1 | access VLAN 10 | до клієнта |
| Client | eth0 | 192.168.10.10/24 | клієнт мережі |

Версія FortiOS в лабораторії: 7.6.2 (на слайді вказано образ 7.2.0, але його в середовищі немає). Вузлу виділено 2048 МБ пам'яті: з 1024 МБ FortiGate аварійно зупинявся.

Комп'ютер адміністратора (Winserver) підключено до port2. Налаштування виконано через консоль (CLI), веб-інтерфейс не використовувався.

## 2. Комутатор

```
Switch# show vlan brief
VLAN Name                             Status    Ports
10   CLIENTS                          active    Et0/1

Switch# show interfaces trunk
Port        Mode             Encapsulation  Status        Native vlan
Et0/0       on               802.1q         trunking      1

Port        Vlans allowed and active in management domain
Et0/0       1,10
```

*Рис. 2. VLAN 10 та trunk-порт на комутаторі*

## 3. Інтерфейси FortiGate

```
config system interface
    edit "port1"
        set mode dhcp
        set allowaccess ping
        set role wan
    next
    edit "port2"
        set ip 192.168.1.99 255.255.255.0
        set allowaccess ping https http
        set role lan
    next
    edit "VLAN10"
        set ip 192.168.10.1 255.255.255.0
        set allowaccess ping
        set role lan
        set interface "port3"
        set vlanid 10
    next
end
```

*Рис. 3. Налаштування інтерфейсів port1, port2 та VLAN10*

`port1` підключений до NAT-мережі лабораторії, тому адресу та маршрут за замовчуванням він отримує за DHCP, а не задається вручну з маскою /30, як на слайді для реального провайдера.

## 4. DNS, маршрутизація та вихід в Інтернет

```
config system dns
    set primary 192.168.21.95
    set secondary 8.8.8.8
end

FortiGate # get router info routing-table all
S*      0.0.0.0/0 [5/0] via 10.0.137.254, port1
C       10.0.137.0/24 is directly connected, port1
C       192.168.1.0/24 is directly connected, port2
C       192.168.10.0/24 is directly connected, VLAN10
```

*Рис. 4. DNS-сервери та таблиця маршрутизації*

```
FortiGate # execute ping 8.8.8.8
PING 8.8.8.8 (8.8.8.8): 56 data bytes
64 bytes from 8.8.8.8: icmp_seq=0 ttl=118 time=15.0 ms
64 bytes from 8.8.8.8: icmp_seq=1 ttl=118 time=15.8 ms
64 bytes from 8.8.8.8: icmp_seq=2 ttl=118 time=14.9 ms
64 bytes from 8.8.8.8: icmp_seq=3 ttl=118 time=15.1 ms
64 bytes from 8.8.8.8: icmp_seq=4 ttl=118 time=15.2 ms

5 packets transmitted, 5 packets received, 0% packet loss
```

*Рис. 5. FortiGate має доступ до Інтернету*

## 5. Адреси та сервіси

| Об'єкт | Значення |
|---|---|
| delta.mil.gov.ua | FQDN |
| gsg0.sq.mil.gov.ua | FQDN |
| gczi.mil.gov.ua | FQDN |
| VPN-cryptophone | 172.65.251.136/32 |
| VPN-SLID | 91.233.103.43/32 |

| Сервіс | Порти |
|---|---|
| ESET-2222 | TCP 2222 |
| Cryptophone | TCP 9980-9981, UDP 7985-7986 |
| SLID-11100 | TCP 11100 |

## 6. Політики безпеки

| № | Назва | Звідки → куди | Призначення | Сервіси | NAT |
|---|---|---|---|---|---|
| 1 | MIL-full | VLAN10 → port1 | delta, gsg0 | усі | так |
| 2 | Special-services | VLAN10 → port1 | gczi, VPN-cryptophone, VPN-SLID | ESET-2222, Cryptophone, SLID-11100 | так |
| 3 | Internet-web | VLAN10 → port1 | усі | HTTP, HTTPS, DNS | так |

Усе інше блокує неявна заборона (implicit deny, політика 0). Для всіх трьох політик увімкнено журналювання трафіку.

```
config firewall policy
    edit 1
        set name "MIL-full"
        set srcintf "VLAN10"
        set dstintf "port1"
        set action accept
        set srcaddr "all"
        set dstaddr "delta.mil.gov.ua" "gsg0.sq.mil.gov.ua"
        set schedule "always"
        set service "ALL"
        set logtraffic all
        set nat enable
    next
    edit 2
        set name "Special-services"
        set srcintf "VLAN10"
        set dstintf "port1"
        set action accept
        set srcaddr "all"
        set dstaddr "gczi.mil.gov.ua" "VPN-cryptophone" "VPN-SLID"
        set schedule "always"
        set service "ESET-2222" "Cryptophone" "SLID-11100"
        set logtraffic all
        set nat enable
    next
    edit 3
        set name "Internet-web"
        set srcintf "VLAN10"
        set dstintf "port1"
        set action accept
        set srcaddr "all"
        set dstaddr "all"
        set schedule "always"
        set service "HTTP" "HTTPS" "DNS"
        set logtraffic all
        set nat enable
    next
end
```

*Рис. 6. Політики безпеки на FortiGate*

Без ліцензії FortiGate дозволяє лише 3 політики, тому три спеціальні напрямки об'єднано в політику 2. Через це кожна з трьох адрес політики 2 дозволена на всіх трьох наборах портів. У повноцінній системі їх варто розділити на три окремі політики.

## 7. Перевірка

### 7.1. Яка політика спрацює

Команда `diagnose firewall iprope lookup` показує, під яку політику підпадає з'єднання клієнта.

```
... iprope lookup 192.168.10.10 1234 1.1.1.1 80 tcp VLAN10
<src [192.168.10.10-1234] dst [1.1.1.1-80] proto tcp dev VLAN10> matches policy id: 3

... iprope lookup 192.168.10.10 1234 1.1.1.1 8080 tcp VLAN10
<src [192.168.10.10-1234] dst [1.1.1.1-8080] proto tcp dev VLAN10> matches policy id: 0

... iprope lookup 192.168.10.10 1234 91.233.103.43 11100 tcp VLAN10
<src [192.168.10.10-1234] dst [91.233.103.43-11100] proto tcp dev VLAN10> matches policy id: 2

... iprope lookup 192.168.10.10 1234 172.65.251.136 7985 udp VLAN10
<src [192.168.10.10-1234] dst [172.65.251.136-7985] proto udp dev VLAN10> matches policy id: 2
```

*Рис. 7. Веб-трафік дозволено (3), порт 8080 заборонено (0), спеціальні сервіси дозволено (2)*

### 7.2. З боку клієнта

```
Client> show ip
eth0: 192.168.10.10/24 gateway 192.168.10.1

Client> ping 192.168.10.1
Reply from 192.168.10.1: bytes=56 time=1ms ttl=255
...
6 packets transmitted, 6 received, 0% packet loss

Client> tcp connect 1.1.1.1 80
TCP: connecting to 1.1.1.1:80
% TCP: connect timed out
```

*Рис. 8. Шлюз доступний, але з'єднання з Інтернетом не встановлюється*

### 7.3. Чому трафік клієнта не проходить

Трасування пакета (`diagnose debug flow`):

```
received a packet(proto=6, 192.168.10.10:49158->1.1.1.1:80) from VLAN10. flag [S]
allocate a new session
find a route: gw-10.0.137.254 via port1
```

*Рис. 9. Пакет прийнято, маршрут знайдено*

Перехоплення (`diagnose sniffer packet any 'host 1.1.1.1'`):

```
6.895577 VLAN10 in 192.168.10.10.49159 -> 1.1.1.1.80: syn
7.896188 VLAN10 in 192.168.10.10.49159 -> 1.1.1.1.80: syn
8.895719 VLAN10 in 192.168.10.10.49159 -> 1.1.1.1.80: syn
```

*Рис. 10. Пакет заходить з VLAN10, але не виходить через port1*

```
FortiGate # get system status | grep License
License Status: Invalid
```

*Рис. 11. Стан ліцензії віртуальної машини*

Ймовірна причина: ліцензію віртуальної машини не активовано. Для FortiOS 7.6 безкоштовна пробна ліцензія активується через обліковий запис FortiCloud. Активацію не виконано, тому пропускання дозволеного трафіку та блокування забороненого на клієнті **не перевірено**. Роботу політик підтверджено лише перевіркою відповідності на самому FortiGate (Рис. 7).

## 8. Виявлені проблеми

| Проблема | Причина | Що зроблено |
|---|---|---|
| FortiGate аварійно зупинився під час налаштування | замало пам'яті (1024 МБ) | збільшено до 2048 МБ |
| Після збою port1 втратив адресу | режим DHCP не зберігся | повторно задано `set mode dhcp` |
| `reached the maximum number of entries` | обмеження без ліцензії: 3 політики | спеціальні напрямки об'єднано в одну політику |
| Трафік клієнта не виходить через port1 | ймовірно, неактивована ліцензія | не усунено |
