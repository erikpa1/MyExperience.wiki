
# Docker Tutorial

https://www.youtube.com/watch?v=6ET3G7GiqZA

**Default IP:** http://localhost:5678/

# Trouble shooting

## Can't connect local ollama

Try:

```
http://host.docker.internal:11434/
```


https://community.n8n.io/t/unable-to-connect-n8n-to-local-ollama-instance-econnrefused-error/90508/5

# Usage tutorial

https://www.youtube.com/watch?v=GIZzRGYpCbM

# Running as a service Windows

```
 nssm install MyDockerService "C:\Program Files\Docker\Docker\resources\bin\docker.exe" "run --rm --name my-container my-image"
 nssm set MyDockerService AppDirectory "C:\Program Files\Docker\Docker\resources\bin"
 nssm set MyDockerService DisplayName "My Docker Container Service"
 nssm set MyDockerService Description "Runs my Docker container"
 nssm set MyDockerService Start SERVICE_AUTO_START
```

*Repair path have to be /home/node/.n8n
<img width="400" alt="image" src="https://github.com/user-attachments/assets/16704976-f781-4ac3-acde-fc5de93f088c" />

