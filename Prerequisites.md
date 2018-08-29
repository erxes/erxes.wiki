There are a couple of pre-reqs for running _**erxes**_. This page outlines how to quickly install the things needed on an Ubuntu 16.04 server.

## Install Git
```Shell
sudo apt-get install git
```

## Install NodeJS
Official documentation [here](https://nodejs.org/en/download/package-manager/#debian-and-ubuntu-based-linux-distributions)
```Shell
curl -sL https://deb.nodesource.com/setup_8.x | sudo -E bash -
sudo apt-get install -y nodejs
```
_**Optional**_: install build tools

To compile and install native addons from npm you may also need to install build tools:
```Shell
sudo apt-get install -y build-essential
```

## Install Yarn
Official documentation [here](https://yarnpkg.com/lang/en/docs/install/#debian-stable)
```Shell
curl -sS https://dl.yarnpkg.com/debian/pubkey.gpg | sudo apt-key add -
echo "deb https://dl.yarnpkg.com/debian/ stable main" | sudo tee /etc/apt/sources.list.d/yarn.list
sudo apt-get update && sudo apt-get install yarn
```

## Install Redis server
```Shell
sudo apt-get install redis-server
sudo service redis-server start
```

## Install MongoDB

Official documentation [here](https://docs.mongodb.com/v3.6/tutorial/install-mongodb-on-ubuntu/)
```Shell
sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv 2930ADAE8CAF5059EE73BB4B58712A2291FA4AD5
echo "deb [ arch=amd64,arm64 ] https://repo.mongodb.org/apt/ubuntu xenial/mongodb-org/3.6 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-3.6.list
sudo apt-get update
sudo apt-get install -y mongodb-org
sudo service mongod start
```

### Install PM2
_**Optional**, but recommended in simple production setup._
```Shell
sudo npm install -g pm2
```

### Install Serve
_**Optional**, but recommended in simple production setup._
```Shell
sudo npm install -g serve
```