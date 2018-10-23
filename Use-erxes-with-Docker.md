## [Demo ready version](https://hub.docker.com/u/erxes/) | [Production ready version](https://github.com/erxes/erxes/wiki/Use-erxes-with-Docker#production-ready-version)

These images includes nodejs, yarn, git source code. If you want to try out erxes app on your machine, you don't have to clone this repository or install additional software on your machine. With the help of [Docker](https://docs.docker.com/) and [Docker Compose](https://docs.docker.com/compose/) we can start our application in a seconds without any additional configuration.

1. Create a new directory somewhere on your machine
2. Save this file as _docker-compose.yml_
3. Run **docker-compose up**
4. Now all we need to do is create admin account for erxes app.

`docker exec -it erxes-api bash` - run this command and you'll enter into erxes-api container.

`yarn initProject` - script will create admin account for you.

(username: admin@erxes.io , password: p4$$w0rd)

## ## 
By default:
* erxes main app will run on port 3000
* erxes-widgets-api will run on port 3100
* erxes-widgets will run on port 3200
* erxes-api will run on port 3300

```YAML
version: "3.5"
services:

  erxes:
    image: erxes/erxes:latest-demo
    container_name: erxes
    # If you want to change default env configs, uncomment lines and make changes.
    #environment:
    #  - REACT_APP_CDN_HOST=http://your_ip:3200
    #  - REACT_API_URL=http://your_ip:3300
    #  - REACT_API_SUBSCRIPTION_URL=ws://your_ip:3300/subscriptions
    ports:
    # You may don't want to open your service to internet, if you want to open the docker service on your LAN just change the IP
      - "127.0.0.1:3000:3000"
    networks:
      - erxes-net

  erxes-widgets-api:
    image: erxes/erxes-widgets-api:latest-demo
    container_name: erxes-widgets-api
    # If you want to change default env configs, uncomment lines and make changes.
    environment:
    #  - MAIN_API_URL=http://your_ip:3300/graphql
      - MONGO_URL=mongodb://mongo/erxes
    # You may don't want to open your service to internet, if you want to open the docker service on your LAN just change the IP
    ports:
      - "127.0.0.1:3100:3100"
    depends_on:
      - mongo
      - redis
    networks:
      - erxes-net

  erxes-api:
    image: erxes/erxes-api:latest-demo
    container_name: erxes-api
    # If you want to change default env configs, uncomment lines and make changes.
    environment:
      - REDIS_HOST=redis
      - MONGO_URL=mongodb://mongo/erxes
    #  - DOMAIN='http://your_ip:3300'
    #  - MAIN_APP_DOMAIN=http://your_ip:3000
    # You may don't want to open your service to internet, if you want to open the docker service on your LAN just change the IP
    ports:
      - "127.0.0.1:3300:3300"
    depends_on:
      - mongo
      - redis
    networks:
      - erxes-net

  erxes-widgets:
    image: erxes/erxes-widgets:latest-demo
    container_name: erxes-widgets
    # If you want to change default env configs, uncomment lines and make changes.
    #environment:
    #  - ROOT_URL=http://your_ip:3200
    #  - MAIN_API_URL=http://your_ip:3300
    #  - API_GRAPHQL_URL=http://your_ip:3100
    #  - API_SUBSCRIPTION_URL=ws://your_ip:3300/subscriptions
    # You may don't want to open your service to internet, if you want to open the docker service on your LAN just change the IP
    ports:
      - "127.0.0.1:3200:3200"
    networks:
      - erxes-net

  redis:
    image: redis:4-alpine
    container_name: redis
    # You may don't want to open your service to internet, if you want to open the docker service on your LAN just change the IP
    ports:
      - "127.0.0.1:6379:6379"
    networks:
      - erxes-net
    # Redis will save its data into ./redisdata folder.
    volumes:
      - ./redisdata:/data

  mongo:
    image: mongo:3.4
    container_name: mongo
    # You may don't want to open your service to internet, if you want to open the docker service on your LAN just change the IP
    ports:
      - "127.0.0.1:27017:27017"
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

***

Dockerfiles used to create these demo ready images.

### erxes

```Dockerfile
FROM node:8-slim
ARG DEBIAN_FRONTEND=noninteractive
RUN apt-get update && \
    apt-get install -y \
    git && \
    rm -rf /var/lib/apt/lists/*
WORKDIR /erxes/
RUN git clone https://github.com/erxes/erxes.git .
RUN git checkout develop
RUN cp .env.sample .env && yarn install
EXPOSE 3000
CMD ["yarn", "start"]
```

### erxes-widgets-api

```Dockerfile
FROM node:8-slim
ARG DEBIAN_FRONTEND=noninteractive
RUN apt-get update && \
    apt-get install -y \
    git && \
    rm -rf /var/lib/apt/lists/*
WORKDIR /erxes-widgets-api/
RUN git clone https://github.com/erxes/erxes-widgets-api.git .
RUN git checkout develop
RUN cp .env.sample .env && yarn install
EXPOSE 3100
CMD ["yarn", "dev"]
```

### erxes-widgets

```Dockerfile
FROM node:8-slim
ARG DEBIAN_FRONTEND=noninteractive
RUN apt-get update && \
    apt-get install -y \
    git && \
    rm -rf /var/lib/apt/lists/*
WORKDIR /erxes-widgets/
RUN git clone https://github.com/erxes/erxes-widgets.git .
RUN git checkout develop
RUN cp .env.sample .env && yarn install
EXPOSE 3200
CMD ["yarn", "dev"]
```

### erxes-api

```Dockerfile
FROM node:8-slim
ARG DEBIAN_FRONTEND=noninteractive
RUN apt-get update && \
    apt-get install -y \
    git && \
    rm -rf /var/lib/apt/lists/*
WORKDIR /erxes-api/
RUN git clone https://github.com/erxes/erxes-api.git .
RUN git checkout develop
RUN cp .env.sample .env && yarn install
EXPOSE 3300
CMD ["yarn", "dev"]
```

## [Production ready version](https://hub.docker.com/u/erxes/)

***

Dockerfiles used to create these production ready images.

Use command `docker build -t yourid/erxes --build-arg CACHEBUST=$(date +%s) .` to build the image without cache.
- [Ref1](https://github.com/moby/moby/issues/1996#issuecomment-172606763),  [Ref2](http://dev.im-bot.com/docker-select-caching/)

### nginx

_Place nginx.conf, default.conf files in the same directory as Dockerfile of erxes._

example `/etc/nginx/nginx.conf` file:
```
user  nginx;
worker_processes  1;
worker_rlimit_nofile 100000;

error_log  /var/log/nginx/error.log warn;
pid        /var/run/nginx.pid;


events {
    worker_connections 1024;
}


http {
    include       /etc/nginx/mime.types;
    default_type  application/octet-stream;

    log_format  main  '$remote_addr - $remote_user [$time_local] "$request" '
                      '$status $body_bytes_sent "$http_referer" '
                      '"$http_user_agent" "$http_x_forwarded_for"';

    access_log  /var/log/nginx/access.log  main;

    sendfile on;
    tcp_nopush on;
    tcp_nodelay on;

    server_tokens off;

    keepalive_timeout 30;

    gzip  on;
    gzip_disable "msie6";

    gzip_vary on;
    gzip_proxied expired no-cache no-store private auth;
    gzip_comp_level 4;
    gzip_buffers 16 8k;
    gzip_http_version 1.1;
    gzip_min_length 1000;
    gzip_types text/plain text/css application/json application/javascript text/xml application/xml application/xml+rss text/javascript;

    include /etc/nginx/conf.d/*.conf;

    reset_timedout_connection on;
}
```

example `/etc/nginx/conf.d/default.conf` file:

```
server {
    listen       80;
    server_name  erxes.domain;
    root   /usr/share/nginx/html;
    index  index.html index.htm;

    location / {
        try_files $uri /index.html;
    }
}
```

### erxes

```Dockerfile
FROM node:8-slim as build-deps
ARG DEBIAN_FRONTEND=noninteractive
RUN apt-get update && \
    apt-get install -y \
    git && \
    rm -rf /var/lib/apt/lists/*
WORKDIR /erxes/
ARG CACHEBUST=1
RUN git clone -b develop --single-branch --depth 1 https://github.com/erxes/erxes.git . && \
    cp .env.sample .env
RUN sed -i 's/localhost:3200/your-widgets-url/' .env && \
    sed -i 's/localhost:3300/your-api-url/' .env && \
    sed -i 's/http/https/' .env && sed -i 's/ws/wss/' .env   # Enable SSL, optional.
RUN yarn
RUN yarn build

FROM nginx:stable
COPY nginx.conf /etc/nginx/
COPY default.conf /etc/nginx/conf.d/
COPY --from=build-deps /erxes/build /usr/share/nginx/html
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

### erxes-api

```Dockerfile
FROM node:8-slim as build-deps
ARG DEBIAN_FRONTEND=noninteractive
RUN apt-get update && \
    apt-get install -y \
    git && \
    rm -rf /var/lib/apt/lists/*
WORKDIR /erxes-api/
ARG CACHEBUST=1
RUN git clone -b develop --single-branch --depth 1 https://github.com/erxes/erxes-api.git .
RUN git clone -b develop --single-branch --depth 1 https://github.com/erxes/erxes-widgets-api.git /erxes-widgets-api/   # erxes-api is using some code from erxes-widgets-api project, so either symlink or project has to be cloned on parallel directory. 
RUN yarn && yarn build
RUN mkdir /erxes-api/prod
RUN rsync -a /erxes-api/dist /erxes-api/prod/ && \
    rsync -a /erxes-api/node_modules /erxes-api/prod/ && \
    rsync /erxes-api/package.json /erxes-api/prod/ && \
    rsync /erxes-api/.env.sample /erxes-api/prod/.env

FROM node:8-slim
WORKDIR /erxes-api/
COPY --from=build-deps /erxes-api/prod /erxes-api
EXPOSE 3300
CMD ["yarn", "start"]
```

### erxes-widgets

```Dockerfile
FROM node:8-slim as build-deps
ARG DEBIAN_FRONTEND=noninteractive
RUN apt-get update && \
    apt-get install -y \
    git && \
    rm -rf /var/lib/apt/lists/*
WORKDIR /erxes-widgets/
ARG CACHEBUST=1
RUN git clone -b develop --single-branch --depth 1 https://github.com/erxes/erxes-widgets.git .
RUN yarn && yarn build
RUN mkdir /erxes-widgets/prod
RUN rsync -a /erxes-widgets/dist /erxes-widgets/prod/ && \
    rsync -a /erxes-widgets/node_modules /erxes-widgets/prod/ && \
    rsync /erxes-widgets/package.json /erxes-widgets/prod/ && \
    rsync -a /erxes-widgets/static /erxes-widgets/prod/ && \
    rsync /erxes-widgets/.env.sample /erxes-widgets/prod/.env

FROM node:8-slim
WORKDIR /erxes-widgets/
COPY --from=build-deps /erxes-widgets/prod /erxes-widgets
EXPOSE 3200
CMD ["yarn", "start"]
```
### erxes-widgets-api

```Dockerfile
FROM node:8-slim as build-deps
ARG DEBIAN_FRONTEND=noninteractive
RUN apt-get update && \
    apt-get install -y \
    git && \
    rm -rf /var/lib/apt/lists/*
WORKDIR /erxes-widgets-api/
ARG CACHEBUST=1
RUN git clone -b develop --single-branch --depth 1 https://github.com/erxes/erxes-widgets-api.git .
RUN yarn && yarn build
RUN mkdir /erxes-widgets-api/prod
RUN rsync -a /erxes-widgets-api/dist /erxes-widgets-api/prod/ && \
    rsync -a /erxes-widgets-api/node_modules /erxes-widgets-api/prod/ && \
    rsync /erxes-widgets-api/package.json /erxes-widgets-api/prod/ && \
    rsync /erxes-widgets-api/.env.sample /erxes-widgets-api/prod/.env

FROM node:8-slim
WORKDIR /erxes-widgets-api/
COPY --from=build-deps /erxes-widgets-api/prod /erxes-widgets-api
EXPOSE 3100
CMD ["yarn", "start"]
```