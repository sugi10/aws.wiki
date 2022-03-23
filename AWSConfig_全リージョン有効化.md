* 全リージョンでAWS Configを有効化する。
* IAMロールは個別で記載する。

```

AWSTemplateFormatVersion: '2010-09-09'
Description: Enable Config

Parameters:
  # S3バケット名
  S3Bucket:
    Type: String

Resources:
  ConfigConfigurationRecorder:
    Type: AWS::Config::ConfigurationRecorder
    Properties:
      Name: default
      RecordingGroup:
        #　対象のリージョナルリソース全てを保管する。
        AllSupported: true
        #　グローバルリソースは記録しない
        IncludeGlobalResourceTypes: false
      RoleARN:
        !Sub arn:aws:iam::${AWS::AccountId}:role/**IAMロール**
  ConfigDeliveryChannel11:
    Type: AWS::Config::DeliveryChannel
    Properties:
      Name: default
      S3BucketName: !Ref S3Bucket

```
