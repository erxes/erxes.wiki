**New:** If you want to try out erxes _without installing any additional tools_ on your computer check out our [docker images](https://hub.docker.com/u/erxes/).

All you have to do is [docker](https://docs.docker.com/) and [docker-compose](https://docs.docker.com/compose/) installed on your computer. Read more [here](https://github.com/erxes/erxes/wiki/Use-erxes-with-Docker).

***


This repository is the main web app of the erxes platform that consists of 3 other repositories:

- [Widgets-API](https://github.com/erxes/erxes-widgets-api) - The GraphQL server shared by the erxes apps and widgets.
- [Widgets](https://github.com/erxes/erxes-widgets) - Embeddable widget scripts server for erxes
- [API](https://github.com/erxes/erxes-api) - API for erxes administration app

## Automatic installation script
Below script will clone all of erxes platform repositories and install necessary dependencies, required tools on your system.

```Shell
  curl https://raw.githubusercontent.com/erxes/erxes/master/scripts/install.sh | sh
```

## Manual installation

Following softwares are required to run **erxes**. If you haven't installed all of them yet, please go to following installation instructions. Make sure they're successfully running before starting erxes app. Erxes app is using default connection settings.

- [MongoDB](https://docs.mongodb.com/manual/installation/)

- [NodeJS](https://github.com/nodejs/node/wiki/Installation) version >= 4

- [Redis](https://redis.io/download)

- [Yarn](https://yarnpkg.com/en/docs/install)

Create a new directory for erxes app.

```Shell
mkdir erxes
cd erxes
```

### erxes

Clone erxes repository and install its dependencies:
```Shell
git clone https://github.com/erxes/erxes.git
cd erxes
yarn install
```

Start development server:

`yarn start`

Running servers:
- erxes web app: [http://localhost:3000](http://localhost:3000)

For production use:

`yarn build`

It will compile optimized static files in `build` folder.

You can serve it with your favorite HTTP server.

go back to main erxes directory

`cd ..`

***

### erxes WIDGETS-API

Clone erxes-api repository and install its dependencies:
```Shell
git clone https://github.com/erxes/erxes-widgets-api.git
cd erxes-widgets-api
yarn install
```

Start development server:

`yarn dev`

Start production server:

`yarn build`

`yarn start`

Running servers:

- GraphQL server: [http://localhost:3100/graphql](http://localhost:3100/graphql)
- GraphiQL: [http://localhost:3100/graphiql](http://localhost:3100/graphiql)
- Subscription server (websocket): [http://localhost:3100/subscriptions](http://localhost:3100/subscriptions)

go back to main erxes directory

`cd ..`

***

### erxes Widgets

Clone erxes-widgets repository and install its dependencies:
```Shell
git clone https://github.com/erxes/erxes-widgets.git
cd erxes-widgets
yarn install
```

Start development server:

`yarn dev`

Start production server:

`yarn build`

`yarn start`

Running servers:
- Widgets server: [http://localhost:3200](http://localhost:3200)
- Test chat widget url: [http://localhost:3200/test](http://localhost:3200/test)

You can generate or use existing chat widget script from [http://localhost:3000/settings/integrations](http://localhost:3000/settings/integrations) page.

go back to main erxes directory

`cd ..`

***

### erxes API

Clone erxes-app-api repository and install its dependencies:
```Shell
git clone https://github.com/erxes/erxes-api.git
cd erxes-api
yarn install
```

Start development server:

`yarn dev`

Start production server:

`yarn build`

`yarn start`

Running servers:
- API for erxes apps - [http://localhost:3300](http://localhost:3300)

***

## Configuration

Our application use [dotenv](https://github.com/motdotla/dotenv) to process the configuration.

Copy default settings from `.env.sample` file and configure it on your own:
```Shell
cp .env.sample .env
```

This configuration matches with the default configurations of other erxes platform repositories. For the first time run, you don't need to modify it.

By default erxes database is empty. To generate login credentials run following command in erxes-api directory.

`yarn loadInitialData`

This script will populate database with dummy data. You can now login using:

```
u: admin@erxes.io

p: p4$$w0rd
```

##
For production use, please see the [following](https://github.com/erxes/erxes/wiki/Production-build) wiki article.