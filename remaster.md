# Настройка ремастера
## Необязательные утилиты
Для комфортной работы ставим утилиты
```bash
apt-get update
apt-get install net-tools aptitude sudo
dpkg-reconfigure locales
shutdown -r now
```

## Ставим git и git-lfs
Понадобиться для получения ansible скриптов 
```bash
apt-get install aptitude
apt-get install curl
curl -s https://packagecloud.io/install/repositories/github/git-lfs/script.deb.sh | bash
apt-get install git
apt-get install git-lfs
```

## Установка Ansible
```bash
apt-get install python-setuptools
easy_install pip
pip install ansible
/usr/local/bin/pip install ansible
```