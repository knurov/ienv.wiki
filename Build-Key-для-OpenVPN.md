# Ручнаое создание
Создать ключ и сертификат для VPN клиента
```bash
ssh root@openvpn
cd ~/ca && source ./vars && ./build-key <client name>
```
Отозвать ключи и сертификат для VPN клиента
```bash
cd ~/ca && source ./vars && ./revoke-full <client name>
```
Список ключей
```bash
cd ~/ca && cat index.txt
```
# Скрипт
Позволяет создать ключи и отправить их на указанную почту
```bash
cd /etc/openvpn/easy-rsa
./create_keys.sh <commonname> <Почта куда отправить ключи> [<Пароль для входа в LDAP>]
```
Настройки почты через которую идет отправка в файле /etc/openvpn/easy-rsa/sysadm.muttrc 
Для работы скрипта необходимы паакеты
* mutt
* zip