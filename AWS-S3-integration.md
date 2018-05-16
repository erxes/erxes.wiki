By default erxes app doesn't save _any_ content on server disk. We integrated Amazon S3 API for erxes app.

Make sure your IAM user has proper access to S3 services and configure your erxes-app-api/.env file's following line.

```Shell
AWS_ACCESS_KEY_ID='your aws account access key'
AWS_SECRET_ACCESS_KEY='your aws account secret key'

AWS_BUCKET='aws bucket name'
AWS_PREFIX=''
```