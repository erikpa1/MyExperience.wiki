# Basics

## Editor

Editor can be downloaded via webpage URL without problem.

## Runtime

For runtime best way is use docker below.

# Runtime

Easiest way to install is by using docker.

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

OpenPLC usually run on port 8080. And default password and logins are the same: **"openplc"**
