# モニタリング、ロギング、および修復
  + CloudWatch,Cloudtrail,Config,Personal Health Dashboad を利用する。

1. VPCを削除する。  
  研修開始前に自分のリージョンのVPCを削除する。 
　デフォルトVPCも削除する。   
   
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

    + 踏台サーバ(AmazonLinux2)を PublicSubnetA に構築する。  
    + 接続確認サーバ(AmazonLinux2)を PrivateSubnetA に作成し、インターネットへ接続できることを確認する。  
  
      + Macから接続確認サーバへ接続する手順  
        $cd /Users/[UserName]/Download  
        $chmod 600 ./[KeyPairName]  
        $scp ./[KeyPairName] -i [KeyPairName] ec2-user@[踏台サーバのPublicIPaddress]:/home/ec2-user/  
        $ssh -i [KeyPariName] ec2-user@[踏台サーバのPublicIPaddress]  
        $chmod 600 ./[KeyPairName]  
        $ssh -i [KeyPariName] ec2-user@[接続確認サーバのPrivateIPaddress]  
        $curl https://www.google.co.jp  

      + WindowsPCから接続確認サーバへ接続する手順  
        テラターム で [踏台サーバのPublicIPaddress]に接続する。  
        テラタームのメニュー > SCP で キーペアファイルを転送する。  
        テラタームで [踏台サーバのPublicIPaddress]に ssh 接続する。  
        $chmod 600 ./[KeyPairName]  
        $ssh -i [KeyPariName] ec2-user@[接続確認サーバのPrivateIPaddress]  
        $curl https://www.google.co.jp  

    + 接続確認用 EC2 を削除する。  踏み台サーバは残す。