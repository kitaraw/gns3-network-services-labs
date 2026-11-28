# 04 — DHCP

## Задание

Подключите VPCS PC1 к FastEthernet0/1 маршрутизатора R2. Настройте на R2
интерфейс 10.10.30.1/24 и DHCP-пул CLIENTS с маршрутизатором по умолчанию
10.10.30.1 и DNS-сервером 8.8.8.8. Исключите адреса 10.10.30.1–10.10.30.200,
получите адрес на PC1 по DHCP, проверьте DORA и доступность шлюза. Сохраните
захват DHCP-пакетов.

## Настройка R2

~~~text
configure terminal
interface FastEthernet0/1
 ip address 10.10.30.1 255.255.255.0
 no shutdown
exit
ip dhcp excluded-address 10.10.30.1 10.10.30.200
ip dhcp pool CLIENTS
 network 10.10.30.0 255.255.255.0
 default-router 10.10.30.1
 dns-server 8.8.8.8
end
show ip interface brief
~~~

## Настройка и проверка PC1

В консоли VPCS выполните `clear ip`, затем `ip dhcp`. Ожидаемый результат —
состояние DDORA и адрес из диапазона 10.10.30.201–10.10.30.254. Проверьте
связность командой `ping 10.10.30.1`.

Откройте `captures/dhcp.pcapng` в Wireshark и примените фильтр `bootp`. В
захвате должны быть видны Discover, Offer, Request и ACK; первый Discover
отправляется на 255.255.255.255.

## Файлы

- `DHCP1.gns3` — топология GNS3;
- `captures/dhcp.pcapng` — захват обмена DORA.

