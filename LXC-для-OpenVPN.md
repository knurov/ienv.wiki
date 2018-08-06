## Настройка на PVE для работы tap интерфейса
```bash
nano /etc/pve/lxc/103.conf
```
```bash
arch: amd64
cores: 2
hostname: openvpn
memory: 2048
nameserver: 10.0.0.8
net0: name=eth0,bridge=vmbr1,gw=10.0.0.1,hwaddr=02:51:F0:0C:66:2E,ip=10.0.0.8/24,type=veth
onboot: 1
ostype: debian
rootfs: lvm-local:vm-108-disk-1,size=16G
searchdomain: rc.local
startup: order=1
swap: 0
lxc.cgroup.devices.allow: c 10:200 rwm
lxc.mount.entry: /dev/net/tun dev/net/tun none bind,create=file 0 0
```
## Пакетный режим pkitool
Нужно пробросить CN
```bash
-subj "/C=$KEY_COUNTRY/ST=$KEY_PROVINCE/L=$KEY_CITY/O=$KEY_ORG/OU=$KEY_OU/CN=$KEY_CN/name=$KEY_NAME/emailAddress=$KEY_EMAIL" 
```
Было (вроде так)
```bash
       # Build cert/key
        ( [ $DO_REQ -eq 0 ] || $OPENSSL req $BATCH $NODES_REQ -new -newkey rsa:$KEY_SIZE \
                -keyout "$FN.key" -out "$FN.csr" $REQ_EXT -config "$KEY_CONFIG" $PKCS11_ARGS  )
```

Стало
```bash
       # Build cert/key
        ( [ $DO_REQ -eq 0 ] || $OPENSSL req $BATCH $NODES_REQ -new -newkey rsa:$KEY_SIZE \
                -keyout "$FN.key" -out "$FN.csr" $REQ_EXT -config "$KEY_CONFIG" $PKCS11_ARGS -subj "/C=$KEY_COUNTRY/ST=$KEY_PROVINCE/L=$KEY_CITY/O=$KEY_ORG/OU=$KEY_OU/CN=$KEY_CN/name=$KEY_NAME/emailAddress=$KEY_EMAIL" )
```
