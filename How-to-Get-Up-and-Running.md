## Current Set-Up

### Pre-Requisites

Docker - everything runs in containers (with the exception of using Atlas provisioned MongoDB)
Development and "testing" performed on a MacBook Pro (15-inch, 2017) running macOS High Seirra 10.13.5 woth Docker for Mac Version 18.06.0-ce-mac70 (26399) Stable with docker-compose

For development purposes if working on the node.js consumer then node.js needs to be installed.

To start the environment first navigate to the docker directory in the project:

```
cd mongodb_model_office/docker
```

Then run the following `docker-compose` command:

```
docker-compose -f docker-compose-modp.yml up
```

Monitor the output which currently goes to the terminal and you will see each of the container start.
Once complete then navigate to the `debezium` directory:

```
cd ../debezium
```

Then run the following command to set up an instance of Debzium Connect to monitor the MySQL instance:

```
curl -i -X POST -H "Accept:application/json" -H  "Content-Type:application/json" http://localhost:8083/connectors/ -d @register-mysql.json
```

===


