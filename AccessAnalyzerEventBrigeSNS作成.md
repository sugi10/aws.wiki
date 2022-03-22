CISベンチマークの”1.21 AWS IAM Access Analyzer が有効になっていることを確認します。”に対応するため、<br>
Access Analyzer　のイベントをEventBrigeに経由でSNS（Eメール
）に通知するような<br>
AWSリソースをCloudformationで作成します。


* なお、2022/3/22時点でStackSetで作成できました。
* 稼働確認には、パブリックアクセスできるS3バケットを作成することで可能です。<br>
https://docs.aws.amazon.com/ja_jp/AmazonS3/latest/userguide/access-control-block-public-access.html
<br>

```
AWSTemplateFormatVersion: '2010-09-09'
Description: Create Access Analzer

Parameters:
  # アクセスアナライザー名
  AnalyzerName:
    Type: String

  # SNSトピック名
  TopicName:
    Type: String

  # SNSサブスクリプションのエンドポイント名
  Email:
    Type: String

  # EventBrige名
  EventBrigeName:
    Type: String

Resources:
  # アクセスアナライザー作成
  Analyzer:
    Type: AWS::AccessAnalyzer::Analyzer
    Properties:
      AnalyzerName: !Ref AnalyzerName
      Type: ACCOUNT

  # SNS作成
  NotificationTopic:
    Type: AWS::SNS::Topic
    Properties:
      TopicName: !Ref TopicName
      Subscription:
        - Endpoint: !Ref Email
          Protocol: email

  # SNSアクセスポリシー設定
  EventTopicPolicy:
    Type: AWS::SNS::TopicPolicy
    Properties:
      PolicyDocument:
        Statement:
          - Effect: Allow
            Principal:
              Service: events.amazonaws.com
            Action: 'sns:Publish'
            Resource: '*'
      Topics:
        - !Ref NotificationTopic

  # イベントブリッジ作成
  EventRule:
    Type: AWS::Events::Rule
    Properties:
      EventPattern:
        source:
          - "aws.access-analyzer"
        detail-type:
          - "Access Analyzer Finding"
      Name: !Ref EventBrigeName
      Targets:
        - Arn: !Ref NotificationTopic
          Id: AccessAnalyzer
```