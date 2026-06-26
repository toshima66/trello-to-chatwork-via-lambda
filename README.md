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

## Shutdown

Trello deletes a webhook when its callback URL returns HTTP 410 Gone on a POST request.
see: https://developer.atlassian.com/cloud/trello/guides/rest-api/webhooks/#deleting-webhooks

### Stop webhook via 410

1. Deploy with shutdown mode enabled:

```
$ WEBHOOK_SHUTDOWN=true sls deploy
```

2. Trigger any action on the watched Trello board (e.g. add a comment to a card).
   Trello will POST to the callback URL, receive 410, and delete the webhook automatically.

3. Remove AWS resources when the webhook is gone:

```
$ sls remove
```

### Alternative: delete webhook via API

If you need immediate removal without waiting for a Trello event:

```
curl -X DELETE \
  "https://api.trello.com/1/webhooks/{WebhookId}?key={APIKey}&token={APIToken}"
```
