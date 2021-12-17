# ネットワーク
+ プライベート接続型ネットワークを構築する  
+ セキュリティグループとNACLを設定する  
+ ネットワークログの分析を行う  

## VPNの説明資料  
https://d1.awsstatic.com/webinars/jp/pdf/services/202110_AWS_Black_Belt_Site-to-Site_VPN.pdf  

## AWS Hands-on for Beginners   
### VPC間およびAmazon VPCとオンプレミスのプライベートネットワーク接続 を実施する。   
https://pages.awscloud.com/JAPAN-event-OE-Hands-on-for-Beginners-Network2-updated-202009-reg-event-CP_873.html  

※開始前に、作成済みのVPCが2つ以内であることを確認する。本ハンズオンで3つのVPCを作成するため。 

1. 前提知識の確認、前回のハンズオンの振り返り、本ハンズオンで構築する構成の紹介 10分  
   https://youtu.be/gUKJ54KIAlQ
2. Amazon VPC間を接続する背景/目的及び接続方法の紹介、VPCピアリング接続ハンズオンの概要 10分   
   https://youtu.be/HIwYvTmqyYU
3. Amazon VPCとVPCピアリング接続の作成 15分  
   ※研修で割り当てられたリージョンを利用する。  
   https://youtu.be/sZPTOj3avqY
4. VPCピアリング接続の疎通確認 15分  
   https://youtu.be/zK9zBpuyutk
5. Amazon VPCとオンプレミスを接続する背景/目的及び接続方法の紹介、AWS Site-to-Site VPNハンズオンの概要 10分  
   https://youtu.be/OiBh_6IzGSo
6. Amazon VPCと仮想ルータの作成 15分  
   https://youtu.be/6IvK-xblWxA
7. AWS Site-to-Site VPNの作成と仮想ルータの設定 20分   
   https://youtu.be/e_UF-gI3TXQ  
   仮想ルータの設定修正箇所  
   https://pages.awscloud.com/rs/112-TZM-766/images/h4b-network2-part07_command.txt  
　 ※仮想ルーターのライセンス同意は表示されない場合があります。  
8. ルート伝搬の設定とAWS Site-to-Site VPNの疎通確認 15分  
   https://youtu.be/J4ta74g9ZHc
9. 本コースのまとめ、リソースの削除 10分  
   ※リソース削除は本日の研修の最後に実施する。  
   https://youtu.be/4APmDwss_Os  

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