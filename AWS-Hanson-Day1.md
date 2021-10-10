# 仮想サーバ  
  * 実践的なサーバ構築を実施する。  
  * RHELとWindowsサーバをパラメーターのとおり構築する。  
  * パッチ適用の自動化、EFSの利用、バックアップの統合管理、外部サービス(マカレル)による監視、構築の自動化を行う。  

## VPCの作成と設定
1. VPCを作成する。  
  IPv4CIDRブロック : 10.0.0.0/16

1. VPCをサブネットに分割する。  
  PublicSubnetA  : 10.0.1.0/24 : AZ-a  
  PrivateSubnetA : 10.0.2.0/24 : AZ-b   
  PublicSubnetB  : 10.0.3.0/24 : AZ-a   
  PrivateSubnetB : 10.0.4.0/24 : AZ-b  

1. VPCを設定する。  
  * インターネットゲートウェイを作成しVPCにアタッチする。  
  * NATゲートウェイを PublicSubnetA に作成する。  
    このハンズオンでは、NATゲートウェイをシングル構成にする。  
  * ルートテーブルを作成し、設定する。  
     rtb-Public  
     rtb-Private  
  * ルートテーブルをサブネットに関連付ける。  
  * VPCフローログを設定する。  
     * CloudWatchLogs に２週間保存する。  
     * S3 に 180日間保存する。  
     * S3 ライフサイクルを設定する。  
  * デフォルトセキュリティグループのルールを変更する。  
     https://docs.aws.amazon.com/ja_jp/securityhub/latest/userguide/securityhub-cis-controls.html  
     4.3 — すべての VPC のデフォルトセキュリティグループがすべてのトラフィックを制限するようにします。
  * 踏台サーバ(EC2)を PublicSubnetA に構築する。
  * 接続確認サーバ(EC2)を PrivateSubnetB に作成し、インターネットへ接続できることを確認する。
  
    * Macから接続する手順  
      $ cd /Users/[UserName]/Download  
      $ chmod 600 ./[KeyPairName]  
      $ scp ./[KeyPairName] -i [KeyPairName] ec2-user@[踏台サーバのPublicIPaddress]  
      $ ssh -i [KeyPariName] ec2-user@[踏台サーバのPublicIPaddress]  
      $ chmod 600 ./[KeyPairName]  
      $ ssh -i [KeyPariName] ec2-user@[接続確認サーバのPrivateIPaddress]  
      $ curl https://google.co.jp

    * WindowsPCから接続する手順  
      テラターム で [踏台サーバのPublicIPaddress]に接続する。  
      テラタームのメニュー > SCP で キーペアファイルを転送する。  
      テラタームで [踏台サーバのPublicIPaddress]に ssh 接続する。    
      $ chmod 600 ./[KeyPairName]  
      $ ssh -i [KeyPariName] ec2-user@[接続確認サーバのPrivateIPaddress]  
      $ curl https://google.co.jp

   * 接続確認用 EC2 を削除する。

## EC2の構築 
  RHELサーバとWindowsサーバを構築し、インスタンスを停止・起動しても、設定が維持されることを確認する。  

### RHEL  
  RHELサーバを以下のパラメーターで作成する。
  * RHEL8.x(8系の最新版)
  * 固定IPアドレス 10.0.2.10
  * ディスク / 100GB /data 10GB
  * CPU 2コア　
  * メモリ 8GB
  * ホスト名 web
  * FQDN web.[社員番号].example.local  

 Linuxは以下の設定を行う。  
 https://aws.amazon.com/jp/premiumsupport/knowledge-centerlinux-static-hostname-rhel7-centos7/  
 https://dev.classmethod.jp/articles/ec2-linux-network-conf-tips/  

### Windows
  Windowsサーバを以下のパラメーターで作成する。
  * Windows Server 2019
  * 固定IPアドレス 10.0.2.20
  * ディスク C:100GB E:10GB
  * CPU 2コア　
  * メモリ 8GB  
  * ホスト名 db  
  * FQDN db.[社員番号].example.local
  * Workグループ  

  Windowsは、AWS独自の設定は不要(?)だが念のため確認する。  
  https://docs.aws.amazon.com/ja_jp/AWSEC2/latest/WindowsGuide/ec2launch-v2.html

### RHEL、Windows共通の設定
* インスタンスに終了保護を設定する。

## Systems Manager
Systems Managerを利用して、セッション管理とパッチ管理を行う。  
https://docs.aws.amazon.com/ja_jp/systems-manager/latest/userguide/what-is-systems-manager.html  
https://dev.classmethod.jp/articles/systems-manager-quick-setup/  

### Session Manager
#### セットアップ
1. RHELにログインして SSMエージェントと　python をインストールする。WindowsServer2019はデフォルトで SSMエージェントがインストールされている。  
  $ sudo yum install -y https://s3.amazonaws.com/ec2-downloads-windows/SSMAgent/latest/linux_amd64/amazon-ssm-agent.rpm  
  $ sudo systemctl status amazon-ssm-agent 　
  $ sudo yum install @python36  

1. AWSコンソール > SSM Mansger > 高速セットアップ > Create
![ssm01](https://user-images.githubusercontent.com/14766563/136692246-fe231cba-61c5-4440-8560-c56da262c7d8.png)
1. Host Management を選択する。
![ssm02](https://user-images.githubusercontent.com/14766563/136692250-cf15937f-aee2-4c4c-a188-52e562444823.png)
1. Amazon CloudWatchにチェックを入れる。
![ssm03](https://user-images.githubusercontent.com/14766563/136692253-d2196ed4-8ebc-46f5-8fd9-2bcb017d2806.png)
1. 下図のとおり選択する。
![ssm04](https://user-images.githubusercontent.com/14766563/136692256-71c32c59-3600-4b3d-af5b-9fb7457949d9.png)
1. しばらく待つ
![ssm05](https://user-images.githubusercontent.com/14766563/136692259-93990aca-8568-4d8d-bab3-0f9173f7f274.png)
1. フリートマネージャーを開き、インスタンスが表示されていることを確認する。
![ssm06](https://user-images.githubusercontent.com/14766563/136692569-cc9f0aa1-31cf-49c9-b8ba-70bdfb59b3dc.png)

### セッションマネージャー
　　セッションマネージャーを開き、EC2インスタンスに接続できることを確認する。  
    https://docs.aws.amazon.com/ja_jp/systems-manager/latest/userguide/session-manager.html

### パッチマネージャー
　　パッチマネージャーを開き、今すぐパッチ適用を選択して、スキャンする。   
    https://docs.aws.amazon.com/ja_jp/systems-manager/latest/userguide/systems-manager-patch.html

## EFS
   EFSを利用してRHELの/data を置き換える。
1. 手順1
2. 手順2 

## Amazon FSx for Windows File Server(座学のみ)
FSx for Windowsを利用してWindows /data を置き換える。
https://aws.amazon.com/jp/blogs/news/webinar-fsx-title-2019/

## AWS Backup
AWS Backupを利用してバックアップ、リストアを統合管理する。
### バックアップ  
1. 手順1
2. 手順2
### リストア  
1. 手順1
2. 手順2

## パフォーマンス・ログ監視
### CloudWatch  
1. 手順1
2. 手順2
### マカレル  
1. 手順1
2. 手順2

# IaC
## CloudFormation
1. 手順1
2. 手順2
## Terraform
1. 手順1
2. 手順2