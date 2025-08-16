# デプロイメント・セットアップ

「あいもん」のインフラデプロイ手順と開発環境構築方法について説明します。

## 🚀 インフラデプロイ

### 前提条件

#### 必要なツール
```bash
# AWS CLI
aws --version

# SAM CLI
sam --version

# Node.js (22.x)
node --version

# CDK CLI
cdk --version

# Git
git --version
```

#### AWS設定
```bash
# AWS認証情報設定
aws configure
# または
export AWS_ACCESS_KEY_ID=your-access-key
export AWS_SECRET_ACCESS_KEY=your-secret-key
export AWS_DEFAULT_REGION=ap-northeast-1
```

### デプロイ手順

#### 1. リポジトリクローン
```bash
git clone https://github.com/pawn-4-git/ai-mon.git
cd ai-mon
```

#### 2. DynamoDB テーブルデプロイ

各テーブルを個別にデプロイします：

```bash
# UsersTable
cd backend/iac/dynamodb/UsersTable
npm install
cdk bootstrap  # 初回のみ
cdk deploy

# QuestionsTable
cd ../QuestionsTable
npm install
cdk deploy

# QuizGroupsTable
cd ../QuizGroupsTable
npm install
cdk deploy

# ScoresTable
cd ../ScoresTable
npm install
cdk deploy

# ResourcesTable
cd ../ResourcesTable
npm install
cdk deploy

# SessionsTable
cd ../SessionsTable
npm install
cdk deploy
```

#### 3. Secrets Manager設定

機密情報をAWS Secrets Managerに設定：

```bash
# シークレット作成
aws secretsmanager create-secret \
  --name "aimon-secrets" \
  --description "AI-Mon application secrets" \
  --secret-string '{
    "openai_api_key": "your-openai-key",
    "gemini_api_key": "your-gemini-key",
    "admin_user_ids": ["admin-user-id-1", "admin-user-id-2"]
  }'
```

#### 4. Lambda関数デプロイ

SAMを使用してLambda関数をデプロイ：

```bash
cd backend/src/lambda

# ビルド
sam build

# 初回デプロイ（ガイド付き）
sam deploy --guided

# 設定例
Stack Name: ai-mon-backend
AWS Region: ap-northeast-1
Parameter CloudFrontSecretHeaderValue: your-secret-value
Parameter ContentsBucketName: ai-mon-contents
Parameter AppBucketName: ai-mon-app
Parameter AppBasePath: ai-mon
Parameter EnvPrefix: prod
Parameter UsersTableName: UsersTable
Parameter SessionsTableName: SessionsTable
Parameter ScoresTableName: ScoresTable
Parameter ResourcesTableName: ResourcesTable
Parameter QuizGroupsTableName: QuizGroupsTable
Parameter QuestionsTableName: QuestionsTable
Parameter AimonSecretName: aimon-secrets
```

#### 5. S3バケット設定

静的ファイル用のS3バケットを設定：

```bash
# コンテンツバケット作成
aws s3 mb s3://ai-mon-contents-prod

# アプリバケット作成
aws s3 mb s3://ai-mon-app-prod

# バケットポリシー設定（CloudFront OAC用）
aws s3api put-bucket-policy \
  --bucket ai-mon-app-prod \
  --policy file://bucket-policy.json
```

#### 6. CloudFront Functions設定

Basic認証用のCloudFront Functionを作成：

```javascript
// basic_auth function
function handler(event) {
    var request = event.request;
    var headers = request.headers;
    
    // Basic認証ロジック
    var authString = 'Basic ' + btoa('username:password');
    
    if (typeof headers.authorization === 'undefined' || 
        headers.authorization.value !== authString) {
        return {
            statusCode: 401,
            statusDescription: 'Unauthorized',
            headers: {
                'www-authenticate': {value: 'Basic realm="Secure Area"'}
            }
        };
    }
    
    return request;
}
```

### 環境別設定

#### 開発環境
```bash
# samconfig.toml (開発環境)
[default.deploy.parameters]
stack_name = "ai-mon-backend-dev"
s3_bucket = "ai-mon-sam-bucket-dev"
region = "ap-northeast-1"
parameter_overrides = [
  "EnvPrefix=dev",
  "CloudFrontSecretHeaderValue=dev-secret"
]
```

