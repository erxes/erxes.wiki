## [Docker hub](https://www.docker.com/)

Pull images from [dockerhub](https://hub.docker.com/u/erxes/) and running all servers on [docker compose](https://docs.docker.com/compose/overview/).
```Shell
docker-compose -f scripts/docker-compose.yml up
```

Running servers from [mounted path](https://docs.docker.com/compose/compose-file/#volumes) where source code located.
```Shell
docker-compose -f scripts/docker-compose-v.yml up