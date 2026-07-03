# セキュリティとコンプライアンス

## KMS  
AWSブラックベルトオンラインセミナーを視聴する。  
* 基礎編  
https://www.youtube.com/watch?v=jdX_NcNrco4  
* 発展編  
https://www.youtube.com/watch?v=zByiDjJ5Km0  

## KMSハンズオン  
### KMS  
KMSでカスタマー管理型のキーを作成する。
* キーのタイプ：対象
* キーの使用法：暗号化および復号化
* エイリアス　：<社員番号>-kms-key
* キーの管理アクセス許可　：デフォルトのまま
* キーの使用法アクセス許可：デフォルトのまま
* キーポリシー：デフォルトのまま

### S3  
S3バケットを作成する
* バケット名：<社員番号>-kms-0703
* 暗号化タイプ：AWS Key Management Service キーを使用したサーバー側の暗号化 
* AWS KMSキー ：作成したキーを選択する
* バケットキー：無効にする

S3バケットにファイルをアップロードする。  
ファイルのプロパティでサーバー側の暗号化設定を表示し、作成したKMSキーで暗号化されていることを確認する。  

### Lambda  
Lambdaを作成する
* 関数名:<社員番号>-kms-lambda
* ランタイム： Node.js
* コード
```
import { S3Client, GetObjectCommand } from "@aws-sdk/client-s3";
const s3 = new S3Client({ region: '<リージョン>' });
export const handler = async (event) => {
    try {
        const command = new GetObjectCommand({
            Bucket: '<バケット名>',
            Key: '<ファイル名>'
        });
        
        const response = await s3.send(command);
        const bodyContents = await response.Body.transformToString();
        
        return {
            statusCode: 200,
            body: bodyContents
        };
    } catch (error) {
        console.error(error);
        return {
            statusCode: 500,
            body: JSON.stringify({ message: "Error fetching object" })
        };
    }
};

```

* Lambdaをテスト実行しログを確認する。以下のエラーが記録されていることを確認する。  
not authorized to perform: s3:GetObject on resource:  

* LamdaのロールにAmazonS3FullAccessロールを追加する

* Lambdaをテスト実行しログを確認する。以下のエラーが記録されていることを確認する。
　no identity-based policy allows the kms:Decrypt action

* Lambdaのロールにインラインポリシーを追加する  
    * サービス：KMS  
    * 手動アクション：すべての KMS アクション  
   * リソース：すべて  

* テスト実行しログを確認する。以下のログが記録されていることを確認する。
　"statusCode": 200,
　"body": "<ファイルの内容>"

* インラインポリシーの設定をはずす  
* テスト実行しログを確認する。以下のエラーが記録されていることを確認する。  
　no identity-based policy allows the kms:Decrypt action

#### KMS  
　キーポリシーを編集してLambdaに設定されているロールからのアクセスを許可する
* テスト実行しログを確認する。以下のログが記録されていることを確認する。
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