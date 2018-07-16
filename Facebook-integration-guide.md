Erxes app can be integrated with facebook developer API and that means we can receive our Facebook pages' inbox messages directly to our erxes app's inbox. With the help of Facebook developer API we have many more possibilities, like receiving notifications about page comment, page post feed etc. There is an active development process going on this subject.

Requirements: 
- working sub domain with SSL pointing to your erxes-app-api server.
- facebook app's owner also must be an admin of facebook page that's going to connect.

First of all, we need to create facebook app and subscribe pages we want to connect to erxes app.

## Creating facebook app.

1. Go to https://developers.facebook.com and create new app.
2. Go to Products + and click on Messenger set up.
3. Now go to your `erxes-app-api` directory and open `.env` file and edit the line:
`FACEBOOK='[{"id":"Write here your facebook app id like: 383180935491012","name":"Write here your facebook application's name","verifyToken":"Write here your facebook app id again","accessToken":"Leave this unchanged for now. Copy paste access token from Step 9 here."}]'`
4. Go to Messenger - Settings page and click on Set up webhooks fill the following:

Callback URL - https://erxesappapi.yourdomain.com/service/facebook/yourfacebookAppIDhere/webhook-callback

Verify Token - your app id

Subscription Fields - Select **messages**
click verify and save.

5. Now subscribe pages that are going to use erxes app from webhooks. If you encounter permission error, generate token from **Token Generation** menu, select your page.
6. Go to graph API explorer from Tools menu and choose your application from Application menu.
7. Click on Get Token button and select Get User Access Token.
8. Choose the following permissions from opening window and click on Get Access Token button.
- pages_messaging
- publish_pages
- pages_messaging_phone_number
- pages_messaging_subscriptions
- pages_show_list
- manage_pages
8. Click on blue information button after Access Token and select Open in **Access Token Tool**.
9. Click on **Extend Access Token** button and copy paste the new long-lived access token into `erxes-app-api/.env` file. Rebuild and restart the app-api server.
10. Go to `erxes settings - integrations - add facebook page` fill the form and select the pages you want to connect. (Make sure you create new brand beforehand)