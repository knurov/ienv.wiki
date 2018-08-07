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