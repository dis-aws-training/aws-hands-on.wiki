# セキュリティ・サポート・料金

## セキュリティ・ユーザー管理の応用
+ AWS Identity and Access Management #1  
  PDF資料 https://d1.awsstatic.com/webinars/jp/pdf/services/20190129_AWS-BlackBelt_IAM_Part1.pdf  
  Youtube https://www.youtube.com/watch?v=K7F5yTThynw&feature=youtu.be  

+ Authy2Factorを利用して、MFAを設定する  
  + Authy2Factorをインストールし登録する。　https://authy.com/  
  + AWSコンソールから　IAM > ユーザ > 自分のユーザ名 > 認証情報 > MFA デバイスの割り当て > 管理 
  + 仮想MFAデバイス を選択して次へ  シークレットキーの表示 して、コピーする。  
  + Authy の Tokens　＋ を選択し、Enter Code given by the website　に入力する。  
　　　
+ アイデンティティベースとリソースベースポリシーの違い  
  https://qiita.com/Shoma0210/items/17193f254180396fb8e1     

+ AWS Identity and Access Management #2  
  PDF資料 https://d1.awsstatic.com/webinars/jp/pdf/services/20190130_AWS-BlackBelt_IAM_Part2.pdf  
  Youtube https://www.youtube.com/watch?v=qrZKKF6V6Dc&feature=youtu.be  

+ スイッチロールを実施する。  
  https://dev.classmethod.jp/articles/iam-switchrole-for-beginner/  
  スイッチ先を個人のAWSアカウント、スイッチ元を会社のAWSアカウントにする。  

補足資料
+ 【入門編】IAMポリシー設計のポイントを整理してみる。  
  https://blog.serverworks.co.jp/iam/architecture/points  
+ インスタンスプロファイルを理解するついでにポリシーとロールを整理する。  
  https://qiita.com/sakai00kou/items/a4b96dcfa6bb3e656cd9  

## SecurityHub  
  SecurityHubを有効化して、CISAWS、AWS基礎セキュリティのベストプラクティスを確認する。  
  https://d1.awsstatic.com/webinars/jp/pdf/services/20201013_AWS-BlackBelt-AWSSecurityHub.pdf
  https://docs.aws.amazon.com/ja_jp/securityhub/latest/userguide/what-is-securityhub.html

## AWSサポート  
  AWSサポートのチケット起票方法を確認する。  
  https://d1.awsstatic.com/webinars/jp/pdf/services/20200616-AWS-BlackBelt-AWS-Support_fixed.pdf  
  https://console.aws.amazon.com/support/plans/home#/  

## AWS料金の見積  
  AWS見積ツールを利用して、見積を作成する。  
  https://calculator.aws/#/
   + EC2 ×2インスタンス　
      4CPU 8GBメモリ　500GBディスク 以上  
   + RDS マルチAZ構成
      8CPU 16GBメモリ 以上  
   + CloudWatch
   + VPN接続  