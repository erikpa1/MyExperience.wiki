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

3. Change IP adress on anchors [your IP].2

4. Scan anchors

5. For RTLS tracking create restriction groups

<img width="1186" height="824" alt="image" src="https://github.com/user-attachments/assets/786c8e3c-174c-44ea-860c-cfee61486e78" />
