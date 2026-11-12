
# First installation

1. Download **Raspberry Pi Imager**

https://www.raspberrypi.com/software/

2. Install OS as you wish, but remember your host name for SSH and ping connection:

<img width="700" alt="image" src="assets/raspberry-pi-5-01.png" />

Also remember **user name** you are using!


# Register Raspberry on your Wifi

1. Create hostname (remember it)

<img width="682" height="472" alt="image" src="assets/raspberry-pi-5-02.png" />

2. Add wifi

<img width="665" height="477" alt="image" src="assets/raspberry-pi-5-03.png" />


# USB-C SSH for new Raspberry PI 5 - This was working a little bit strange

1. to boot partition add:

bootfs/**config.txt**
```
//end of the line
dtoverlay=dwc2
```

<img height="218" alt="image" src="assets/raspberry-pi-5-04.png" />


bootfs/**cmdline.txt**
```
//end of the line
modules-load=dwc2,g_ether
```
<img width="700" alt="image" src="assets/raspberry-pi-5-05.png" />


2. create empty ssh file (no extension)
boot/**ssh**

3. You should see your berry as an gadget

<img width="700" alt="image" src="assets/raspberry-pi-5-06.png" />


4. Ping the device

<img width="984" height="480" alt="image" src="assets/raspberry-pi-5-07.png" />


```
ping 169.254.183.59
```

Than you can try to connect with SSH

```
ssh admin@berry1.local
```

