# 03 — DNS

## Задание

Настройте R1 как DNS-сервер, а R2 как DNS-клиент. Создайте на R1 Loopback0 с
адресом 1.1.1.1/32 и записью my.site → 1.1.1.1. Добавьте на R2 маршрут к
Loopback, включите разрешение имён и проверьте преобразование my.site.
Сохраните DNS-запрос в захвате и определите тип и класс записи.

## Адресация

| Устройство | Адрес |
| --- | --- |
| R1 FastEthernet0/0 | 10.0.0.1/24 |
| R2 FastEthernet0/0 | 10.0.0.2/24 |
| R1 Loopback0 | 1.1.1.1/32 |

## Настройка

На R1:

~~~text
configure terminal
interface Loopback0
 ip address 1.1.1.1 255.255.255.255
exit
ip dns server
ip host my.site 1.1.1.1
end
show hosts
~~~

На R2:

~~~text
configure terminal
ip domain-lookup
ip name-server 10.0.0.1
ip route 1.1.1.1 255.255.255.255 10.0.0.1
end
show running-config | include name-server
ping my.site
~~~

## Проверка

В выводе R2 имя my.site должно преобразовываться в 1.1.1.1. Откройте
`captures/dns.pcapng` в Wireshark и примените фильтр `dns`. В первом DNS-запросе
тип записи — A, класс — IN.

## Файлы

- `DNS.gns3` — топология GNS3;
- `captures/dns.pcapng` — захват DNS-запроса.

