## [erxes on docker hub](https://hub.docker.com/u/erxes/)

Try out erxes app on your machine under 5 minute, without installing additional software on your machine.

1. Create a new directory somewhere on your machine
2. Save this file as `docker-compose.yml`
3. Run `docker-compose up -d` (To stop: `docker-compose down`)
4. Now all we need to do is create admin account for erxes app.

`docker exec -it erxes-api bash` - run this command and you'll enter into erxes-api container.

`yarn initProject` - script will create admin account for you.
```
(username: admin@erxes.io , password: erxes)
```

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
    image: erxes/erxes:docker-latest
    container_name: erxes
    environment:
      REACT_APP_CDN_HOST: http://localhost:3200
      REACT_APP_API_URL: http://localhost:3300
      REACT_APP_API_SUBSCRIPTION_URL: ws://localhost:3300/subscriptions
      NGINX_HOST: localhost
    ports:
      - "3000:80"
    networks:
      - erxes-net

  erxes-widgets-api:
    image: erxes/erxes-widgets-api:develop-latest
    container_name: erxes-widgets-api
    environment:
      NODE_ENV: production
      MAIN_API_URL: http://localhost:3300/graphql
      MONGO_URL: mongodb://mongo/erxes
    ports:
      - "3100:3100"
    depends_on:
      - mongo
    networks:
      - erxes-net

  erxes-api:
    image: erxes/erxes-api:develop-latest
    container_name: erxes-api
    environment:
      REDIS_HOST: redis
      NODE_ENV: production
      MONGO_URL: mongodb://mongo/erxes
      MAIN_APP_DOMAIN: http://localhost:3000
      DOMAIN: http://localhost:3300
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
    environment:
      MAIN_API_URL: http://localhost:3300
      API_SUBSCRIPTIONS_URL: ws://localhost:3300/subscriptions
      API_GRAPHQL_URL: http://localhost:3100/graphql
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
    # Redis data will be saved into ./redisdata folder.
    volumes:
      - ./redisdata:/data

  mongo:
    image: mongo:3.4
    container_name: mongo
    ports:
      - "27017:27017"
    networks:
      - erxes-net
    # MongoDB data will be saved into ./mongodata folder.
    volumes:
      - ./mongodata:/data/db

networks:
  erxes-net:
    driver: bridge
```

If you have trouble running erxes docker images, feel free to open [issue](https://github.com/erxes/erxes/issues).