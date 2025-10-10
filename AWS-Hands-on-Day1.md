# 仮想サーバ
  + 実践的なサーバ構築を実施する。  
  + RHELとWindowsサーバを詳細設定書のとおり構築する。  
  + パッチ適用の自動化、EFS利用、バックアップの統合管理、外部サービスによる監視、構築の自動化を行う。  

## VPCの作成と設定
1. VPCを作成する。  
  Name : VPC01  
  IPv4CIDRブロック : 10.0.0.0/16  

1. VPCをサブネットに分割する。  
    + PublicSubnetA  : 10.0.1.0/24 : AZ-a  
    + PrivateSubnetA : 10.0.2.0/24 : AZ-a  
    + PublicSubnetB  : 10.0.3.0/24 : AZ-b  
    + PrivateSubnetB : 10.0.4.0/24 : AZ-b  

1. VPCを設定する。  
    + インターネットゲートウェイを作成しVPCにアタッチする。  
    + NATゲートウェイを PublicSubnetA に作成する。  
      このハンズオンでは、NATゲートウェイをシングル構成にする。  
      冗長化する場合は以下を参考にする。  
      https://dev.classmethod.jp/articles/tsnote-nat-gateway-notification-redundancy/  
    + ルートテーブルを作成し、設定する。  
      rtb-Public : 0.0.0.0/0 をインターネットゲートウェイに設定する。  
      rtb-Private : 0.0.0.0/0 をNATゲートウェイに設定する。
    + ルートテーブルをサブネットに関連付ける。  
    + VPCフローログを設定する。保存先のCloudWatchLogsとS3は新規作成する。
      + CloudWatchLogs に２週間保存する。  
      + S3 に 180日間保存する。  
        + ライフサイクルルール で、「オブジェクトの現行バージョンを有効期限切れにする」を設定する。 
      + ロールは以下を参考にする。 
        https://docs.aws.amazon.com/ja_jp/vpc/latest/userguide/flow-logs-cwl.html 
    + デフォルトセキュリティグループのルールを変更する。  
      https://docs.aws.amazon.com/ja_jp/securityhub/latest/userguide/securityhub-cis-controls.html#securityhub-cis-controls-4.3  
        `4.3 — すべての VPC のデフォルトセキュリティグループがすべてのトラフィックを制限するようにします。  `  
        `デフォルトのセキュリティグループごとに、[インバウンド] タブを選択し、すべてのインバウンドルールを削除します。  `  
        `+ デフォルトのセキュリティグループごとに、[アウトバウンド] タブを選択し、すべてのアウトバウンドルールを削除します。  `  
    + キーペアを作成する。キーペアタイプ ED25519 キーファイル形式 .pem   　
    + 踏台サーバ(AmazonLinux2023)を PublicSubnetA に構築する。  
    + 接続確認サーバ(AmazonLinux2023)を PrivateSubnetA に作成する。  
    + 踏み台サーバを経由して、接続確認サーバに接続しインターネットへ接続できることを確認する。  
  
      + Macから接続確認サーバへ接続する手順  
        $cd /Users/[UserName]/Download  
        $chmod 600 ./[KeyPairName]  
        $scp ./[KeyPairName] -i [KeyPairName] ec2-user@[踏台サーバのPublicIPaddress]:/home/ec2-user/  
        $ssh -i [KeyPariName] ec2-user@[踏台サーバのPublicIPaddress]  
        $chmod 600 ./[KeyPairName]  
        $ssh -i [KeyPariName] ec2-user@[接続確認サーバのPrivateIPaddress]  
        $curl https://www.google.com  

      + WindowsPCから接続確認サーバへ接続する手順  
        テラターム で [踏台サーバのPublicIPaddress]に接続する。  
        テラタームのメニュー > SCP で キーペアファイルを転送する。  
        テラタームで [踏台サーバのPublicIPaddress]に ssh 接続する。  
        $chmod 600 ./[KeyPairName]  
        $ssh -i [KeyPariName] ec2-user@[接続確認サーバのPrivateIPaddress]  
        $curl https://www.google.com  

    + 接続確認サーバを削除する。踏台サーバは残す。

## EC2の構築
  RHELサーバとWindowsサーバを構築する。インスタンスを停止・起動しても設定が維持されることを確認する。  

