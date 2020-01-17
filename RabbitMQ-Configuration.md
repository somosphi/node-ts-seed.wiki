## Description:


### Docker-compose 
For docker-compose installation you need to follow the steps on this page [HERE](https://docs.docker.com/compose/install/).

### RabbitMQ Server 
After installing docker-compose, save the file.yaml to a specific directory:
```yaml 
version: '3'
services:
  rabbitmq:
    image: rabbitmq:3-management
    hostname: rabbit
    restart: unless-stopped
    ports:
      - "8080:15672"
      - "7000:5672"
    volumes:
      - rabbitmq-storage:/var/lib/rabbitmq
    environment:
      - RABBITMQ_DEFAULT_USER=admin
      - RABBITMQ_DEFAULT_PASS=admin
      - RABBITMQ_ERLANG_COOKIE="MY-SECRET-KEY-123"
volumes:
  rabbitmq-storage:
```


Via terminal, go to the directory where the file is located and run the following command:
`sudo docker-compose up -d
`

### Access to graphical interface

In the browser access the address **http://localhost:8080** with the username **admin** and password **admin** to access the messaging server management interface.

