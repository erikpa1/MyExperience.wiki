
# USB-C SSH for new Raspberry PI 5

1. to boot partition add:

boot/**config.txt**
```
//end of the line
dtoverlay=dwc2
```

boot/**cmdline.txt**
```
//end of the line
dtoverlay=dwc2
```
2. create empty ssh file (no extension)
boot/**ssh**



