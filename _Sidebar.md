1. [StackSets設定](https://github.com/sugi10/aws/wiki/StackSets%E5%89%8D%E6%8F%90)<br>
全リージョンでCloudformationを実行するためのIAM Role作成。
2. CISベンチーマーク対応<br>
  [(1) 1.21 AWS IAM Access Analyzer が有効になっていることを確認します。](https://github.com/sugi10/aws/wiki/AccessAnalyzer_EventBrigeSNS%E4%BD%9C%E6%88%90)<br>
  (2) 3.5 すべてのリージョンでAWS Configが有効になっていることを確認します。<br>
    ア.単一リージョンでAWS Configを有効にする。<br>
       [（ア）S3バケット作成](https://github.com/sugi10/aws/wiki/AWSConfig_IAM作成)<br>
       [（イ）IAM作成](https://github.com/sugi10/aws/wiki/AWSConfig_S3バケット作成)<br>
       [（ウ）AWSConfig有効化＋稼働確認](https://github.com/sugi10/aws/wiki/AWSConfig_単一リージョン有効化)<br>
    [イ.全リージョンでAWS Configを有効にする。](https://github.com/sugi10/aws/wiki/AWSConfig_全リージョン有効化)