### RHEL
  RHELサーバをPrivateSubnetに以下のパラメーターで作成する。  
  + OS: RHEL9.x(9系の最新版)  
  + 固定IPアドレス: 10.0.2.10  
  + ディスク1: / 100GB  
  + ディスク2: /data 10GB  
  + CPU: 2コア  
  + メモリ: 8GB  
  + ホスト名: web   
  + セキュリティグループを新規作成する。  
  + キーペアのタイプは ED25519 を選択する。  
  + Apache HTTP Server をインストールする。  

  Linuxは以下の設定を行う  
   + ホスト名設定  
     https://aws.amazon.com/jp/premiumsupport/knowledge-center/linux-static-hostname-rhel7-centos7/   
   + ディスクをマウントする。  
     https://dev.classmethod.jp/articles/amazon-linux-2-ebs-mount/  

+ 確認コマンド  
  + CPUコア数  
    $grep cpu.cores /proc/cpuinfo | wc -l  
  + メモリ  
    $free -h  
  + OSバージョン  
    $cat /etc/redhat-release  
  + ディスク  
    $df -h   

### Windows
  Windowsサーバを以下のパラメーターで作成する。  
　通常、DBサーバはプライベートサブネットに作成してSSMやVPNで接続する。今回のハンズオンではRDPで接続するためPublicSubnetに作成する。  
  + OS:Windows Server 2022 
  + 固定IPアドレス 10.0.1.20  
  + ディスク1: C:100GB  
  + ディスク2: E:10GB  
  + CPU 2コア  
  + メモリ 8GB  
  + ホスト名 db  
  + Workグループ  
  + 日本語化、タイムゾーン設定
  + セキュリティグループを新規作成する。  
 
  Windows日本語化(ダウンロードに時間がかかるので次の作業に進む)
  https://zenn.dev/supersatton/articles/807635bdb0a85b  

### RHEL、Windows共通の設定
  + インスタンスに終了保護を設定する。

