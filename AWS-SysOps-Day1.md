# モニタリング、ロギング、および修復
VPCを作成して、AWS Config を利用する。


## VPC

1. VPCを削除する。  
  研修開始前に自分のリージョンのVPCを削除する。  
  デフォルトVPCも削除する。  

1. VPCを作成する。  
  Name : VPC02  
  IPv4CIDRブロック : 10.0.0.0/21  

1. VPCを高可用性を維持するよう、3つのパブリック用サブネットと3つのプライベート用サブネットに分割する。  

1. インターネットゲートウェイを作成し、アタッチする。  

1. NATゲートウェイを作成し、アタッチする。  

1. パブリックサブネット用のルートテーブルを作成し、パブリックサブネットにアタッチする。  

1. プライベートサブネット用のルートテーブルを作成し、プライベートネットにアタッチする。  

1. Elastic IPアドレスを追加する。関連付けはしない。  


## AWS Config

構成評価  
1. Configのルールで VPCフローログが有効になっていることを評価する vpc-flow-logs-enabled を追加する。  

1. Configのダッシュボードで VPC02が 非準拠リソース として評価されることを確認する。  

1. VPCでVPC02のVPCフローログを作成する。  

1. ConfigでVPC02が 準拠リソース として評価されることを確認する。  

構成修復
1. Configのルールで eip-attached を追加する。  

1. eip-attached に、関連付けされていない Elastic IPアドレス を削除する修復アクション  AWS-ReleaseElasticIP を追加する。  

1. パラメータ AutomationAssumeRole を作成して指定する。  
参考 https://dev.classmethod.jp/articles/config-rule-automation-enable-s3-bucket-encryption/  

1. Configで修復アクションを実行し、VPC01の Elastic IPアドレス が削除されることを確認する。  

構成管理  
1. ConfigのリソースでVPCを表示する。  

1. リソースのタイムラインを表示し、イベントに設定変更の履歴が表示されることを確認する。

### 参考
AWS Config  
https://pages.awscloud.com/rs/112-TZM-766/images/20190618_AWS-Blackbelt_Config.pdf  
https://youtu.be/vnqX0gMj6jw  
https://www.youtube.com/watch?v=E8GY09aEwnE  
