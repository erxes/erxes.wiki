1. Configure below keys in settings.json
  * `"facebook": [
    {
      "name": "app name",
      "id": "app id",
      "verifyToken": "webhook's verify token",
      "accessToken": "access token with manage_pages, page_messaging etc permissions"
    }
    ]`
  
  * Get ACCESS_TOKEN using https://developers.facebook.com/tools/explorer/, From Application combo select your test app
2. Configure ngrok 
  * install https://ngrok.com/
  * run ./ngrok http 3000 command
  * set ngrok url to app's APP_DOMAINS and SITE_URL

3. Configure webhook
  * Add product -> webhooks
  * Add product -> messenger
  * Add [ngrok url(https)]/service/facebook/[app id]/webhook-callback to webhook's callback_url
  * Messenger -> Webhooks -> subscribe page
  * test facebook account vumujan@tech69.com, Dombo@123
  * this account must be added to app's test users
  
  