### ディスクサイズを拡張する
  + ディスク２のサイズ(EBSのボリュームサイズ）を10GBから20GBに変更し、OSに認識させる。  
    +  https://docs.aws.amazon.com/ja_jp/AWSEC2/latest/UserGuide/modify-volume-requirements.html
    +  https://docs.aws.amazon.com/ja_jp/AWSEC2/latest/UserGuide/recognize-expanded-volume-linux.html
    +  https://docs.aws.amazon.com/ja_jp/AWSEC2/latest/WindowsGuide/recognize-expanded-volume-windows.html

## Systems Manager
  Systems Managerを利用して、セッション管理とパッチ管理を行う。  
  [参考]   
  https://docs.aws.amazon.com/ja_jp/systems-manager/latest/userguide/what-is-systems-manager.html  
  https://dev.classmethod.jp/articles/systems-manager-quick-setup/  

### セットアップ
  1. RHELにログインして SSMエージェントと python をインストールする。   
    /etc/yum/pluginconf.d/subscription-manager.conf 内の enabled=1 を enabled=0 に設定する。  
    https://dev.classmethod.jp/articles/tsnote-ec2-dnf-upgrade-error-001/   
    $sudo yum install -y https://s3.amazonaws.com/ec2-downloads-windows/SSMAgent/latest/linux_amd64/amazon-ssm-agent.rpm  
    $sudo systemctl status amazon-ssm-agent  
    $sudo yum install python3  

  1. WindowsServer2019はデフォルトで SSMエージェントがインストールされている。  

1. AWSコンソールから高速セットアップを実行する。  
    1. AWSコンソール > AWS Systems Mansger > 高速セットアップ > Create  
![1](https://github.com/jyun768/aws-hands-on/assets/14766563/a03eb158-cc1f-4a92-b36d-478cd7be3c7d)
    1. Host Management を選択する。  
![2](https://github.com/jyun768/aws-hands-on/assets/14766563/2fa2fa6b-8366-42a9-ae20-305ca0d5ea12)
    1. Amazon CloudWatchにチェックを入れる。  
![3](https://github.com/jyun768/aws-hands-on/assets/14766563/64c94a00-74b3-4b0c-879c-23f742127518)
    1. 下図のとおり選択する。  
![4](https://github.com/jyun768/aws-hands-on/assets/14766563/dc82c641-d73e-411c-a6ed-610cfb80662b)
    1. しばらく待つ(30分程度かかるので、次の作業に進む)  
![5](https://github.com/jyun768/aws-hands-on/assets/14766563/9ec0072d-534e-4992-8028-8417adaa7385)
    1. フリートマネージャーを開き、インスタンスが表示されていることを確認する。  
![ssm06](https://user-images.githubusercontent.com/14766563/136692569-cc9f0aa1-31cf-49c9-b8ba-70bdfb59b3dc.png)

### Systems Manager セッションマネージャー
  セッションマネージャーを開き、EC2インスタンスに接続できることを確認する。  
  https://docs.aws.amazon.com/ja_jp/systems-manager/latest/userguide/session-manager.html  

### Systems Manager パッチマネージャー
  パッチマネージャーを開き、「概要から開始」「今すぐパッチ適用」を選択してスキャンする。  
  https://docs.aws.amazon.com/ja_jp/systems-manager/latest/userguide/systems-manager-patch.html  
  開発機と本番機をグループ分けして適用する方法を確認する。

## EFS
   EFSを利用してRHELの /data を置き換える。  
   https://dev.classmethod.jp/articles/lim-efs-hands-on/

EFSを作成する。
1. EFS用のセキュリティグループを作成する。  
    1. インバウンド　10.0.0.0/16  TCP 2049  
    1. アウトバウンド 10.0.0.0/16 すべてのトラフィック
1. EFSを開き、ファイルシステムの作成を選択する。  
1. 名前：data　ストレージクラス：標準 を選択して作成する。  
1. ネットワーク > 管理で、作成したEFS用のセキュリティグループを指定する。

VPCの設定で「DNS ホスト名を有効化」を有効にする。 

EFSをマウントする。  
1. EC2のセキュリティグループで　インバウンド　10.0.0.0/16  TCP 2049　の許可を追加する。  
1. ユーザーガイドを参照して、Amazon EFS クライアントをインストールし、 /data にマウントする。  
    EFS ファイルシステムをマウントする  
    https://docs.aws.amazon.com/ja_jp/efs/latest/ug/mounting-fs.html  
    Linux ディストリビューションへの Amazon EFS クライアントのインストール  
    https://docs.aws.amazon.com/ja_jp/efs/latest/ug/installing-amazon-efs-utils.html#installing-other-distro  

## FSx for Windows File Server(座学のみ)
  FSx for Windowsを利用してWindows /data を置き換える。  
  https://www.youtube.com/watch?v=_86Iych7GwU  

## AWS Backup
AWS Backupを利用してバックアップ、リストアを統合管理する。  
https://docs.aws.amazon.com/ja_jp/aws-backup/latest/devguide/getting-started.html

### バックアップ
  オンプレミスでのバックアップ要件を満たすように設定をする。AWSに差分バックアップはないため調整してよい。   
  オンプレミスのバックアップ要件は以下のとおり。  
  + 毎週日曜日の 2:00 に週次でフルバックアップを取得し、5週間保存する。  
  + 毎日 2:00 に差分バックアップを取得し、7日間保存する。  

### リストア
+ 別サーバとしてリストアを実行する。別のIPアドレスを割り当てる。  
+ IPアドレスを変更せずに、同じサーバとしてリストアを実行する。  

## パフォーマンス・ログ監視
### マカレル
  マカレルで監視を設定する。  
1. マカレルにサインアップする。5台まで無料のフリープランで利用する。  
    https://ja.mackerel.io/      
1. 新規ホストを登録する。    
1. 監視項目を登録する。  
    + CPU  
    + メモリ  
    + プロセス監視　httpd  
    + ログ監視  

## IaC
  former2を利用して、既存の環境から CloudFormation と Terraform のコードを Generate する。  
  VPCとEC2の構築をコード化する。  
  + EC2とVPCに読み取り権限をもつIAMユーザーを作成し、アクセスキーを取得する。  
  + former2にアクセスキーを登録する。  
    https://former2.com/  
    Setup > Credentials  
  + 関連リソースのスキャンを有効にする。  
    Setup > Setings > Related Resources > Enable Related Resources  
  + EC2とVPCのリソースを追加して、Generateを選択する。

### CloudFormation
  構築手順をCloudFormation用のコードに変換する。  
1. Generate したコードと CloudFormation入門 を参考にする。  
  https://dev.classmethod.jp/articles/cloudformation-beginner01/  

### Terraform
  構築手順を Terraform用のコードに変換する。  
1. Generate したコードと 完全初心者向けTerraform入門 を参考にする。Cloud9の構築は不要。  
  https://blog.dcs.co.jp/aws/20210401-terraformaws.html  
