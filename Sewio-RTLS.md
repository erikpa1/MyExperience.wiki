# Work with virtual machine

1. get ip adress
```
hostname -I
```

2. change static ip adress
```
cd /etc/netplan/
sudo nano 00-installer-config.yaml
sudo netplan apply
```