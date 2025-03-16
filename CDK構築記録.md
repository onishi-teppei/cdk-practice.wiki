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

↓のスタックが実行されたっぽい
https://ap-northeast-1.console.aws.amazon.com/cloudformation/home?region=ap-northeast-1#/stacks/resources?filteringText=&filteringStatus=active&viewNested=true&stackId=arn%3Aaws%3Acloudformation%3Aap-northeast-1%3A908046611001%3Astack%2FCDKToolkit%2F405aa520-0210-11f0-a853-0643a35755f3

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


### Cfnテンプレートの作成イメージ
```
oonishiteppei@MacBookPro ~/practice/hello-cdk (develop) $ cdk synth --profile onishi
Resources:
  HelloWorldFunctionServiceRole8E0BD458:
    Type: AWS::IAM::Role
    Properties:
      AssumeRolePolicyDocument:
        Statement:
          - Action: sts:AssumeRole
            Effect: Allow
            Principal:
              Service: lambda.amazonaws.com
        Version: "2012-10-17"
      ManagedPolicyArns:
        - Fn::Join:
            - ""
            - - "arn:"
              - Ref: AWS::Partition
              - :iam::aws:policy/service-role/AWSLambdaBasicExecutionRole
    Metadata:
      aws:cdk:path: HelloCdkStack/HelloWorldFunction/ServiceRole/Resource
  HelloWorldFunctionB2AB6E79:
    Type: AWS::Lambda::Function
    Properties:
      Code:
        ZipFile: "

          \        exports.handler = async function(event) {

          \          return {

          \            statusCode: 200,

          \            body: JSON.stringify('Hello World!'),

          \          };

          \        };

          \      "
      Handler: index.handler
      Role:
        Fn::GetAtt:
          - HelloWorldFunctionServiceRole8E0BD458
          - Arn
      Runtime: nodejs20.x
    DependsOn:
      - HelloWorldFunctionServiceRole8E0BD458
    Metadata:
      aws:cdk:path: HelloCdkStack/HelloWorldFunction/Resource
  HelloWorldFunctionFunctionUrl4150BDAD:
    Type: AWS::Lambda::Url
    Properties:
      AuthType: NONE
      TargetFunctionArn:
        Fn::GetAtt:
          - HelloWorldFunctionB2AB6E79
          - Arn
    Metadata:
      aws:cdk:path: HelloCdkStack/HelloWorldFunction/FunctionUrl/Resource
  HelloWorldFunctioninvokefunctionurlA2CB1A84:
    Type: AWS::Lambda::Permission
    Properties:
      Action: lambda:InvokeFunctionUrl
      FunctionName:
        Fn::GetAtt:
          - HelloWorldFunctionB2AB6E79
          - Arn
      FunctionUrlAuthType: NONE
      Principal: "*"
    Metadata:
      aws:cdk:path: HelloCdkStack/HelloWorldFunction/invoke-function-url
  CDKMetadata:
    Type: AWS::CDK::Metadata
    Properties:
      Analytics: v2:deflate64:H4sIAAAAAAAA/1WQy27CMBBFv4VZIsdtIhZVdilql4DSsopQNdimGPyI/CiKrPx7FWJUdTWve+6MpqLly4qWC7z5gvFroeSRpo+A7Erw5r+SQn3kSNN7NCxIa7oELpogtYAalkDgjIYr4XLFLJ8H44GsT+ZBkUeyd6pLcMpVhjCG8+fQT+Bmu3nL7N6pKeyE09J7ac1IJGqaWqtElwC9j1rw1wHqBL2ThskeVcOYjSY8jO+aCWj+9o0ENBr8FnxnlWRSeKi79K83NC5rD/Mtk8U4klZ4Gx0THSzh3t/G0McwEmO5oBf/9FNVtFzR58XFS1nkR9F2jr8T1LEoawEAAA==
    Metadata:
      aws:cdk:path: HelloCdkStack/CDKMetadata/Default
Outputs:
  myFunctionUrlOutput:
    Value:
      Fn::GetAtt:
        - HelloWorldFunctionFunctionUrl4150BDAD
        - FunctionUrl
Parameters:
  BootstrapVersion:
    Type: AWS::SSM::Parameter::Value<String>
    Default: /cdk-bootstrap/hnb659fds/version
    Description: Version of the CDK Bootstrap resources in this environment, automatically retrieved from SSM Parameter Store. [cdk:skip]
```

