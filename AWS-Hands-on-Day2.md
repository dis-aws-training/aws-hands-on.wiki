# ネットワーク
+ プライベート接続型ネットワークを構築する  
+ セキュリティグループとNACLを設定する  
+ ネットワークログの分析を行う  

## VPNの説明資料  
https://d1.awsstatic.com/webinars/jp/pdf/services/202110_AWS_Black_Belt_Site-to-Site_VPN.pdf  

## AWS Hands-on for Beginners   
### VPC間およびAmazon VPCとオンプレミスのプライベートネットワーク接続 を実施する。   
https://pages.awscloud.com/JAPAN-event-OE-Hands-on-for-Beginners-Network2-2022-confirmation_426.html  

※VyOSのサブスクリプションを契約、変更しない。  
※開始前に、作成済みのVPCが2つ以内であることを確認する。本ハンズオンで3つのVPCを作成するため。  
※ハンズオン内のリージョンは研修で割り当てられたリージョンに読み替えて実施する。  
※VyOSは [VyOS Universal Router for AWS (Standard Support) - Legacy Listing]を選択する。  
※Cloud9が利用できないリージョンでは、CloudshellをVPC内部に作成して利用する。    

1. 前提知識の確認、前回のハンズオンの振り返り、本ハンズオンで構築する構成の紹介 10分  
2. Amazon VPC間を接続する背景/目的及び接続方法の紹介、VPCピアリング接続ハンズオンの概要 10分   
3. Amazon VPCとVPCピアリング接続の作成 15分  
   作成するリソース：VPCなど  
   名前タグの自動生成:Main または Peering  
   アベイラビリティゾーン (AZ) の数： 1  
   サブネット CIDR ブロックをカスタマイズ  
4. VPCピアリング接続の疎通確認 15分  
  Cloud9が起動できない場合は、MainVPCにパブリックIPを持つEC2を起動して接続確認する。  
5. Amazon VPCとオンプレミスを接続する背景/目的及び接続方法の紹介、AWS Site-to-Site VPNハンズオンの概要 10分  
6. Amazon VPCと仮想ルータの作成 15分  
  キーペアは、ED25519 pem形式で作成する  
  [VyOS Universal Router for AWS (Standard Support) - Legacy Listing]を選択する  
  サブスクリプションの設定は不要。「今すぐ購読」ボタンをクリックする。  
7. AWS Site-to-Site VPNの作成と仮想ルータの設定 20分   
8. ルート伝搬の設定とAWS Site-to-Site VPNの疎通確認 15分  
9. AWS Site-to-Site VPNの疎通確認 10分  
10. 本コースのまとめ、リソースの削除 10分  
※削除は実施せず、次の手順に進む  

### VPCピアリングとVPN接続をAWS Transit Gateway 経由の接続に変更する。  
　以下の資料を参考にして変更する。  
  + Transit Gatewayドキュメント  
  https://docs.aws.amazon.com/ja_jp/vpc/latest/tgw/what-is-transit-gateway.html  
  + Transit Gatewayブラックベルト  
  https://d1.awsstatic.com/webinars/jp/pdf/services/20191113_AWS-BlackBelt_Transit_Gateway.pdf
  + DevelopersIO  
  https://dev.classmethod.jp/articles/transit-gateway-vpc/  

### ネットワークログの分析を行う。　  
  「オンプレミスから、ピアリングVPCのEC2に接続できない」という問い合わせがあったと想定してネットワークログの調査を行う。  
1. 準備  
   + VPCFlowLogsを設定し、CloudWatchLogsに保存する。  
1. 調査  
   1. セキュリティグループ、ACL、ルートテーブルを確認する。  
   1. CloudWatch Logs Insights を使ってネットワークログ(VPCFlowLogs)を確認する。  
   1. VPC Reachability Analyzerを使って通信を確認する。  

以下の資料を参考にして調査する
  + CloudWatch Logs Insights を使用したログデータの分析  
    https://docs.aws.amazon.com/ja_jp/AmazonCloudWatch/latest/logs/AnalyzingLogData.html  
  + VPCフローログ用のクエリテンプレートを書いてみた  
    https://blog.serverworks.co.jp/extract-vpc-flow-logs  
  + VPC フローログ ユーザーガイド  
    https://docs.aws.amazon.com/ja_jp/vpc/latest/userguide/flow-logs.html
  + DevelopersIO  
    https://dev.classmethod.jp/articles/breaking-vpc-reachability-analyzer/  