#### 本番環境
```bash
# samconfig.toml (本番環境)
[production.deploy.parameters]
stack_name = "ai-mon-backend-prod"
s3_bucket = "ai-mon-sam-bucket-prod"
region = "ap-northeast-1"
parameter_overrides = [
  "EnvPrefix=prod",
  "CloudFrontSecretHeaderValue=prod-secret"
]
```

## 💻 フロントエンド デプロイ

### ビルド・デプロイ手順

#### 1. 依存関係インストール
```bash
cd frontend
npm install
```

#### 2. 環境変数設定
```bash
# .env.local
NEXT_PUBLIC_API_URL=https://your-api-gateway-url.amazonaws.com/Prod
NEXT_PUBLIC_REGION=ap-northeast-1
NEXT_PUBLIC_STAGE=prod
```

#### 3. ビルド
```bash
# 本番ビルド
npm run build

# 静的エクスポート（必要に応じて）
npm run export
```

#### 4. S3デプロイ
```bash
# ビルド成果物をS3にアップロード
aws s3 sync out/ s3://ai-mon-app-prod/ai-mon/ --delete

# CloudFrontキャッシュ無効化
aws cloudfront create-invalidation \
  --distribution-id YOUR-DISTRIBUTION-ID \
  --paths "/ai-mon/*"
```

## 🛠️ 開発環境構築

### ローカル開発環境

#### 1. 前提条件
```bash
# Node.js 22.x
nvm install 22
nvm use 22

# Docker (DynamoDB Local用)
docker --version

# AWS CLI & SAM CLI
pip install aws-cli aws-sam-cli
```

#### 2. DynamoDB Local起動
```bash
# DynamoDB Local起動
docker run -p 8000:8000 amazon/dynamodb-local

# テーブル作成スクリプト実行
cd scripts
node create-local-tables.js
```

#### 3. Lambda関数ローカル実行
```bash
cd backend/src/lambda

# ローカルAPI起動
sam local start-api --port 3001

# 環境変数設定
export USERS_TABLE_NAME=UsersTable-local
export SESSIONS_TABLE_NAME=SessionsTable-local
# ... その他の環境変数
```

#### 4. フロントエンド開発サーバー
```bash
cd frontend

# 開発サーバー起動
npm run dev

# ブラウザで確認
open http://localhost:3000
```

### 開発用設定ファイル

#### docker-compose.yml
```yaml
version: '3.8'
services:
  dynamodb-local:
    image: amazon/dynamodb-local
    ports:
      - "8000:8000"
    command: ["-jar", "DynamoDBLocal.jar", "-sharedDb", "-inMemory"]
  
  localstack:
    image: localstack/localstack
    ports:
      - "4566:4566"
    environment:
      - SERVICES=s3,secretsmanager
      - DEBUG=1
```

#### package.json (開発スクリプト)
```json
{
  "scripts": {
    "dev:full": "concurrently \"npm run dev:backend\" \"npm run dev:frontend\"",
    "dev:backend": "cd backend/src/lambda && sam local start-api",
    "dev:frontend": "cd frontend && npm run dev",
    "dev:db": "docker-compose up dynamodb-local",
    "test": "npm run test:backend && npm run test:frontend",
    "test:backend": "cd backend && npm test",
    "test:frontend": "cd frontend && npm test"
  }
}
```

## 🔧 設定管理

### 環境変数管理

#### Lambda関数環境変数
```yaml
# template.yaml
Environment:
  Variables:
    USERS_TABLE_NAME: !Ref UsersTableName
    SESSIONS_TABLE_NAME: !Ref SessionsTableName
    SCORES_TABLE_NAME: !Ref ScoresTableName
    RESOURCES_TABLE_NAME: !Ref ResourcesTableName
    QUIZ_GROUPS_TABLE_NAME: !Ref QuizGroupsTableName
    QUESTIONS_TABLE_NAME: !Ref QuestionsTableName
    AIMON_SECRET_NAME: !Ref AimonSecretName
    CLOUD_FRONT_API_SECRET_VALUE: !Ref CloudFrontSecretHeaderValue
```

