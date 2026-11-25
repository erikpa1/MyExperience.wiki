# Basics

This tutorial is made from tutorial series directly from OpenPLC youtube channel:

https://www.youtube.com/watch?v=Il0bCK5Luto&list=PLd2hXTjeemb4yfqnxp-CN20pyPRzm3sJh&index=2

## Glosary

### Symbolics

* I - means input
* Q - means output
* X - means digital

### Modbus

Modbus is SCADA protocol which manages multiple PLC in one PLC.


## Editor

Editor can be downloaded via webpage URL without problem.

## Runtime

For runtime best way is use docker below.

# Runtime

OpenPLC usually run on port 8080. And default password and logins are the same: **"openplc"**. But on docker it can run in different configuration and port.

For installation go for following:

## Desktop runtime

For desktop emulation you can install OpenPlc runtime via docker.

```
docker pull ghcr.io/autonomy-logic/openplc-runtime:latest

docker run -d \
  --name openplc-runtime \
  -p 8443:8443 \
  --cap-add=SYS_NICE \
  --cap-add=SYS_RESOURCE \
  -v openplc-runtime-data:/var/run/runtime \
  ghcr.io/autonomy-logic/openplc-runtime:latest
```

## Raspberry PI

You have to install **WiringPi** for control GPIO pins - without this driver runtime will do nothing.

Go for their github:

https://github.com/WiringPi/WiringPi

<img width="500" alt="image" src="https://github.com/user-attachments/assets/9f45b7c2-b71c-4549-be83-a16342b7e01c" />

In tutorial there was *..hf version downloaded.

<img width="500" alt="image" src="https://github.com/user-attachments/assets/0118ce5d-9481-4255-a09c-f91fb7524a79" />

To Rasberry PI you can transfer this file view SCP. On you PC do:

```bash

cd Downloads/
scp wiringpi_3.20_armhf.deb <PI_USER>:<PI_IP_ADRESS>: # ":" means it's going to home folder

```

On your Pi execute:

```bash
sudo dpkg -i wiringpi_3.20_armhf.deb
```

Than we can start installing OpenPLC runtime:

```bash
git clone https://github.com/thiagoralves/OpenPLC_v3.git
cd OpenPLC_v3

#./install.sh [platform]

./install.sh rpi

```

You can also do:

```bash
./install.sh linux
```

this will technically work, but you will be not able to connect GPIO ports.

Now lets try if system is working:

```bash
system ctl status openplc
```

If system is running you can now go to the webpage on another device.

For new Pi you have to install hardware driver:

<img width="500" alt="image" src="https://github.com/user-attachments/assets/a49f900b-5aec-4b5e-9810-daceccda77b1" />

It will rebuild, recompile to enable OpenPLC runtime.

### Inputs outputs scheme

%IX.0.0 - %IX.0.7 means Gpio Pins from 0 to 7

