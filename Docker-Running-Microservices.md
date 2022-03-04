
## Docker running everything

### Creating a network

```
docker network create orion_network
```

### UI microservice

```
docker build --tag orion-ui . 

docker run -d -it --network orion_network --name orionUI -p 3002:3002 orion-ui
```

### Ingestor microservice

```
docker build --tag orion-ingestor . 

docker run -d -it --network orion_network --name orionIngestor -p 3001:3001 orion-ingestor
```

### Gateway microservice

```
docker build --tag orion-gateway . 

docker run -d -it --network orion_network --name orionGateway -p 4000:4000 orion-gateway
```


### Plot microservice

```
docker build --tag orion-plot . 

docker run -d -it --network orion_network --name orionPlot -p 8000:8000 orion-plot
```



### Registry microservice

``` 
docker pull mysql/mysql-server:latest

docker run -it --network orion_network --name registry-mysql -e MYSQL_ROOT_PASSWORD=admin -e MYSQL_DATABASE=requestLog -e MYSQL_USER=root -e MYSQL_PASSWORD=admin -d mysql/mysql-server:latest

```

```
docker build --tag orion-registry . 

docker run -d -it --network orion_network --name orionRegistry -p 8091:8091 orion-registry
```

##### RabbitMQ
'guest:guest` is the username:password, and now if we have to set it to a different password
```
docker run -d --hostname rabbit-host --name orionRabbit -it --network orion_network -p 5672:5672 -e RABBITMQ_DEFAULT_USER=guest -e RABBITMQ_DEFAULT_PASS=guest rabbitmq:3-management
```
