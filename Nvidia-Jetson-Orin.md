

<img width="500" alt="image" src="assets/nvidia-jetson-orin-01.png" />



# MicroSD or SSD installation

https://www.youtube.com/watch?v=BaRdpSXU6EM&t=936s

Nvidia .zip SD image link

https://developer.nvidia.com/embedded/jetpack-sdk-622

<img width="684" height="474" alt="image" src="assets/nvidia-jetson-orin-02.png" />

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

<img width="693" height="536" alt="image" src="assets/nvidia-jetson-orin-03.png" />





