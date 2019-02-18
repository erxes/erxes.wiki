erxes application stack mainly developed and tested on NodeJS 8.11 LTS, MongoDB 3.4 , 3.6 version, Redis 4.x version. Some of you may already installed different versions of NodeJS and MongoDB etc on your computer. If you want to start developing erxes application you may have to install another version of NodeJS, MongoDB etc.. I know this could be annoying and may require tremendous amount of work! To solve all these issues for once and for all we use docker heavily for this kind of task. All you need to have is [Docker](https://docs.docker.com/install/) and [docker-compose](https://docs.docker.com/compose/install/) installed.

Save this file as `docker-compose.yml` and clone repositories you want to work on. (develop branch)

```YAML
version: '3'
services:
  erxes:
    container_name: erxes
    build:
      dockerfile: ./Dockerfile.dev
      context: ./erxes
    ports:
      - "127.0.0.1:3000:3000"
    environment: # You can set environment variables from here.
      REACT_APP_CDN_HOST: http://localhost:3200
      REACT_APP_CDN_HOST_API: http://localhost:3100
      REACT_APP_API_URL: http://localhost:3300
      REACT_APP_API_SUBSCRIPTION_URL: ws://localhost:3300/subscriptions
      PORT: 3000
      NODE_ENV: development
      NODE_PATH: src
    volumes:
      - ./erxes:/usr/app/ # cloned repository will be mounted to docker container.
      - /usr/app/node_modules

  erxes-api:
    container_name: erxes-api
    build:
      dockerfile: ./Dockerfile.dev
      context: ./erxes-api
    command: yarn dev
    ports:
      - "127.0.0.1:3300:3300"
    depends_on:
      - mongo
      - redis
    environment:
      REDIS_HOST: redis
      NODE_ENV: production
      MONGO_URL: mongodb://mongo/erxes
      USE_REPLICATION: "false"
      HTTPS: "false"
      WIDGETS_DOMAIN: http://localhost:3200
      MAIN_APP_DOMAIN: http://localhost:3000
      DOMAIN: http://localhost:3300
      PORT: 3300
      NODE_ENV: development
    volumes:
      - ./erxes-api:/usr/app/
      - /usr/app/node_modules

  redis:
    image: redis:4-alpine
    container_name: redis
    ports:
      - "127.0.0.1:6379:6379"
    volumes:
      - ./redisdata:/data

  mongo:
    image: mongo:3.6
    container_name: mongo
    ports:
      - "127.0.0.1:27017:27017"
    volumes:
      - ./mongodata:/data/db
```