# データベース

## Redshift  
  AWS Hands-on for Beginners を実施する。  
  https://pages.awscloud.com/JAPAN-event-OE-Hands-on-for-Beginners-Analytics-2021-confirmation-555.html  

  0. 準備
     + デフォルトVPCを作成する。  
     + 必要なファイルをダウンロードする。  
       https://pages.awscloud.com/rs/112-TZM-766/images/JAPAN_FIELD_WEBINAR_Hands-on-for-Beginners-Analytics_2021.zip  
     + 研修で指定されたリージョンを利用する。  
     + ロール名は社員番号を含める。  
     + 「無料トライアル」ではなく、「本番稼働」を選択する。  
     + 今回は削除を行う。

  1. 今回のハンズオンで構成する構成等の紹介 (15分)  
     https://youtu.be/wIFPQAKSNLU  
  2. Amazon Redshift の概要 (5分)  
     https://youtu.be/dRDD30TIsSU  
  3. Amazon Redshift クラスターのセットアップ (10分)   
     https://youtu.be/Yq_w_Fw4qeU  
  4. Amazon Redshift クラスターへのデータロード (20分)  
     https://youtu.be/dU5XupNZFMY  
  5. Amazon Redshift に対してクエリ実行 (5分)  
     https://youtu.be/QFiANvXuuSY  
  6. Amazon QuickSight の概要 (5分)  
     https://youtu.be/4UqZatR6Zo0  
  7. Amazon QuickSight のセットアップ (20分)  
     https://youtu.be/tsDPfvmSI-8  
  8. Amazon QuickSight を用いた可視化 (15分)  
     https://youtu.be/F-arfpVNXhU  
  9. 本シリーズのまとめと次のステップ (10分)   
     https://youtu.be/qLqDMAzX-XM  
  10. ハンズオン環境削除方法 (10分)  
     https://youtu.be/MVccwYeeo5o  

## Aurora  
Amazon Aurora ユーザーガイドを参照して、以下の項目を実施する。  
https://docs.aws.amazon.com/ja_jp/AmazonRDS/latest/AuroraUserGuide/CHAP_AuroraOverview.html

0. 準備  
  + 本番環境を選択する。  
  + 最小のインスタンスタイプを選択する。 
  + Aurora グローバルデータベースの使用  
     東京リージョンに作成する。

1. Aurora DB クラスターの設定  
   + Amazon Aurora DB クラスターの作成   
    https://docs.aws.amazon.com/ja_jp/AmazonRDS/latest/AuroraUserGuide/Aurora.CreateInstance.html  
1. Aurora DB クラスターの管理  
   + クラスターの停止と開始  
   + Aurora DB クラスターの変更
   + Aurora レプリカの追加  
   + パフォーマンスとスケーリングの管理
1. Aurora DB クラスターのバックアップと復元  
バックアップと復元の概要
   + バックアップストレージ  
   + DB クラスタースナップショットの作成  
   + DB クラスターのスナップショットからの復元  
   + スナップショットのコピー  
   + スナップショットの共有  
   + Amazon S3 へのスナップショットデータのエクスポート  
   + ポイントインタイムリカバリ  
   + スナップショットの削除  
1. Aurora DB クラスターのモニタリング  
   + モニタリングの概要  
   + 主要なモニタリング情報の表示  

## DynamoDB  
  チュートリアルを実施する。  
  https://aws.amazon.com/jp/getting-started/hands-on/create-manage-nonrelational-database-dynamodb/  

  > このチュートリアルでは、DynamoDB テーブルを作成し、そのテーブルを使用してデータの保存と取り出しを行います。Python と AWS SDK for Python (Boto 3) を使用して DynamoDB API とやりとりします。


## OpenSearch Service  
  amazon-elasticsearch-intro-workshop を実施する。  
  https://github.com/aws-samples/amazon-elasticsearch-intro-workshop/tree/master/jp  
  Lab 1: 環境のセットアップ  
  Lab 2: Kibana での可視化と分析  
  Lab 3: Amazon ES の運用管理  
  Lab 4: 日本語文書の全文検索  

## Amazon Athena (座学)  
ブラックベルトセミナー資料  
https://d1.awsstatic.com/webinars/jp/pdf/services/20200617_BlackBelt_Amazon_Athena.pdf  
  
## Amazon ElastiCache (座学)  
ブラックベルトセミナー資料  
https://d1.awsstatic.com/webinars/jp/pdf/services/20171214_AWS-Blackbelt-ElastiCache.pdf  

