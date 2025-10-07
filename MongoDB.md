# Mongo store

```
mongorestore --uri="mongodb+srv://<USERNAME>:<PASSWORD>@<MONGOURL>.global.mongocluster.cosmos.azure.com/?tls=true&authMechanism=SCRAM-SHA-256&retrywrites=false&maxIdleTimeMS=120000" ./<DATABASE_NAME>
```

# Mongo dump

```
mongodump --uri="mongodb+srv://<USERNAME>:<PASSWORD>@<MONGOURL>.global.mongocluster.cosmos.azure.com/?tls=true&authMechanism=SCRAM-SHA-256&retrywrites=false&maxIdleTimeMS=120000" --db <YOUR_DATABASE_NAME> --out ./<OUTPUT_FOLDER>
```




Via host:

```
mongodump --host <MONGOURL>.mongo.cosmos.azure.com:10255 --username <USERNAME> --password <PASSWORD> --ssl --authenticationDatabase admin --db <YOUR_DATABASE_NAME> --out ./<OUTPUT_FOLDER>
```