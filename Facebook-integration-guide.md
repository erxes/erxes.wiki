Erxes app can be integrated with facebook developer API and that means we can receive our Facebook pages' inbox messages directly to our erxes app's inbox. With the help of Facebook developer API we have many more possibilities, like receiving notifications about page comment, page post feed etc. There is an active development process going on this subject.

Requirements: 
- working sub domain pointing to your erxes-app-api server.
- facebook app's owner also must be an admin of facebook page that's going to connect.

First of all, we need to create facebook app and subscribe pages we want to connect to erxes app.

## Creating facebook app.

1. Go to https://developers.facebook.com and create new app.
2. Go to Products + and click on Messenger set up.
3. Now go to your `erxes-app-api` directory and open `.env` file and edit the line:
`FACEBOOK='[{"id":"Write here your facebook app id like: 383180935491012","name":"Write here your facebook application's name","verifyToken":"Write here your facebook app id again","accessToken":"Leave this unchanged for now"}]'`
4. Go to Messenger - Settings page and click on Set up webhooks fill the following:
Callback URL - https://erxesappapi.yourdomain.com/service/facebook/yourfacebookAppIDhere/webhook-callback
Verify Token - your app id
click verify and save.
5. Go to graph API explorer from Tools menu and choose your application from Application menu.
6. Click on Get Token button and select Get User Access Token.
7. Choose the following permissions from opening window and click on Get Access Token button.
- pages_messaging
- publish_pages
- pages_messaging_phone_number
- pages_messaging_subscriptions
- pages_show_list
- manage_pages
8. To be continued..