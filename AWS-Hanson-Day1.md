# EC2 実践的なサーバ構築を実施する
## VPCの作成と設定
1. VPCを作成する。  
  IPv4CIDRブロック : 10.0.0.0/16

1. VPCをサブネットに分割する。  
  PublicSubnetA  : 10.0.1.0/24 : AZ-a  
  PrivateSubnetA : 10.0.2.0/24 : AZ-b   
  PublicSubnetB  : 10.0.3.0/24 : AZ-a   
  PrivateSubnetB : 10.0.4.0/24 : AZ-b  

1. VPCを設定する。  
  * NATゲートウェイを AZ-a の PublicSubnet に作成する。  
    このハンズオンでは、NATゲートウェイをシングル構成にする。
  * ルートテーブルを作成し、設定する。  
    rtb-Public  
    rtb-Private  
  * ルートテーブルをサブネットに関連付ける。  
  * インターネットゲートウェイを作成しVPCにアタッチする。  
  * VPCフローログを設定する。 
    CloudWatchLogsに２週間保存  
    S3に180日間保存 ライフサイクル設定
  * デフォルトセキュリティグループのルールを削除する。  
  * テスト用のEC２を作成し設定を確認して削除する。  

## EC2の構築
### RHEL
1. RHELを以下のパラメーターで作成する。
  * RHEL8.x
  * IPアドレス 10.0.2.1
  * ディスク / 100GB /data 10GB
  * CPU 2コア　メモリ 8GB
2. 固定IPアドレスを設定
1. ホストを変更する
1. resolve.conf の設定


### Windowsサーバを以下のパラメーターで作成する。
## Systems Manager
1. session Manager
1. PatchManager
## EFS 
***
# 統合バックアップ、リストア
## 項目1
## 項目2
*** 
# Infrastructure as Code
## 項目1
## 項目２
# パフォーマンス監視、ログ監視応用
## 項目1
## 項目２