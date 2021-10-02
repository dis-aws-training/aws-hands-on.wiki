# EC2
1. VPCを作成する  
https://docs.aws.amazon.com/ja_jp/vpc/latest/userguide/what-is-amazon-vpc.html  
* 自分のリージョンにVPCを作成する。   
IPv4CIDRブロック : 10.0.0.0/16  
* VPCをサブネットに分割する。  
PublicSubnetA  : 10.0.1.0/24 : AZ-a  
PrivateSubnetA : 10.0.2.0/24 : AZ-b  
PublicSubnetB  : 10.0.3.0/24 : AZ-a  
PrivateSubnetB : 10.0.4.0/24 : AZ-b  
  
* NatGw、ルートテーブルを設定し、PrivateSubnetからインターネットに接続できるように設定する。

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