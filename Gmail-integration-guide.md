Erxes app can be integrated with Gmail API and that means we can receive our gmail inbox messages directly to our erxes app's inbox. With the help of gmail API we have many more possibilities, like realtime email synchronization, send & reply email etc. There is an active development process going on this subject.

Requirements:
- To create google project.
- Enable gmail api.
- Configure google cloud pub/sub.

Creating google project:
- Go to https://console.cloud.google.com/cloud-resource-manager and create new project.

Enable gmail api:
- Go to the APIs & Services/library & enable gmail api.
- Go to the APIs & Services/credentials & create new credentials.
- Copy `Client ID` & `Client secret` paste in your erxes-api/.env file. It looks like following example:

```shell
#.env
GOOGLE_CLIENT_ID = '234373437285-77p7rqijgrr7cshd0hfa7tsrf19j4qa5.apps.googleusercontent.com'
GOOGLE_CLIENT_SECRET = 'kE9hDkHqcA60TRbLg5rXd4yP'
```
Configure google cloud pub/sub:
- Go to https://console.cloud.google.com/cloudpubsub/enableApi & select your project.
- Enable api & create topic.
- On the topic we must create subscription which is shown on the right of the topic as 3 dots. Select `New subscrition` & create.
- Now grant publish rights on your topic. To do this, click on the topic & add member `serviceAccount:gmail-api-push@system.gserviceaccount.com` role as a pub/sub publisher.
- Then copy the topic & subscrition put it in erxes-api/.env file. It should looks like following example:
```shell
#.env
GOOGLE_TOPIC = "projects/nmtec.co:api-project-234373437285/topics/erxes"
GOOGLE_SUPSCRIPTION_NAME = "projects/nmtec.co:api-project-234373437285/subscriptions/erxes-subscription"
```



