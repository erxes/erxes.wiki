## Installation script

```Shell
  curl https://raw.githubusercontent.com/erxes/erxes/master/scripts/install.sh | sh
```

## Manual install
This repository is the main web app of the erxes platform that consists of 2 other repositories:

- [API](https://github.com/erxes/erxes-api)
- [Widgets](https://github.com/erxes/erxes-widgets)

If you haven't installed **Node** yet [install nodejs](https://github.com/nodejs/node/wiki/Installation)

If you haven't installed **Yarn** yet on your machine:
```Shell
curl -o- -L https://yarnpkg.com/install.sh | sh
```

Clone erxes repository and install its dependencies:
```Shell
git clone https://github.com/erxes/erxes.git
cd erxes
yarn install
```

Create `.env.sample` from default settings file and configure it on your own:
```Shell
cp .env.sample .env.development
```

To start the app:
```Shell
yarn start
```

App is running at [http://localhost:3000](http://localhost:3000). You can **login** using the credential in the `.env.development`.

**We haven't done yet:** We need to run [API](https://github.com/erxes/erxes-api) and  [Widgets](https://github.com/erxes/erxes-widgets) to make our erxes app fully functional. Please jump to their repositories.