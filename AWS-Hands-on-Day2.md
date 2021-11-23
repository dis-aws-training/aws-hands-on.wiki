# ネットワーク
+ プライベート接続型ネットワークを構築する  
+ セキュリティグループとNACLを設定する  
+ ネットワークログの分析を行う  

## AWS Hands-on for Beginners   
### VPC間およびAmazon VPCとオンプレミスのプライベートネットワーク接続 を実施する。  
https://pages.awscloud.com/JAPAN-event-OE-Hands-on-for-Beginners-Network2-updated-202009-reg-event-CP_873.html  

1. 前提知識の確認、前回のハンズオンの振り返り、本ハンズオンで構築する構成の紹介 10分  
   https://youtu.be/EoYKb8TUdY4
1. Amazon VPC間を接続する背景/目的及び接続方法の紹介、VPCピアリング接続ハンズオンの概要 10分   
   https://youtu.be/z1-eiVn8yyE
1. Amazon VPCとVPCピアリング接続の作成 15分  
   https://youtu.be/DEW23AbcGaU
1. VPCピアリング接続の疎通確認 15分  
   https://youtu.be/D2yfHVYarkg
1. Amazon VPCとオンプレミスを接続する背景/目的及び接続方法の紹介、AWS Site-to-Site VPNハンズオンの概要 10分  
   https://youtu.be/Hep1hWo1kFU
1. Amazon VPCと仮想ルータの作成 15分  
   https://youtu.be/75spib9M2XE
1. AWS Site-to-Site VPNの作成と仮想ルータの設定 15分   
   https://youtu.be/fcjGVluoU40
1. ルートテーブルの設定変更と仮想ルータの設定変更 15分  
   https://youtu.be/NykTKeMSn4M
1. AWS Site-to-Site VPNの疎通確認 15分  
   https://youtu.be/sk_fPGK9PLo
1. 本コースのまとめ、リソース削除 10分  
   ※研修の最後に実施する。  
   https://youtu.be/tG2_XtcZ3fo

### VPCピアリングとVPN接続をAWS Transit Gateway 経由の接続に変更する.  
  1. Transit Gatewayドキュメント  
  https://docs.aws.amazon.com/ja_jp/vpc/latest/tgw/what-is-transit-gateway.html  
  1. 参考  
  https://dev.classmethod.jp/articles/transit-gateway-vpc/  

### ネットワークログの分析を行う。　  
  「EC2に接続できない」という問い合わせがあったと想定してネットワークログの調査を行う。  
1. 準備  
   1. VPC内にEC2を作成する。  
   1. VPCFlowLogsを設定する。  
1. 調査  
   1. セキュリティグループ、ACL、ルートテーブルを確認する。  
   1. CloudWatch Logs Insightsを使ってネットワークログ(VPCFlowLogs)を確認する。  
     https://docs.aws.amazon.com/ja_jp/AmazonCloudWatch/latest/logs/AnalyzingLogData.html  
     https://blog.serverworks.co.jp/extract-vpc-flow-logs  
     https://docs.aws.amazon.com/ja_jp/vpc/latest/userguide/flow-logs.html
   1. VPC Reachability Analyzerの利用方法を確認する。  
    https://dev.classmethod.jp/articles/breaking-vpc-reachability-analyzer/  