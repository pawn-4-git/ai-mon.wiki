# インフラ構成

「あいもん」は AWS 上にサーバーレスアーキテクチャで構築されています。

## 🏗️ アーキテクチャ概要

```
┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐
│   CloudFront    │────│   API Gateway    │────│   Lambda 関数   │
│   (CDN/Cache)   │    │   (REST API)     │    │   (30+ 関数)    │
└─────────────────┘    └──────────────────┘    └─────────────────┘
         │                        │                        │
         │                        │                        │
┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐
│   S3 Buckets    │    │   CloudFront     │    │   DynamoDB      │
│ (Static Assets) │    │   Functions      │    │   (6 Tables)    │
└─────────────────┘    └──────────────────┘    └─────────────────┘
                                │                        │
                                │                        │
                       ┌──────────────────┐    ┌─────────────────┐
                       │ Secrets Manager  │    │ Amazon Bedrock  │
                       │  (API Keys)      │    │  (Nova Lite)    │
                       └──────────────────┘    └─────────────────┘
```

## 🔧 主要コンポーネント

### 1. AWS Lambda 関数（30+ 関数）

#### ユーザー管理
- **usersRegister**: ユーザー登録
- **usersLogin**: ユーザーログイン
- **usersGet**: ユーザー情報取得
- **usersLogout**: ユーザーログアウト
- **usersDelete**: ユーザー削除
- **usersUpdate**: ユーザー情報更新
- **usersInactiveDelete**: 非アクティブユーザー自動削除

#### クイズグループ管理
- **quizGroupsCreate**: クイズグループ作成
- **quizGroupsList**: クイズグループ一覧取得
- **quizGroupsGet**: クイズグループ詳細取得
- **quizGroupsUpdate**: クイズグループ更新
- **quizGroupsDelete**: クイズグループ削除

#### 問題管理
- **questionsCreate**: 問題作成
- **questionsList**: 問題一覧取得
- **questionsGet**: 問題詳細取得
- **questionsUpdate**: 問題更新
- **questionsDelete**: 問題削除

#### クイズ実行・解答
- **answersSubmit**: 解答提出
- **quizCompletion**: クイズ完了処理
- **userAnswerSelection**: ユーザー解答選択
- **resultsGet**: 結果取得

#### 成績管理
- **scoresCreate**: 成績記録作成
- **scoresDelete**: 成績記録削除
- **scoreHistoryGet**: 成績履歴取得
- **performanceAnalysisGet**: 成績分析取得

#### リソース管理
- **resourcesCreate**: リソース作成
- **resourcesList**: リソース一覧取得
- **resourcesListAll**: 全リソース取得
- **resourcesDelete**: リソース削除

#### AI機能
- **aiGenerateQuestion**: AI問題生成
- **aiGenerateChoices**: AI選択肢生成

### 2. API Gateway 設定

**ベースURL**: `https://{api-id}.execute-api.{region}.amazonaws.com/Prod/`

#### 主要エンドポイント
```
POST   /users/register              # ユーザー登録
POST   /users/login                 # ログイン
GET    /users/get                   # ユーザー情報取得
POST   /users/logout                # ログアウト
DELETE /users/{userId}              # ユーザー削除

POST   /quiz-groups                 # クイズグループ作成
GET    /quiz-groups                 # クイズグループ一覧
GET    /quiz-groups/{groupId}       # クイズグループ詳細
PUT    /quiz-groups/{groupId}       # クイズグループ更新
DELETE /quiz-groups/{groupId}       # クイズグループ削除

POST   /quiz-groups/{groupId}/questions  # 問題作成
GET    /quiz-groups/{groupId}/questions  # 問題一覧
GET    /questions/{questionId}           # 問題詳細
PUT    /questions/{questionId}           # 問題更新
DELETE /questions/{questionId}           # 問題削除

POST   /quizzes/{quizId}/answers     # 解答提出
POST   /quizzes/completion          # クイズ完了
POST   /quizzes/user-answer         # ユーザー解答選択
GET    /results/{quizSessionId}     # 結果取得

POST   /scores                      # 成績記録作成
GET    /scores                      # 成績履歴取得
DELETE /scores/{quizSessionId}      # 成績記録削除

POST   /ai/generate-question        # AI問題生成
POST   /ai/generate-choices         # AI選択肢生成
```

### 3. CloudFront 配信設定

#### オリジン構成
1. **API Gateway オリジン**: REST API エンドポイント
2. **Contents S3 オリジン**: 静的コンテンツ（画像等）
3. **App S3 オリジン**: フロントエンドアプリケーション

#### キャッシュ動作
- **API エンドポイント**: キャッシュなし（動的コンテンツ）
- **静的リソース**: 長期キャッシュ（86400秒）
- **特定API**: 短期キャッシュ（600秒）

#### セキュリティ機能
- **CloudFront Functions**: Basic認証
- **カスタムヘッダー**: API Gateway保護
- **OAC (Origin Access Control)**: S3アクセス制御

### 4. DynamoDB 構成

6つのテーブルでマルチテーブル設計を採用：

1. **UsersTable**: ユーザー情報
2. **SessionsTable**: セッション管理（TTL有効）
3. **QuizGroupsTable**: クイズグループ
4. **QuestionsTable**: 問題データ
5. **ScoresTable**: 成績記録
6. **ResourcesTable**: 参考リソース

### 5. セキュリティ・認証

#### AWS Secrets Manager
- OpenAI/Gemini API キー
- 特権ユーザーID
- その他機密情報

#### CloudFront Functions
- Basic認証実装
- アクセス制御

#### IAM ポリシー
- Lambda実行ロール
- DynamoDB アクセス権限
- Secrets Manager アクセス権限

### 6. AI統合

#### Amazon Bedrock
- **モデル**: Nova Lite v1.0
- **リージョン**: ap-northeast-1
- **用途**: 問題・選択肢自動生成

## 🚀 デプロイメント

### SAM (Serverless Application Model)
```bash
# ビルド
sam build

# デプロイ
sam deploy --guided
```

### CDK (Cloud Development Kit)
DynamoDB テーブルは個別にCDKで管理：
```bash
# 各テーブルのデプロイ
cd backend/iac/dynamodb/UsersTable
cdk deploy
```

## 📊 監視・ログ

- **CloudWatch Logs**: Lambda関数ログ
- **CloudWatch Metrics**: パフォーマンス監視
- **X-Ray**: 分散トレーシング（オプション）

## 🔧 環境変数

各Lambda関数で使用される主要な環境変数：
```
USERS_TABLE_NAME
SESSIONS_TABLE_NAME
SCORES_TABLE_NAME
RESOURCES_TABLE_NAME
QUIZ_GROUPS_TABLE_NAME
QUESTIONS_TABLE_NAME
AIMON_SECRET_NAME
CLOUD_FRONT_API_SECRET_VALUE
```

## 💰 コスト最適化

- **Pay-per-request**: DynamoDB課金モデル
- **サーバーレス**: Lambda使用量ベース課金
- **CloudFront**: エッジキャッシュによる転送量削減
- **TTL**: 自動データ削除によるストレージ最適化
