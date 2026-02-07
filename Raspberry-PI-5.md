
# First installation

1. Download **Raspberry Pi Imager**

https://www.raspberrypi.com/software/

2. Install OS as you wish, but remember your host name for SSH and ping connection:

<img width="700" alt="image" src="https://github.com/user-attachments/assets/44615c32-abed-4ed1-b473-d0e969ba64ef" />

Also remember **user name** you are using!


# Register Raspberry on your Wifi

1. Create hostname (remember it)

<img width="682" height="472" alt="image" src="https://github.com/user-attachments/assets/4189bd38-7a67-4b25-bcc3-c1a8168ff5d3" />

2. Add wifi

<img width="665" height="477" alt="image" src="https://github.com/user-attachments/assets/affd9257-6c21-4689-a2e4-5d6717f5f127" />


# USB-C SSH for new Raspberry PI 5 - This was working a little bit strange

1. to boot partition add:

bootfs/**config.txt**
```
//end of the line
dtoverlay=dwc2
```

<img height="218" alt="image" src="https://github.com/user-attachments/assets/2555caae-b336-4b3e-9f5a-a79706b7f692" />


bootfs/**cmdline.txt**
```
//end of the line
modules-load=dwc2,g_ether
```
<img width="700" alt="image" src="https://github.com/user-attachments/assets/ead5fd00-4029-4a02-937c-ddde1c87f066" />


2. create empty ssh file (no extension)
boot/**ssh**

3. You should see your berry as an gadget

<img width="700" alt="image" src="https://github.com/user-attachments/assets/88a3adee-5769-4934-84a6-4ee702611af1" />


4. Ping the device

<img width="984" height="480" alt="image" src="https://github.com/user-attachments/assets/9028a503-6de5-46b3-a8c9-d15668b5225b" />


```
ping 169.254.183.59
```

Than you can try to connect with SSH

```
ssh admin@berry1.local
```

