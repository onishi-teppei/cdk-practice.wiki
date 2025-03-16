https://docs.aws.amazon.com/ja_jp/cdk/v2/guide/hello_world.html#hello_world_create を参考に実施

## cdkをapp templateで構築
```
cdk init app --language typescript
```

### AWSアカウントを設定
https://github.com/onishi-teppei/cdk-practice/commit/dbb92aa94dd1a9a92d194a18779a98f6f95bdc5e

## AWSコンソール側の初期設定
```
$ cdk bootstrap --profile onishi
 ⏳  Bootstrapping environment aws://908046611001/ap-northeast-1...
Trusted accounts for deployment: (none)
Trusted accounts for lookup: (none)
Using default execution policy of 'arn:aws:iam::aws:policy/AdministratorAccess'. Pass '--cloudformation-execution-policies' to customize.
CDKToolkit: creating CloudFormation changeset...
 ✅  Environment aws://908046611001/ap-northeast-1 bootstrapped.

NOTICES         (What's this? https://github.com/aws/aws-cdk/wiki/CLI-Notices)

32775   (cli): CLI versions and CDK library versions have diverged

        Overview: Starting in CDK 2.179.0, CLI versions will no longer be in
                  lockstep with CDK library versions. CLI versions will now be
                  released as 2.1000.0 and continue with 2.1001.0, etc.

        Affected versions: cli: >=2.0.0 <=2.1005.0

        More information at: https://github.com/aws/aws-cdk/issues/32775


If you don’t want to see a notice anymore, use "cdk acknowledge <id>". For example, "cdk acknowledge 32775".
```

### 作成されるのは以下
```
cdk bootstrap が実行されると何が起こるか？
CDK の管理用リソースが作成される

AWS CloudFormation スタック (CDKToolkit) が作成される
このスタックには、S3 バケット、IAM ロール、ECR リポジトリ (必要な場合) などが含まれる
S3 バケットの作成

CDK のアセット (Lambda のコード、Docker イメージなど) をアップロードするための S3 バケットが作成される
IAM ポリシー・ロールの作成

CDK のデプロイに必要な権限を持つ IAM ロールやポリシーが作成される
ECR リポジトリの作成 (Docker イメージをデプロイする場合)

CDK アプリが Docker を使用する場合、ECR にイメージを保存するためのリポジトリが作成される
```

s3
![image](https://github.com/user-attachments/assets/0a875f65-7839-4709-abd4-12b83d725f30)

ロール
![image](https://github.com/user-attachments/assets/cc00cb3a-a0ce-44ad-aae9-c46dd12ec2fa)

ecr
![image](https://github.com/user-attachments/assets/43431c50-c315-42a9-99cc-7e399e14050b)


### コンパイル
```
oonishiteppei@MacBookPro ~/practice/hello-cdk (develop) $ npm run build                 

> hello-cdk@0.1.0 build
> tsc
```

```
npm run build は、package.json の scripts セクションで定義された build スクリプトを実行するコマンドです。

具体的な動作
npm run build の動作は、プロジェクトごとに異なりますが、一般的には以下のような処理が行われます。

1. TypeScript プロジェクトの場合
TypeScript を JavaScript にコンパイルする:

json
コピーする
編集する
"scripts": {
  "build": "tsc"
}
tsc (TypeScript コンパイラ) を実行し、src/ 内の .ts ファイルを dist/ に .js として出力する
```

### アプリの CDK スタックの一覧表示
oonishiteppei@MacBookPro ~/practice/hello-cdk (develop) $ cdk list --profile onishi                         
HelloCdkStack





