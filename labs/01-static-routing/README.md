# 01 — Static Routing

## Задание

Соберите стенд из трёх маршрутизаторов Cisco 3745: R1, R2 и R3. Соедините R1
с R2 по FastEthernet0/0 и R2 с R3 по FastEthernet0/1 ↔ FastEthernet0/0.
Настройте адресацию 10.10.10.0/24 между R1 и R2 и 10.10.20.0/24 между R2 и
R3. Добавьте на R1 и R3 статические маршруты к удалённым сетям, проверьте
сквозной ping и сохраните захват ICMP-трафика.

## Адресный план

| Интерфейс | Адрес |
| --- | --- |
| R1 FastEthernet0/0 | 10.10.10.1/24 |
| R2 FastEthernet0/0 | 10.10.10.2/24 |
| R2 FastEthernet0/1 | 10.10.20.1/24 |
| R3 FastEthernet0/0 | 10.10.20.2/24 |

## Настройка

На R1:

~~~text
enable
configure terminal
interface FastEthernet0/0
 ip address 10.10.10.1 255.255.255.0
 no shutdown
exit
ip route 10.10.20.0 255.255.255.0 10.10.10.2
end
~~~

На R2 назначьте 10.10.10.2/24 на FastEthernet0/0 и 10.10.20.1/24 на
FastEthernet0/1. На R3 назначьте 10.10.20.2/24 и добавьте маршрут:

~~~text
ip route 10.10.10.0 255.255.255.0 10.10.20.1
~~~

## Проверка

Выполните на R1 `ping 10.10.20.2`, а на R3 — `ping 10.10.10.1`. Каждый
маршрутизатор должен иметь connected-маршрут к своей локальной сети и
статический маршрут к удалённой сети.

Откройте `captures/static-routing.pcapng` в Wireshark и отфильтруйте ICMP.

## Файлы

- `StaticRouting.gns3` — топология GNS3;
- `captures/static-routing.pcapng` — захват проверки связности.

