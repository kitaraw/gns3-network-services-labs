# 05 — SSH

## Задание

Настройте R1 как SSH-сервер, а R2 используйте для проверки подключения. На R1
задайте имя R1 и домен lab.local, создайте временную локальную учётную запись
администратора, сгенерируйте RSA-ключи, разрешите SSH на VTY-линиях и включите
SSHv2. С R2 проверьте TCP/22, выполните вход по SSH и сохраните захват для
анализа handshake.

## Адресация

| Устройство | Адрес |
| --- | --- |
| R1 FastEthernet0/0 | 10.0.0.1/24 |
| R2 FastEthernet0/0 | 10.0.0.2/24 |

## Настройка R1

Используйте уникальный временный пароль вместо значения-заполнителя и не
сохраняйте его в README, конфигурации или файлах захвата.

~~~text
configure terminal
hostname R1
ip domain-name lab.local
username admin privilege 15 secret <lab-password>
crypto key generate rsa
1024
line vty 0 4
 transport input ssh
 login local
ip ssh version 2
end
show ip ssh
~~~

## Проверка с R2

Выполните `telnet 10.0.0.1 22`, чтобы проверить доступность TCP-порта, затем
подключитесь командой `ssh -l admin 10.0.0.1`. Откройте
`captures/ssh.pcapng` в Wireshark и примените фильтры `tcp.port == 22` и `ssh`.
В захвате должен быть виден SSH-handshake; аутентификационные данные не должны
передаваться открыто.

Лаборатория использует старый Cisco IOS и предназначена для изучения сетевого
обмена. Для рабочих систем применяйте актуальные алгоритмы и политики SSH.

## Файлы

- `SSH.gns3` — топология GNS3;
- `captures/ssh.pcapng` — захват TCP/22 и SSH-handshake.
