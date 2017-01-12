1. Configure below keys in settings.json
  * `"FACEBOOK_APPS": [
    {
      "NAME": "app name",
      "ID": "app id",
      "ACCESS_TOKEN": "access token with manage_pages, page_messaging etc permissions"
    }
    ]`
  
  * Get ACCESS_TOKEN using https://developers.facebook.com/tools/explorer/
2. Configure ngrok 
  * install https://ngrok.com/
  * run ./ngrok http 8080 command
  * set ngrok url to app's APP_DOMAINS and SITE_URL