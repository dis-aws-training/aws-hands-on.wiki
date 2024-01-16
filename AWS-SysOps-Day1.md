# モニタリング、ロギング、および修復
  + Config,CloudWatch,Cloudtrail,Personal Health Dashboad を利用する。

事前準備(VPC)

1. VPCを削除する。  
  研修開始前に自分のリージョンのVPCを削除する。  
  デフォルトVPCも削除する。  

1. VPCを作成する。  
  Name : VPC01  
  IPv4CIDRブロック : 10.0.0.0/16  

1. VPCを高可用性を維持するよう3つのパブリックサブネットに分割する。  

1. VPCを高可用性を維持するよう3つのプライベートサブネットに分割する。  

1．インターネットゲートウェイを作成し、アタッチする。  

1．NATゲートウェイを作成し、アタッチする。  

1. パブリックサブネット用のルートテーブルを作成し、パブリックサブネットにアタッチする。  

1. プライベートサブネット用のルートテーブルを作成し、プライベートネットにアタッチする。  

1. VPC01に Elastic IPアドレスを追加する。関連付けしない。  


Config

1. ConfigでVPCフローログが有効になっていることを評価するルールを追加する。  

1. VPC01が非準拠リソースとして評価されることを確認する。  

1 .VPCでVPC01にVPCフローログを作成する。  

1 .VPC01が準拠リソースとして評価されることを確認する。  

1. AWS マネージド型ルール eip-attached を追加する。  

1. AWS マネージド型ルール eip-attached に修復アクションを追加する。  

1. Configで修復アクションを実行し、VPC01の Elastic IPアドレス が削除されることを確認する。  


CloudWatch

CloudWatchハンズオンを実施する
https://pages.awscloud.com/JAPAN-event-OE-Hands-on-for-Beginners-monitoring-2022-confirmation_223.html

CloudTrail
  監査証跡を有効化する

  イベント履歴から自分のデータを特定する

  証跡を作成する