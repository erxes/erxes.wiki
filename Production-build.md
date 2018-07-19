In [Installation](https://github.com/erxes/erxes/wiki/Installation) page we mentioned production use. Here I'll try to explain in depth.

### erxes

`yarn build` command will compile production use ready optimized `build` folder.

Unlike development mode there is no server running at `localhost:3000`. Instead you can serve the `build` folder with your favorite HTTP web server like nginx or apache etc.

### erxes-api , erxes-widgets-api , erxes-widgets
`yarn build` command will compile production use ready optimized `dist` folder.

`yarn start ` command will run production server.

You can use `.env.production` `.env.development` etc different environment specific files, or you can use simply one `.env` file.

Note: To run all of these _erxes_ modules you'll need to open 3 separate console. To run these processes in background and manage them we use [PM2](http://pm2.keymetrics.io).