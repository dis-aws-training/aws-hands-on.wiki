# EC2
1. VPC
* VPCを作成する。  
  IPv4CIDRブロック : 10.0.0.0/16

* VPCをサブネットに分割する。  
  PublicSubnetA  : 10.0.1.0/24 : AZ-a  
  PrivateSubnetA : 10.0.2.0/24 : AZ-b   
  PublicSubnetB  : 10.0.3.0/24 : AZ-a   
  PrivateSubnetB : 10.0.4.0/24 : AZ-b  

* VPCを設定する。  
  * NATゲートウェイを AZ-a と AZ-b の PublicSubnet に作成する。  
  * ルートテーブルを作成し、設定する。  
    rtb-Public  
    rtb-PrivateA  
    rtb-PrivateB  
     
      
  * ルートテーブルをサブネットに関連付ける。  
  * インターネットゲートウェイを作成しVPCにアタッチする。  
  * VPCフローログの設定  
    CloudwatchLogsに保存　保存期間２週間  
    S3に保存　保存期間180日 ライフサイクル設定
    
　* 
 PrivateSubnetからインターネットに接続できるように設定する。

2. EC2を作成する
## ホスト名の変更と、固定IPアドレス
## パッチ適用
## ネットワークストレージ
***
# 統合バックアップ、リストア
## 項目1
## 項目2
*** 
# Infrastructure as Code
## 項目1
## 項目２
# パフォーマンス監視、ログ監視応用
> ## 項目1
> ## 項目２