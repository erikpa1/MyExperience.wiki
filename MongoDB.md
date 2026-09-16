
# Backup management

## Mongo store

This is for Azure Cosmos MongoDB
```
mongorestore --uri="mongodb+srv://<USERNAME>:<PASSWORD>@<MONGOURL>.global.mongocluster.cosmos.azure.com/?tls=true&authMechanism=SCRAM-SHA-256&retrywrites=false&maxIdleTimeMS=120000" ./<DATABASE_NAME>
```

This is for local
```
mongorestore --uri="mongodb://localhost:27017/" ./<FolderWithDbFolders>
```

GZIP archive

```
 mongorestore --uri="mongodb://localhost:27017" --archive=./<FILENAME>.archive --nsFrom="<OLD_DB>.*" --nsTo="<NEW_DB>.*" --gzip
```

## Mongo dump

```
mongodump --uri="mongodb+srv://<USERNAME>:<PASSWORD>@<MONGOURL>.global.mongocluster.cosmos.azure.com/?tls=true&authMechanism=SCRAM-SHA-256&retrywrites=false&maxIdleTimeMS=120000" --db <YOUR_DATABASE_NAME> --out ./<OUTPUT_FOLDER>
```
```
mongodump --uri="mongodb://localhost:27017/" --db <DB_NAME>--out ./<EXPORT_FOLDER>
```

Via host:

```
mongodump --host <MONGOURL>.mongo.cosmos.azure.com:10255 --username <USERNAME> --password <PASSWORD> --ssl --authenticationDatabase admin --db <YOUR_DATABASE_NAME> --out ./<OUTPUT_FOLDER>
```

# Authorization

Edit config file:

```
security:
  authorization: enabled
```

With javascript create:

```
use <DATABASE_NAME>
db.createUser({
  user: "<USER_NAME>",
  pwd: "your-strong-password",
  roles: [ { role: "readWrite", db: "<DATABASE_NAME>" } ]
})
```

Use connection string:

```
mongodb://<USER_NAME>:<PASSWORD>@localhost:27017/<DATABASE_NAME>?authSource=<DATABASE_NAME>
```

Restart the service

# Mongo DB ubuntu docker

```
docker run -d \ --name mongodb \ --restart unless-stopped \ -p 127.0.0.1:27017:27017 \ -v mongodb-data:/data/db \ mongodb/mongodb-community-server:latest
```


