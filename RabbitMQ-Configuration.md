## Description:
This page will describe settings for using RabbitMQ on the seed.

### Docker-compose 
For docker-compose installation you need to follow the steps on this page [HERE](https://docs.docker.com/compose/install/).

### 1. RabbitMQ Server 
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

### 2. Access to graphical interface

In the browser access the address **http://localhost:8080** with the username **admin** and password **admin** to access the messaging server management interface.

#### 2.1 Creating Virtual Hosts 

![](https://user-images.githubusercontent.com/20666714/72642217-9e096380-394a-11ea-9777-f91a28bde677.png)

1. Click on the **Admin** tab
2. Click on the **Virtual Hosts** side button
3. Enter the name of the virtual host (in this case "home")
4. Click on the **Add virtual host** button

#### 2.2 Creating Queues
![](https://user-images.githubusercontent.com/20666714/72643920-8207c100-394e-11ea-8fd7-066fc084ebb7.png)

1. Click on the **Queues** tab
2. Select the Virtual Host "work"
3. Enter the queue name
4. Select the **Lazy mode** argument via the link
5. Click the **Add queue** button

#### 2.3 Creating Exchanges
![](https://user-images.githubusercontent.com/20666714/72644218-4ae5df80-394f-11ea-80a3-8db40ca64023.png)

1. Click on the **Exchanges** tab
2. Select Virtual Host "work"
3. Enter exchange name
4. Select "direct" exchange **type**
5. Click the **Add exchange** button

#### 2.4 Binding Exchanges

1. Access the exchange created in the list (in the case "user.dx")
2. Enter the queue name previously created
3. Enter a name for the routing key
4. Click the **Bind** button


