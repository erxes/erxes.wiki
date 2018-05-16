1. Configure AWS account settings in `erxes-app-api/.env` like below

```Shell
AWS_SES_ACCESS_KEY_ID='aws account access key id'
AWS_SES_SECRET_ACCESS_KEY='aws account secret access key'
AWS_REGION='aws account region'
AWS_SES_CONFIG_SET='could be anything that you wanted to name your config'
AWS_SES_ENDPOINT='your app api domain'
``` 

* You can get your aws access key id and region from [here](https://console.aws.amazon.com/console/home)
, You can not get your current aws secret access key, however you can always create new one and claim newly created aws secret access key
* Make sure your IAM user has proper access to SNS and SES services.

2. Run `yarn engageSubscriptions` command to automatically create all the necessary configs for you

3. Before start sending email you should verify sender's email address through [here](https://console.aws.amazon.com/ses/home?#verified-senders-email:)