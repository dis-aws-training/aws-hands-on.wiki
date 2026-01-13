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

***

# 事前確認  
### VPC  
 * onpremises-vpc 192.168.0.0/16  
 * main-vpc       10.0.0.0/16    
### ルートテーブル  
 * main-rtb-public  
  0.0.0.0/0   igw-xxxxx  
  10.0.0.0/16 local  
 * onpremises-rtb-public  
  0.0.0.0/0      igw-xxxxx  
  192.168.0.0/16 local  
  
# VPN接続  
1. onpremises-vpc(オンプレミス)の public subnet に EC2(ルータ)を構築する  
   * OS：Ubuntu  
   * インスタンスタイプ: t3.micro  
   * ネットワーク：onpremises-vpc , public subnet  
   * セキュリティグループ：インバウンド　すべてのトラフィックを許可  
   * 構築後に、アクション > ネットワーキング > ソース宛先チェックを変更 > 送信元/送信先チェックを変更 を停止する  
   * 構築後に、Elastic IP アドレスを関連付ける   

1. カスタマーゲートウェイを登録する  
   * IPアドレス：手順1で作成したEC2のパブリックIPアドレス  
    
1. main-vpc(AWS) に仮想プライベートゲートウェイを構築する  
   * デフォルト設定で作成する  
   * VPC main-vpc(AWS)にアタッチする  
  
1. Site-to-site VPN接続を作成する  
   * 仮想プライベートウェイ　手順2で作成したものを指定  
   * カスタマーゲートウェイ　手順3で作成したものを指定  
   * ルーティングオプション　静的  
   * 静的IPプレフィクス　　　192.168.0.0/16  
   * ローカルIPv4　　　　　　192.168.0.0/16  
   * リモートIPv4　　　　　　10.0.0.0/16  
  
1. VPNの設定をダウンロードする  
　VPN接続の状態が利用可能になったら、設定をダウンロードする  
   * ベンダー：Generic  
  
1. EC2(ルータ)にログインして設定する  
   * SSHで接続するときのOSユーザー名：ubuntu     
   * 設定を変更  
     #vi /etc/sysctl.conf  
```
net.ipv4.ip_forward = 1  
net.ipv6.conf.all.forwarding = 1  
net.ipv4.conf.all.accept_redirects = 0  
net.ipv4.conf.all.send_redirects = 0  
```
   * 設定を反映  
     #sysctl -p  
   * StrongSwanをインストール  
     #apt install strongswan　-y  
   * 設定ファイルを変更  
     #vi /etc/ipsec.conf  
```
config setup
     charondebug="ike 2, knl 2, cfg 2"
     uniqueids=no
 
conn aws-tunnel-1
    type=tunnel
    auto=start
    keyexchange=ikev2
    authby=psk
    leftid=<IPSec Tunnel #1 Outside IP Addresses: Customer GatewayのIPアドレス>
    leftsubnet=192.168.0.0/16
    right=<IPSec Tunnel #1 Outside IP Addresses: Virtual Private GatewayのIPアドレス>
    rightsubnet=10.0.0.0/16
    aggressive=no
    ikelifetime=28800s
    lifetime=3600s
    margintime=270s
    rekey=yes
    rekeyfuzz=100%
    fragmentation=yes
    replay_window=1024
    dpddelay=30s
    dpdtimeout=120s
    dpdaction=restart
    ike=aes128-sha1-modp1024
    esp=aes128-sha1-modp1024
    keyingtries=%forever


conn aws-tunnel-2
    type=tunnel
    auto=start
    keyexchange=ikev2
    authby=psk
    leftid=<IPSec Tunnel #2 Outside IP Addresses: Customer GatewayのIPアドレス>
    leftsubnet=192.168.0.0/16
    right=<IPSec Tunnel #2 Outside IP Addresses: Virtual Private GatewayのIPアドレス>
    rightsubnet=10.0.0.0/16
    aggressive=no
    ikelifetime=28800s
    lifetime=3600s
    margintime=270s
    rekey=yes
    rekeyfuzz=100%
    fragmentation=yes
    replay_window=1024
    dpddelay=30s
    dpdtimeout=120s
    dpdaction=restart
    ike=aes128-sha1-modp1024
    esp=aes128-sha1-modp1024
    keyingtries=%forever

```
   * 設定ファイルを変更  
     vi /etc/ipsec.secrets  
```
 <IPSec Tunnel #1 Outside IP Addresses: Customer GatewayのIPアドレス> < IPSec Tunnel #1 Outside IP Addresses: Virtual Private GatewaのIPアドレス> : PSK "<IPSec Tunnel #1の- Pre-Shared Key>"  
 <IPSec Tunnel #2 Outside IP Addresses: Customer GatewayのIPアドレス> < IPSec Tunnel #2 Outside IP Addresses: Virtual Private GatewaのIPアドレス> : PSK "<IPSec Tunnel #2の- Pre-Shared Key>"   
 例  
 56.114.17.255 18.228.237.255 : PSK "xxxxxxxxxxxLOdiUAzzdjGvnI4BTQFUL"  
 56.114.17.255 177.71.176.255 : PSK "xxxxxxxxxxx3yc41lIvrKeZLhSbpMe5A"  
```
   * 再起動  
     #ipsec restart  
   * ステータス確認  
     #ipsec status  
```
aws-tunnel-2[2]: ESTABLISHED 5 seconds ago, 192.168.10.78
aws-tunnel-2{2}:  INSTALLED, TUNNEL, reqid 2, ESP in UDP SPIs: 
aws-tunnel-2{2}:   192.168.0.0/16 === 10.0.0.0/16
aws-tunnel-1[1]: ESTABLISHED 5 seconds ago, 192.168.10.78
aws-tunnel-1{1}:  INSTALLED, TUNNEL, reqid 1, ESP in UDP SPIs: 
aws-tunnel-1{1}:   192.168.0.0/16 === 10.0.0.0/16
```  
1. AWSコンソールでVPN接続のトンネルステータスがアップになることを確認する。  
  
1. ルートテーブルを編集する  
   ルートテーブル  
   * main-rtb-public  
     0.0.0.0/0   igw-xxxxx  
     10.0.0.0/16 local  
     192.168.0.0/16 <仮想プライベートゲートウェイ>追加    
  
   * onpremises-rtb-public  
     0.0.0.0/0      igw-xxxxx  
     192.168.0.0/16 local  
     10.0.0.0/16    <EC2のNIC>追加    
  
1. オンプレミスVPCとメインVPCで相互に通信できることを確認する  
    onpremises-vpc 192.168.0.0/16 のパブリックサブネットにEC2を構築する  
    main-vpc       10.0.0.0/16    のパブリックサブネットにEC2を構築する    
    相互に通信できることを確認する。  
***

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