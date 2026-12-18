# セキュリティ・サポート・料金
## セキュリティ・ユーザー管理
### AWS Identity and Access Management #1(視聴)  
  - Youtube https://www.youtube.com/watch?v=K7F5yTThynw&feature=youtu.be  
  - PDF資料 https://d1.awsstatic.com/webinars/jp/pdf/services/20190129_AWS-BlackBelt_IAM_Part1.pdf  

    - Microsoft Authenticator を利用して、MFAを設定する（ハンズオン）  
      - Microsoft Authenticator をインストールする。  
        https://www.microsoft.com/ja-jp/security/mobile-authenticator-app  
      - AWSコンソールから　IAM > ユーザ > 自分のユーザ名 > セキュリティ認証情報 > MFA デバイスの割り当て  
      - 画面の指示に従って登録する。  
      - ログアウトし、再ログインする。    

### AWS Identity and Access Management #2(視聴)  
  - Youtube https://www.youtube.com/watch?v=qrZKKF6V6Dc&feature=youtu.be  
  - PDF資料 https://d1.awsstatic.com/webinars/jp/pdf/services/20190130_AWS-BlackBelt_IAM_Part2.pdf  

    - スイッチロール(ハンズオン)  
       - ロール <社員番号>-switch-role　を作成する  
       - ロールのポリシーに AmazonS3FullAccess をアタッチする  
       - 信頼ポリシーを編集する  
       - AWSコンソールの右上、アカウントIDから ロールの切り替え を選択する  
       - Account ID、IAM role name を入力してスイッチロールする  
       - S3は操作できるが、EC2は操作できないことを確認する    

### AWS IAM Identity Center 設計構築 説明編(視聴)  
  - Youtube https://youtu.be/sj1wmyYwSAs  
  - PDF資料 https://pages.awscloud.com/rs/112-TZM-766/images/AWS-Black-Belt_2026_AWS%20IAM%20Identity%20Center-Design-Build_0401_v1.pdf  

### AWS IAM Identity Center 設計構築 デモンストレーション編(視聴)
  - Youtube https://www.youtube.com/watch?v=dUVIxWoaPEI  
  - PDF資料 https://pages.awscloud.com/rs/112-TZM-766/images/AWS-Black-Belt_2026_AWS%20IAM%20Identity%20Center-Design-Demo_0430_v1.pdf  

[参考資料]
- アイデンティティベースとリソースベースポリシーの違い  
  https://qiita.com/Shoma0210/items/17193f254180396fb8e1     
- 【入門編】IAMポリシー設計のポイントを整理してみる。  
  https://blog.serverworks.co.jp/iam/architecture/points  
- インスタンスプロファイルを理解するついでにポリシーとロールを整理する。  
  https://qiita.com/sakai00kou/items/a4b96dcfa6bb3e656cd9  
- スイッチロール  
  https://dev.classmethod.jp/articles/iam-switchrole-for-beginner/

***
## セキュリティ
### GuardDuty(視聴) 
  - Youtube  https://www.youtube.com/watch?v=xl4fJzj4wNI  
  - PDF資料  https://pages.awscloud.com/rs/112-TZM-766/images/AWS-Black-Belt_2025_Amazon-GuardDuty-Basic_0131_v1.pdf
    - 南米(サンパウロ)リージョンで有効化されているので、どのような脅威を検知ができるか確認する。  

### SecurityHubCSPM(視聴)
  - 従来の Security Hub は Security Hub CSPM になっている。  
    https://dev.classmethod.jp/articles/aws-security-hub-unified-solution/  
  - Youtube  https://youtu.be/NJwtzIUjMIA
  - PDF資料  https://pages.awscloud.com/rs/112-TZM-766/images/AWS-Black-Belt_2025_AWS-Security-Hub-CSPM_1130_v1.pdf
    - 南米(サンパウロ)リージョンで有効化されているので、どのような検知ができるか確認する。  

***
## AWS料金の見積(ハンズオン)  
  - Day1の構成で見積りを作成する。  
  - 東京リージョンで見積る。 
    - AWS見積ツールを利用して、見積を作成する。https://calculator.aws/#/  
    - ログインなしで利用できる Use public pricing calculator without signing in. を使う  
    - EC2料金も参考にしながらExcelに分かりやすくまとめる　https://aws.amazon.com/jp/ec2/pricing/on-demand/  

***
## AWSサポート(視聴)   
  - Youtube  https://www.youtube.com/watch?v=k_AuiR-93_M  
  - PDF資料  https://d1.awsstatic.com/webinars/jp/pdf/services/20200616-AWS-BlackBelt-AWS-Support_fixed.pdf  
  - 技術的なお問い合わせに関するガイドライン  
    https://aws.amazon.com/jp/premiumsupport/tech-support-guidelines/  
  - サポートプラン比較  
    https://aws.amazon.com/jp/premiumsupport/plans/
  - サポートプラン別料金  
    https://aws.amazon.com/jp/premiumsupport/pricing/?nc=sn&loc=3  
***

