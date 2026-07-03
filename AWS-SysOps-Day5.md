# セキュリティとコンプライアンス

## KMS  
AWSブラックベルトオンラインセミナーを視聴する。  
* 基礎編  
https://www.youtube.com/watch?v=jdX_NcNrco4  
* 発展編  
https://www.youtube.com/watch?v=zByiDjJ5Km0  

## KMSハンズオン  
#### KMS  
KMSでカスタマー管理型のキーを作成する。
* キーのタイプ：対象
* キーの使用法：暗号化および復号化
* エイリアス　：<社員番号>-kms-key
* キーの管理アクセス許可　：デフォルトのまま
* キーの使用法アクセス許可：デフォルトのまま
* キーポリシー：デフォルトのまま

#### S3  
S3バケットを作成する
* バケット名：<社員番号>-kms-0703
* 暗号化タイプ：AWS Key Management Service キーを使用したサーバー側の暗号化 
* AWS KMSキー ：作成したキーを選択する
* バケットキー：無効にする

S3バケットにファイルをアップロードする。  
ファイルのプロパティでサーバー側の暗号化設定を表示し、作成したKMSキーで暗号化されていることを確認する。  

#### Lambda  
Lambdaを作成する
* 関数名:<社員番号>-kms-lambda
* ランタイム： Node.js
* コード
```
import json
import boto3
from botocore.exceptions import ClientError

# S3クライアントの初期化（ハンドラーの外で定義することで使い回せます）
s3_client = boto3.client('s3', region_name='sa-east-1')

def lambda_handler(event, context):
    try:
        # S3からオブジェクトを取得
        response = s3_client.get_object(
            Bucket='0041-kms-0703',
            Key='test.txt'
        )
        
        # Body（StreamingBody）からデータを読み込み、文字列にデコード
        body_contents = response['Body'].read().decode('utf-8')
        
        return {
            'statusCode': 200,
            'body': body_contents
        }
        
    except ClientError as e:
        # 詳細なエラーログをCloudWatchに出力
        print(f"Error: {e}")
        
        return {
            'statusCode': 500,
            'body': json.dumps({'message': 'Error fetching object'})
        }

```

* Lambdaをテスト実行しS3にアクセスできないログが出力されていることを確認する。  
not authorized to perform: s3:GetObject on resource:  
* LambdaのロールにAmazonS3FullAccessロールを追加する  
* Lambdaをテスト実行しKMSにアクセスできないログが出力されていることを確認する。no identity-based policy allows the kms:Decrypt action  
* Lambdaのロールにインラインポリシーを追加する  
> サービス：KMS  
> 手動アクション：すべての KMS アクション  
> リソース：すべて  

* テスト実行し正常にアクセスできたログが出力されていることを確認する。
　"statusCode": 200,
　"body": "<ファイルの内容>"

* インラインポリシーの設定をはずす  
* Lambdaをテスト実行しKMSにアクセスできないログが出力されていることを確認する。no identity-based policy allows the kms:Decrypt action  

#### KMS  
　キーポリシーを編集してLambdaに設定されているロールからのアクセスを許可する
* Lambdaをテスト実行しログを確認する。以下のログが記録されていることを確認する。
　"statusCode": 200,
　"body": "<ファイルの内容>"


## AWS Organizations 
セミナーを視聴する。  
https://www.youtube.com/watch?v=PYuuzbtT9tw

## 試験問題サンプルを解く  
https://d1.awsstatic.com/ja_JP/training-and-certification/docs-sysops-associate/AWS-Certified-SysOps-Administrator-Associate_Sample-Questions.pdf

## Skill Builderに登録し、模試を解く  
Official Practice Question Set: AWS Certified SysOps Administrator Associate (SOA-C02 - 日本語)  
試験範囲が重なるため参考  
Official Practice Question Set: AWS Certified Solutions Architect - Associate (SAA-C03 - 日本語)

## グループワーク