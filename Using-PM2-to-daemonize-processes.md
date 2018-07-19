To run processes in background and manage them we use [PM2](http://pm2.keymetrics.io).

### Install Pm2
`npm install pm2 -g`

### Pm2 common usage
`pm2 list` - display running processes

`pm2 logs` - display logs in realtime (`pm2 logs 0` - display logs of process id 0)

`pm2 save` - save current running process list

`pm2 startup` - daemonize pm2 for startup.

`pm2 delete "process id"` - delete process

`pm2 restart "process id"` - restart process

[More info](http://pm2.keymetrics.io/docs/usage/quick-start/)


***
### Use Pm2 to start erxes modules

**start erxes-api**

`cd erxes-api`

`yarn build`

`pm2 start dist --name "erxes-api"`

---
**start erxes-widgets**

`cd ../erxes-widgets`

`yarn build`

`pm2 start dist --name "erxes-widgets"`

---
**start erxes-widgets-api**

`cd ../erxes-widgets-api`

`yarn build`

`pm2 start dist --name "erxes-widgets-api"`