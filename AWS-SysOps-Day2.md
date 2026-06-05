# モニタリング、ロギング、および修復
Amazon CloudWatch , AWS CloudTrail , AWS Health Dashboard を利用する。

## Amazon CloudWatch

CloudWatchハンズオンを実施する  
https://pages.awscloud.com/JAPAN-event-OE-Hands-on-for-Beginners-monitoring-2022-confirmation_223.html  
※01 monitoring-1.yaml で以下を修正する。  
> * t2.micro を t3.micro
> * php7.2 を php7.4 
> * Monitoring1EC2RoleforSSM を Monitoring1EC2RoleforSSM<社員番号>  

※08 ダッシュボードの作成では、ダッシュボード名に社員番号を追加してください。  
※09 CloudWatch Eventsは、EventBridgeに統合されました。  


## AWS CloudTrail
#### 証跡はアカウント内で5個まで作成できる 
1. 証跡を有効化する  

1. イベント履歴からユーザー名をフィルタし、自分の操作履歴を確認する。  

1. Insights を有効化する。  

1. Insights を確認する。  
  最初の Insights イベントを受信するまでに最大 36 時間かかるため空白でOK  
  以下のサイトを参考にする  
https://qiita.com/soraa24926/items/95179f5d64aca354b206

## AWS Health Dashboard
1. AWS Health Dashboard を確認する。  

1. 以下のサイトを参考に通知を作成する。  
https://dev.classmethod.jp/articles/notification-from-health/


## 参考
Amazon CloudWatch  
https://pages.awscloud.com/rs/112-TZM-766/images/AWS-Black-Belt_2023_AmazonCloudWatch_0330_v1.pdf  
https://youtu.be/fzVkJne3OMI  

AWS CloudTrail  
https://pages.awscloud.com/rs/112-TZM-766/images/20210119_AWSBlackbelt_CloudTrail.pdf  
https://youtu.be/_mmZa1Blxc4  
