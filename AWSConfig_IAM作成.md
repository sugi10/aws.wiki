
* IAMロールとS3バケットはAWSConfigで一つを利用するため、<br>
まずは単一リージョンでAWSConfig有効化＋設定を行う。
* 事前にS3に保存するためのIAMポリシーを作成する。<br>
https://docs.aws.amazon.com/ja_jp/config/latest/developerguide/iamrole-permissions.html#iam-role-policies-S3-bucket


```
{
  "Version":"2012-10-17",
  "Statement":[
    {
      "Effect":"Allow",
      "Action":[
        "s3:PutObject",
        "s3:PutObjectAcl"
      ],
      "Resource":[
        "arn:aws:s3:::myBucketName/prefix/AWSLogs/myAccountID/*"
      ],
      "Condition":{
        "StringLike":{
          "s3:x-amz-acl":"bucket-owner-full-control"
        }
      }
    },
    {
      "Effect":"Allow",
      "Action":[
        "s3:GetBucketAcl"
      ],
      "Resource":"arn:aws:s3:::myBucketName"
    }
  ]
}
```

*　S3アクセスするためのIAMロールを作成し、事前に作成したS3ポリシーをアタッチする。



