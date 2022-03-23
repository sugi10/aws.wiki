1. [StackSets前提](https://github.com/sugi10/aws/wiki/StackSets%E5%89%8D%E6%8F%90)
<br>全リージョンでCloudformationを実行するためのIAM Role作成。
2. CISベンチーマーク対応<br>
  [(1) 1.21 AWS IAM Access Analyzer が有効になっていることを確認します。](https://github.com/sugi10/aws/wiki/AccessAnalyzerEventBrigeSNS%E4%BD%9C%E6%88%90)<br>
  (2) 3.5 すべてのリージョンでAWS Configが有効になっていることを確認します。
    ア.　単一リージョンでAWS Configを有効にする。
       （ア）　S3バケット作成
       （イ）　IAMポリシー作成
       （ウ）　IAMロール作成
       （エ）　AWS Config　有効化　＋　稼働確認
    イ.　全リージョンでAWS Configを有効にする。