#### フロントエンド環境変数
```typescript
// config.ts
export const config = {
  apiBaseUrl: process.env.NEXT_PUBLIC_API_URL || 'http://localhost:3001',
  region: process.env.NEXT_PUBLIC_REGION || 'ap-northeast-1',
  stage: process.env.NEXT_PUBLIC_STAGE || 'dev',
  isDevelopment: process.env.NODE_ENV === 'development',
  isProduction: process.env.NODE_ENV === 'production'
};
```

### Secrets Manager設定

#### シークレット構造
```json
{
  "openai_api_key": "sk-...",
  "gemini_api_key": "AIza...",
  "admin_user_ids": [
    "admin-user-uuid-1",
    "admin-user-uuid-2"
  ],
  "cloudfront_secret": "your-secret-value",
  "basic_auth_credentials": {
    "username": "admin",
    "password": "secure-password"
  }
}
```

#### シークレット取得コード
```javascript
// Lambda関数内でのシークレット取得
const AWS = require('aws-sdk');
const secretsManager = new AWS.SecretsManager();

async function getSecrets() {
  const result = await secretsManager.getSecretValue({
    SecretId: process.env.AIMON_SECRET_NAME
  }).promise();
  
  return JSON.parse(result.SecretString);
}
```

## 📊 監視・ログ設定

### CloudWatch設定

#### ログ保持期間設定
```bash
# Lambda関数ログ保持期間設定
aws logs put-retention-policy \
  --log-group-name /aws/lambda/ai-mon-backend-UsersRegisterFunction \
  --retention-in-days 7
```

#### カスタムメトリクス
```javascript
// Lambda関数内でのカスタムメトリクス送信
const AWS = require('aws-sdk');
const cloudwatch = new AWS.CloudWatch();

await cloudwatch.putMetricData({
  Namespace: 'AiMon/Application',
  MetricData: [{
    MetricName: 'UserRegistration',
    Value: 1,
    Unit: 'Count',
    Dimensions: [{
      Name: 'Environment',
      Value: process.env.STAGE
    }]
  }]
}).promise();
```

### アラーム設定

#### エラー率アラーム
```bash
aws cloudwatch put-metric-alarm \
  --alarm-name "AiMon-HighErrorRate" \
  --alarm-description "High error rate in Lambda functions" \
  --metric-name "Errors" \
  --namespace "AWS/Lambda" \
  --statistic "Sum" \
  --period 300 \
  --threshold 10 \
  --comparison-operator "GreaterThanThreshold" \
  --evaluation-periods 2
```

## 🔐 セキュリティ設定(必要に応じて設定してください)

### IAM ロール・ポリシー

