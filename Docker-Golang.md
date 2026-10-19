
# Basic golang docker file

This is basic command for building docker container.

```docker
FROM golang:1.24.2-alpine

WORKDIR /app

COPY go.mod go.sum ./
RUN go mod download

Copy . .

EXPOSE 8080

CMD ["go", "run", "main.go"]
```

Now let's create env file for MongoDB:

```
MONGO_DB_CONN_STR="mongodb://host.docker.internal:27017"
```

Everything what runs outside docker world you have to access via **host.docker.internal** !


To test run of container can use:

```
docker run -d -p 8080:8080 --name <RUNNING_INSTANCE_NAME> --env-file .env <IMAGE_NAME>:<IMAGE_VERSION>
```

- 8080:8080 - <LOCALHOST_POST>:<CONTAINER_EXPOSED_PORT>

- **--env-file** means adding external file of environment config you can use, it in dotenv environmnent format.

# Docker compose file

Docker compose serves to run multiple docker files.

docker-compose.yaml

Exmpale:

```
services:
  web:
    depends_on:
      - api
  api:
    container_name: helloapi
    port:
       - 8080:8080
    environment:
       MONGODB_CONN_STR: "mongodb://host.docker.internal:27017"
```

After you have finished your docker compose file you can:

```
docker compose up -d
```
