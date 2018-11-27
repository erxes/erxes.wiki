## [erxes on docker hub](https://hub.docker.com/u/erxes/)

Try out erxes app on your machine under 1 minute, without installing additional software on your machine.

1. Create a new directory somewhere on your machine
2. Save this file as `docker-compose.yml`
3. Run **docker-compose up**
4. Now all we need to do is create admin account for erxes app.

`docker exec -it erxes-api bash` - run this command and you'll enter into erxes-api container.

`yarn initProject` - script will create admin account for you.

(username: admin@erxes.io , password: p4$$w0rd)

## ## 
By default:
* erxes main frontend app will run on port 3000
* erxes-widgets-api will run on port 3100
* erxes-widgets will run on port 3200
* erxes-api will run on port 3300

```YAML
version: "3"
services:
  erxes:
    image: erxes/erxes:develop-latest
    container_name: erxes
    # If you want to change default env configs, uncomment lines and make changes.
    #environment:
    #  - REACT_APP_CDN_HOST=http://your_ip:3200
    #  - REACT_API_URL=http://your_ip:3300
    #  - REACT_API_SUBSCRIPTION_URL=ws://your_ip:3300/subscriptions
    ports:
      - "3000:3000"
    networks:
      - erxes-net

  erxes-widgets-api:
    image: erxes/erxes-widgets-api:develop-latest
    container_name: erxes-widgets-api
    # If you want to change default env configs, uncomment lines and make changes.
    environment:
    #  - MAIN_API_URL=http://your_ip:3300/graphql
      - MONGO_URL=mongodb://mongo/erxes
    ports:
      - "3100:3100"
    depends_on:
      - mongo
      - redis
    networks:
      - erxes-net

  erxes-api:
    image: erxes/erxes-api:develop-latest
    container_name: erxes-api
    # If you want to change default env configs, uncomment lines and make changes.
    environment:
      - REDIS_HOST=redis
      - MONGO_URL=mongodb://mongo/erxes
    #  - DOMAIN='http://your_ip:3300'
    #  - MAIN_APP_DOMAIN=http://your_ip:3000
    ports:
      - "3300:3300"
    depends_on:
      - mongo
      - redis
    networks:
      - erxes-net

  erxes-widgets:
    image: erxes/erxes-widgets:develop-latest
    container_name: erxes-widgets
    # If you want to change default env configs, uncomment lines and make changes.
    #environment:
    #  - ROOT_URL=http://your_ip:3200
    #  - MAIN_API_URL=http://your_ip:3300
    #  - API_GRAPHQL_URL=http://your_ip:3100
    #  - API_SUBSCRIPTION_URL=ws://your_ip:3300/subscriptions
    ports:
      - "3200:3200"
    networks:
      - erxes-net

  redis:
    image: redis:4-alpine
    container_name: redis
    ports:
      - "6379:6379"
    networks:
      - erxes-net
    # Redis will save its data into ./redisdata folder.
    volumes:
      - ./redisdata:/data

  mongo:
    image: mongo:3.4
    container_name: mongo
    ports:
      - "27017:27017"
    networks:
      - erxes-net
    # MongoDB will save its data into ./mongodata folder.
    volumes:
      - ./mongodata:/data/db

networks:
  erxes-net:
    driver: bridge
```

If you have trouble running erxes docker images, feel free to open [issue](https://github.com/erxes/erxes/issues).