### 差分確認
```
oonishiteppei@MacBookPro ~/practice/hello-cdk (develop) $ cdk diff --profile onishi        
Stack HelloCdkStack
IAM Statement Changes
┌───┬───────────────────────────────────────┬────────┬──────────────────────────┬──────────────────────────────┬───────────┐
│   │ Resource                              │ Effect │ Action                   │ Principal                    │ Condition │
├───┼───────────────────────────────────────┼────────┼──────────────────────────┼──────────────────────────────┼───────────┤
│ + │ ${HelloWorldFunction.Arn}             │ Allow  │ lambda:InvokeFunctionUrl │ *                            │           │
├───┼───────────────────────────────────────┼────────┼──────────────────────────┼──────────────────────────────┼───────────┤
│ + │ ${HelloWorldFunction/ServiceRole.Arn} │ Allow  │ sts:AssumeRole           │ Service:lambda.amazonaws.com │           │
└───┴───────────────────────────────────────┴────────┴──────────────────────────┴──────────────────────────────┴───────────┘
IAM Policy Changes
┌───┬───────────────────────────────────┬────────────────────────────────────────────────────────────────────────────────┐
│   │ Resource                          │ Managed Policy ARN                                                             │
├───┼───────────────────────────────────┼────────────────────────────────────────────────────────────────────────────────┤
│ + │ ${HelloWorldFunction/ServiceRole} │ arn:${AWS::Partition}:iam::aws:policy/service-role/AWSLambdaBasicExecutionRole │
└───┴───────────────────────────────────┴────────────────────────────────────────────────────────────────────────────────┘
(NOTE: There may be security-related changes not in this list. See https://github.com/aws/aws-cdk/issues/1299)

Parameters
[+] Parameter BootstrapVersion BootstrapVersion: {"Type":"AWS::SSM::Parameter::Value<String>","Default":"/cdk-bootstrap/hnb659fds/version","Description":"Version of the CDK Bootstrap resources in this environment, automatically retrieved from SSM Parameter Store. [cdk:skip]"}

Resources
[+] AWS::IAM::Role HelloWorldFunction/ServiceRole HelloWorldFunctionServiceRole8E0BD458
[+] AWS::Lambda::Function HelloWorldFunction HelloWorldFunctionB2AB6E79
[+] AWS::Lambda::Url HelloWorldFunction/FunctionUrl HelloWorldFunctionFunctionUrl4150BDAD
[+] AWS::Lambda::Permission HelloWorldFunction/invoke-function-url HelloWorldFunctioninvokefunctionurlA2CB1A84

Outputs
[+] Output myFunctionUrlOutput myFunctionUrlOutput: {"Value":{"Fn::GetAtt":["HelloWorldFunctionFunctionUrl4150BDAD","FunctionUrl"]}}


✨  Number of stacks with differences: 1
```


![image](https://github.com/user-attachments/assets/0af9b7e7-7b82-48ec-b117-b14e4b5489da)

![image](https://github.com/user-attachments/assets/9d2f0125-5b86-45bb-bedb-6eeaa459dd6f)

```
oonishiteppei@MacBookPro ~/practice/hello-cdk (develop) $ cdk deploy --profile onishi

✨  Synthesis time: 6.85s

HelloCdkStack: start: Building 5082bee7081eae24dc1934fa6cf7dd5806af110cf79227926803c799796e647c
HelloCdkStack: success: Built 5082bee7081eae24dc1934fa6cf7dd5806af110cf79227926803c799796e647c
HelloCdkStack: start: Publishing 5082bee7081eae24dc1934fa6cf7dd5806af110cf79227926803c799796e647c:908046611001-ap-northeast-1
HelloCdkStack: success: Published 5082bee7081eae24dc1934fa6cf7dd5806af110cf79227926803c799796e647c:908046611001-ap-northeast-1
Stack undefined
This deployment will make potentially sensitive changes according to your current security approval level (--require-approval broadening).
Please confirm you intend to make the following modifications:

IAM Statement Changes
┌───┬───────────────────────────────────────┬────────┬──────────────────────────┬──────────────────────────────┬───────────┐
│   │ Resource                              │ Effect │ Action                   │ Principal                    │ Condition │
├───┼───────────────────────────────────────┼────────┼──────────────────────────┼──────────────────────────────┼───────────┤
│ + │ ${HelloWorldFunction.Arn}             │ Allow  │ lambda:InvokeFunctionUrl │ *                            │           │
├───┼───────────────────────────────────────┼────────┼──────────────────────────┼──────────────────────────────┼───────────┤
│ + │ ${HelloWorldFunction/ServiceRole.Arn} │ Allow  │ sts:AssumeRole           │ Service:lambda.amazonaws.com │           │
└───┴───────────────────────────────────────┴────────┴──────────────────────────┴──────────────────────────────┴───────────┘
IAM Policy Changes
┌───┬───────────────────────────────────┬────────────────────────────────────────────────────────────────────────────────┐
│   │ Resource                          │ Managed Policy ARN                                                             │
├───┼───────────────────────────────────┼────────────────────────────────────────────────────────────────────────────────┤
│ + │ ${HelloWorldFunction/ServiceRole} │ arn:${AWS::Partition}:iam::aws:policy/service-role/AWSLambdaBasicExecutionRole │
└───┴───────────────────────────────────┴────────────────────────────────────────────────────────────────────────────────┘
(NOTE: There may be security-related changes not in this list. See https://github.com/aws/aws-cdk/issues/1299)

Do you wish to deploy these changes (y/n)? y
HelloCdkStack: deploying... [1/1]
HelloCdkStack: creating CloudFormation changeset...

 ✅  HelloCdkStack

✨  Deployment time: 39.72s

Outputs:
HelloCdkStack.myFunctionUrlOutput = https://5ucoohhkfjiilguszgaxvuwqk40iawyr.lambda-url.ap-northeast-1.on.aws/
Stack ARN:
arn:aws:cloudformation:ap-northeast-1:908046611001:stack/HelloCdkStack/082d9990-022f-11f0-ba81-062441b67815

✨  Total time: 46.57s
```





