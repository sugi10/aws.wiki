AWSConfigのようにリージョナルサービスでかつ全リージョンで設定したい項目について、<br>
CloudFormationを複数リージョンで実行できるStackSetsがある。

StackSets実行の前提として、
[[新機能] CloudFormation StackSetsを試してみた](https://dev.classmethod.jp/articles/introducing-cloudformation-stacksets/)の通り、

```
・　AdministrationRole
・　StackSetsExecutionRole
```

の作成が必要となる。<br>
ページ内にリンクがあるCloudformationからリソースを作成すると楽。