# trello-to-chatwork-via-lambda

trello notifications to chatwork

# setup

## Create endpoint

`$ sls deploy`

```
endpoints:
  GET - https://xxxxxxxxxx.execute-api.us-east-1.amazonaws.com/dev/hello
```

## Trello webhook

see: https://developers.trello.com/page/webhooks

### Get Trello API Key

open: https://trello.com/app-key

### Create Webhook

```
curl -X POST -H "Content-Type: application/json" \
https://api.trello.com/1/tokens/{APIToken}/webhooks/ \
-d '{
  "key": "{APIKey}",
  "callbackURL": "https://xxxxxxxxxx.execute-api.us-east-1.amazonaws.com/dev/hello",
  "idModel": "{BoardId}",
  "description": "My first webhook"
}'
```

## Chatwork API

TODO

### Environments

```
$ aws --profile serverless ssm put-parameter --name CHATWORK_API_TOKEN --type String --value xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
$ aws --profile serverless ssm put-parameter --name CHATWORK_ROOM_ID --type String --value xxxxxxxx
```

overwrite
```
$ aws --profile serverless ssm put-parameter --overwrite --name CHATWORK_ROOM_ID --type String --value xxxxxxxx
```


see: [Handling Secrets for Small Teams & Projects](https://serverless.com/blog/serverless-secrets-api-keys/)

## プロジェクト終了手順

Trello webhook の削除と AWS リソースの削除を行う手順です。

### 前提

- AWS CLI または AWS コンソールにアクセスできること
- `~/.aws/credentials` に `[serverless]` プロファイルがあること（`serverless.yml` 参照）
- webhook 作成時と同じ Trello アカウントで https://trello.com/app-key にログインできること

### 1. Trello webhook を削除する

#### 1-1. Key と Token を取得

https://trello.com/app-key を開き、**Key** と **Token** を控える。

#### 1-2. webhook 一覧を確認

```
curl "https://api.trello.com/1/tokens/{Token}/webhooks?key={Key}"
```

`callbackURL` が以下の形式であることを確認する:

```
https://{api-id}.execute-api.us-east-1.amazonaws.com/dev/trello-call-back
```

#### 1-3. webhook を削除

一覧レスポンスの `id` を使って削除する:

```
curl -X DELETE \
  "https://api.trello.com/1/webhooks/{WebhookId}?key={Key}&token={Token}"
```

#### 1-4. 削除確認

もう一度一覧を取得し、該当 webhook が消えていることを確認する:

```
curl "https://api.trello.com/1/tokens/{Token}/webhooks?key={Key}"
```

### 2. Serverless / AWS リソースを削除する

`sls remove` は CloudFormation スタック `aws-nodejs-dev` を削除する。
Lambda・API Gateway・IAM ロールなどがまとめて消える。

#### 方法 A: npx で実行（`sls` のグローバルインストール不要）

```
npx serverless@1 remove --stage dev
```

#### 方法 B: AWS CLI で実行

スタックの存在確認:

```
aws cloudformation describe-stacks \
  --stack-name aws-nodejs-dev \
  --profile serverless \
  --region us-east-1
```

削除:

```
aws cloudformation delete-stack \
  --stack-name aws-nodejs-dev \
  --profile serverless \
  --region us-east-1
```

#### 方法 C: AWS コンソールで実行

1. リージョン **us-east-1** を選択
2. **CloudFormation** → スタック `aws-nodejs-dev` を選択
3. **削除** を実行

#### 削除確認

API Gateway のエンドポイントにアクセスできなくなれば削除完了:

```
curl -I https://{api-id}.execute-api.us-east-1.amazonaws.com/dev/trello-call-back
```

### 3. SSM パラメータを削除する（手動）

`sls remove` では削除されない。セットアップ時に手動作成したパラメータを削除する:

```
aws ssm delete-parameter --name CHATWORK_API_TOKEN --profile serverless --region us-east-1
aws ssm delete-parameter --name CHATWORK_ROOM_ID --profile serverless --region us-east-1
```

### 4. （任意）CloudWatch Logs を削除する

```
aws logs delete-log-group \
  --log-group-name /aws/lambda/aws-nodejs-dev-hello \
  --profile serverless \
  --region us-east-1
```

### 補足: 410 Gone による webhook 削除

Lambda が稼働中で Token がない場合の代替手段。
コールバック URL への POST に 410 を返すと Trello が webhook を自動削除する。
see: https://developer.atlassian.com/cloud/trello/guides/rest-api/webhooks/#deleting-webhooks

```
WEBHOOK_SHUTDOWN=true sls deploy
```

デプロイ後、監視対象ボードで任意のアクション（コメント追加など）を実行する。
