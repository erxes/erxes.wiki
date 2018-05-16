1. Configure AWS account settings in `erxes-app-api/.env` like below

```Shell
AWS_ACCESS_KEY_ID='your aws account access key id'
AWS_SECRET_ACCESS_KEY='your aws account secret key'

AWS_BUCKET='aws bucket name'
AWS_PREFIX=''
```

* You can get your aws access key id and region from [here](https://console.aws.amazon.com/console/home)
, You can not get your current aws secret access key, however you can always create new one and claim newly created aws secret access key
* Make sure your IAM user has proper access to S3 services.