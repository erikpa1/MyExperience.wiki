# Basics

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

You have to install **wiringrpi** for control GPIO pins - without this driver runtime will do nothing.
