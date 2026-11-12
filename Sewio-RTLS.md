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

<img widht="400" alt="image" src="assets/sewio-rtls-01.png" />

# Problems

## Mixed synchronization

<img width="700" alt="image" src="assets/sewio-rtls-02.png" />



