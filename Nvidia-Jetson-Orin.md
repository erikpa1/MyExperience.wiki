

<img width="500" alt="image" src="https://github.com/user-attachments/assets/aa4f24b6-f71d-4007-a625-da73b52f3fbb" />



# MicroSD or SSD installation

https://www.youtube.com/watch?v=BaRdpSXU6EM&t=936s

Nvidia .zip SD image link

https://developer.nvidia.com/embedded/jetpack-sdk-622

<img width="684" height="474" alt="image" src="https://github.com/user-attachments/assets/528ce82a-a478-4c8c-acf1-26128b34f0a9" />

1. Balena etcher for flashing

https://etcher.balena.io/

2. ISO image

https://developer.nvidia.com/embedded/jetpack/downloads

3. Flash the image to Micro SD card, SD card have to at least 64 GB - app will not boot without it.

Known issues:
* you can't boot orin on smart monitor like Samsung Odyssey - it can't load bootload screen because 800 x 600 resolution.
* you need at least 64 GB SD card
* **FIRST** you plugin in display port - **SECOND** you turn on jetson 

# NemoClaw installation

Tutorial reference: https://www.youtube.com/watch?v=g2fzaLKNRLs


After installation:


**turtleassistant** is name of my container

```
nemoclaw turtleassistant connect
openclaw --version
openclaw tui //oens claw interface

openclaw dashboard --no-open //open WEB based dashboard
```
Use OpenShell:

```
openshell term
```

<img width="693" height="536" alt="image" src="https://github.com/user-attachments/assets/888b3a3f-88bb-4a0f-b4ad-ac0209911dd0" />





