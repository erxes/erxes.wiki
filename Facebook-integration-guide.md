Erxes app can be integrated with facebook developer API and that means we can receive our Facebook pages' inbox messages directly to our erxes app's inbox. With the help of Facebook developer API we have many more possibilities, like receiving notifications about page comment, page post feed etc. There is an active development process going on this subject.

Requirements: 
- working sub domain with SSL pointing to your erxes-api server.
- facebook app's owner also must be an admin of facebook page that's going to connect.

## Creating facebook app.

1. Go to https://developers.facebook.com and create new app.<br /> 
( Your application status must be "Live" )
2. Your application must have these permissions: <br /> 
`manage_pages, pages_show_list, pages_messaging, publish_pages, pages_messaging_subscriptions` <br />
(You can get these permissions through your App Review)
2. Go to you `erxes-api` directory and edit `.env` file like below: <br />
`FACEBOOK_APP_ID='Your Facebook application's ID'` <br />
`FACEBOOK_APP_SECRET='Your Facebook application's Secret code'` <br />
You can get these informations from `settings` => `basic` from right side menu.
3. You must have `Facebook Login` product set up.
4. Go to `Facebook Login` => `Settings` fill the field names `Valid OAuth Redirect URIs` like below: <br />
`<your erxes-api domain>/fblogin`
5. Now we are done on configurations. Go to your `App Store` => `Linked Accounts` to link your facebook accounts