#### Lambda実行ロール
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "dynamodb:GetItem",
        "dynamodb:PutItem",
        "dynamodb:UpdateItem",
        "dynamodb:DeleteItem",
        "dynamodb:Query",
        "dynamodb:Scan"
      ],
      "Resource": [
        "arn:aws:dynamodb:*:*:table/UsersTable*",
        "arn:aws:dynamodb:*:*:table/SessionsTable*",
        "arn:aws:dynamodb:*:*:table/QuestionsTable*",
        "arn:aws:dynamodb:*:*:table/QuizGroupsTable*",
        "arn:aws:dynamodb:*:*:table/ScoresTable*",
        "arn:aws:dynamodb:*:*:table/ResourcesTable*"
      ]
    },
    {
      "Effect": "Allow",
      "Action": [
        "secretsmanager:GetSecretValue"
      ],
      "Resource": "arn:aws:secretsmanager:*:*:secret:aimon-secrets-*"
    },
    {
      "Effect": "Allow",
      "Action": [
        "bedrock:InvokeModel"
      ],
      "Resource": "arn:aws:bedrock:ap-northeast-1::foundation-model/amazon.nova-lite-v1:0"
    }
  ]
}
```

### WAF設定

#### 基本的なWAFルール
```json
{
  "Name": "AiMonWebACL",
  "Rules": [
    {
      "Name": "RateLimitRule",
      "Priority": 1,
      "Statement": {
        "RateBasedStatement": {
          "Limit": 2000,
          "AggregateKeyType": "IP"
        }
      },
      "Action": {
        "Block": {}
      }
    },
    {
      "Name": "SQLInjectionRule",
      "Priority": 2,
      "Statement": {
        "ManagedRuleGroupStatement": {
          "VendorName": "AWS",
          "Name": "AWSManagedRulesSQLiRuleSet"
        }
      },
      "Action": {
        "Block": {}
      }
    }
  ]
}
```

## 🚀 CI/CD パイプライン

### GitHub Actions設定

#### .github/workflows/deploy.yml
```yaml
name: Deploy AI-Mon

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
        with:
          node-version: '22'
      
      - name: Install dependencies
        run: |
          cd frontend && npm ci
          cd ../backend/src/lambda && npm ci
      
      - name: Run tests
        run: |
          cd frontend && npm test
          cd ../backend && npm test
      
      - name: Lint
        run: |
          cd frontend && npm run lint
          cd ../backend && npm run lint

  deploy:
    needs: test
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main'
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
        with:
          node-version: '22'
      
      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v2
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          aws-region: ap-northeast-1
      
      - name: Deploy backend
        run: |
          cd backend/src/lambda
          sam build
          sam deploy --no-confirm-changeset --no-fail-on-empty-changeset
      
      - name: Deploy frontend
        run: |
          cd frontend
          npm ci
          npm run build
          aws s3 sync out/ s3://ai-mon-app-prod/ai-mon/ --delete
          aws cloudfront create-invalidation --distribution-id ${{ secrets.CLOUDFRONT_DISTRIBUTION_ID }} --paths "/ai-mon/*"
```

## 🔍 トラブルシューティング

### よくある問題と解決方法

#### 1. Lambda関数のコールドスタート
```bash
# Provisioned Concurrency設定
aws lambda put-provisioned-concurrency-config \
  --function-name ai-mon-backend-UsersLoginFunction \
  --provisioned-concurrency-config ProvisionedConcurrencyCount=2
```

#### 2. DynamoDB スロットリング
```bash
# オンデマンド課金への変更
aws dynamodb modify-table \
  --table-name UsersTable \
  --billing-mode PAY_PER_REQUEST
```

#### 3. CloudFront キャッシュ問題
```bash
# 全キャッシュ無効化
aws cloudfront create-invalidation \
  --distribution-id YOUR-DISTRIBUTION-ID \
  --paths "/*"
```

### ログ確認方法

#### Lambda関数ログ
```bash
# 最新ログ確認
aws logs tail /aws/lambda/ai-mon-backend-UsersLoginFunction --follow

# エラーログ検索
aws logs filter-log-events \
  --log-group-name /aws/lambda/ai-mon-backend-UsersLoginFunction \
  --filter-pattern "ERROR"
```

#### DynamoDB メトリクス
```bash
# スロットリング確認
aws cloudwatch get-metric-statistics \
  --namespace AWS/DynamoDB \
  --metric-name ThrottledRequests \
  --dimensions Name=TableName,Value=UsersTable \
  --start-time 2025-01-01T00:00:00Z \
  --end-time 2025-01-01T23:59:59Z \
  --period 3600 \
  --statistics Sum
```

## 📋 チェックリスト

### デプロイ前チェック
- [ ] AWS認証情報設定済み
- [ ] 必要なツールインストール済み
- [ ] Secrets Manager設定済み
- [ ] S3バケット作成済み
- [ ] 環境変数設定済み

### デプロイ後チェック
- [ ] Lambda関数正常動作確認
- [ ] DynamoDB テーブル作成確認
- [ ] CloudFront配信確認
- [ ] API Gateway エンドポイント確認
- [ ] フロントエンド表示確認

### セキュリティチェック
- [ ] IAM ロール最小権限設定
- [ ] Secrets Manager機密情報設定
- [ ] WAF ルール設定
- [ ] CloudFront Functions認証設定
- [ ] HTTPS通信確認
