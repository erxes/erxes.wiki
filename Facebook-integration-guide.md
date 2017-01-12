1. Configure below keys in settings.json
  * `"FACEBOOK_APPS": [
    {
      "NAME": "app name",
      "ID": "app id",
      "VERIFY_TOKEN": "webhook's verify token",
      "ACCESS_TOKEN": "access token with manage_pages, page_messaging etc permissions"
    }
    ]`
  
  * Get ACCESS_TOKEN using https://developers.facebook.com/tools/explorer/, From Application combo select your test app
2. Configure ngrok 
  * install https://ngrok.com/
  * run ./ngrok http 7010 command
  * set ngrok url to app's APP_DOMAINS and SITE_URL

3. Configure webhook
  * Add product -> webhooks
  * Add product -> messenger
  * Add [ngrok url(https)]/service/facebook/[app id]/webhook-callback to webhook's callback_url
  * Messenger -> Webhooks -> subscribe page
  * test facebook account baldandombo@yahoo.com
  
  