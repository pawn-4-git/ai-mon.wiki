# DynamoDB テーブル構成

「あいもん」では、開発の分かりやすさとメンテナンス性を重視し、各データエンティティを個別のテーブルで管理するマルチテーブルデザインを採用しています。

## 📊 テーブル一覧

| テーブル名 | 用途 | パーティションキー | GSI |
|-----------|------|------------------|-----|
| **UsersTable** | ユーザー情報管理 | UserId | AccountNameIndex |
| **SessionsTable** | セッション管理 | SessionId | - |
| **QuizGroupsTable** | 問題グループ管理 | GroupId | - |
| **QuestionsTable** | 個別問題管理 | QuestionId | GroupIdIndex |
| **ScoresTable** | 成績記録管理 | QuizSessionId | UserIdIndex |
| **ResourcesTable** | 参考リソース管理 | ResourceId | GroupIdIndex |

## 🗄️ テーブル詳細

### 1. UsersTable

ユーザーアカウント情報を格納します。

#### テーブル設定
```typescript
{
  tableName: "UsersTable",
  partitionKey: "UserId",
  billingMode: "PAY_PER_REQUEST",
  timeToLiveAttribute: "ExpiresAt"
}
```

#### 属性定義
| 属性名 | 型 | 説明 |
|--------|----|----|
| `UserId` | String (PK) | 一意のユーザーID (UUID) |
| `AccountName` | String | ユーザー登録アカウント名 |
| `Role` | String | ユーザー権限 (`admin` / `user`) |
| `CreatedAt` | String | アカウント作成日時 (ISO 8601) |
| `LastLoginAt` | String | 最終ログイン日時 (ISO 8601) |
| `ExpiresAt` | Number | アカウント有効期限 (Unix timestamp, TTL) |

#### グローバルセカンダリインデックス (GSI)
```typescript
{
  indexName: "AccountNameIndex",
  partitionKey: "AccountName",
  purpose: "ログイン時のアカウント名検索"
}
```

#### CDK定義
```typescript
const table = new dynamodb.Table(this, 'UsersTable', {
  tableName: tableName,
  partitionKey: {
    name: 'UserId',
    type: dynamodb.AttributeType.STRING,
  },
  billingMode: dynamodb.BillingMode.PAY_PER_REQUEST,
  removalPolicy: cdk.RemovalPolicy.RETAIN,
  timeToLiveAttribute: 'ExpiresAt',
});

table.addGlobalSecondaryIndex({
  indexName: 'AccountNameIndex',
  partitionKey: {
    name: 'AccountName',
    type: dynamodb.AttributeType.STRING,
  },
});
```

### 2. SessionsTable

ユーザーのログインセッション情報を管理します。

#### テーブル設定
```typescript
{
  tableName: "SessionsTable",
  partitionKey: "SessionId",
  billingMode: "PAY_PER_REQUEST",
  timeToLiveAttribute: "ExpiresAt"
}
```

#### 属性定義
| 属性名 | 型 | 説明 |
|--------|----|----|
| `SessionId` | String (PK) | ランダム生成された一意のセッションID |
| `UserId` | String | 関連するユーザーのID |
| `ExpiresAt` | Number | セッション有効期限 (Unix timestamp, TTL) |
| `CreatedAt` | String | セッション作成日時 (ISO 8601) |

#### 用途
- ユーザーのログイン状態管理
- セッション有効期限切れデータの自動削除

### 3. QuizGroupsTable

問題集のグループ情報を格納します。

#### テーブル設定
```typescript
{
  tableName: "QuizGroupsTable",
  partitionKey: "GroupId",
  billingMode: "PAY_PER_REQUEST"
}
```

#### 属性定義
| 属性名 | 型 | 説明 |
|--------|----|----|
| `GroupId` | String (PK) | 一意のグループID (UUID) |
| `Name` | String | グループ名 (例: 「数学」「歴史」) |
| `QuestionCount` | Number | グループに含まれる問題数 |
| `TimeLimitMinutes` | Number | 制限時間 (分) |
| `CreatedAt` | String | 作成日時 (ISO 8601) |
| `UpdatedAt` | String | 最終更新日時 (ISO 8601) |
| `CreatedBy` | String | 作成者のUserId |

#### CDK定義
```typescript
new dynamodb.Table(this, 'QuizGroupsTable', {
  tableName: tableName,
  partitionKey: {
    name: 'GroupId',
    type: dynamodb.AttributeType.STRING,
  },
  billingMode: dynamodb.BillingMode.PAY_PER_REQUEST,
  removalPolicy: cdk.RemovalPolicy.RETAIN,
});
```

### 4. QuestionsTable

各問題の詳細情報を格納します。

#### テーブル設定
```typescript
{
  tableName: "QuestionsTable",
  partitionKey: "QuestionId",
  billingMode: "PAY_PER_REQUEST"
}
```

#### 属性定義
| 属性名 | 型 | 説明 |
|--------|----|----|
| `QuestionId` | String (PK) | 一意の問題ID (UUID) |
| `GroupId` | String | 所属する問題グループのID |
| `QuestionText` | String | 問題文 |
| `Choices` | Map | 選択肢情報 |
| `Choices.Correct` | String | 正解の選択肢 |
| `Choices.Incorrect` | List | 不正解の選択肢配列 |
| `Explanation` | String | 解説文 |
| `CreatedAt` | String | 作成日時 (ISO 8601) |
| `UpdatedAt` | String | 最終更新日時 (ISO 8601) |

#### グローバルセカンダリインデックス (GSI)
```typescript
{
  indexName: "GroupIdIndex",
  partitionKey: "GroupId",
  purpose: "特定グループの全問題取得"
}
```

#### CDK定義
```typescript
const table = new dynamodb.Table(this, 'QuestionsTable', {
  tableName: tableName,
  partitionKey: {
    name: 'QuestionId',
    type: dynamodb.AttributeType.STRING,
  },
  billingMode: dynamodb.BillingMode.PAY_PER_REQUEST,
  removalPolicy: cdk.RemovalPolicy.RETAIN,
});

table.addGlobalSecondaryIndex({
  indexName: 'GroupIdIndex',
  partitionKey: {
    name: 'GroupId',
    type: dynamodb.AttributeType.STRING,
  },
});
```

### 5. ScoresTable

ユーザーがクイズを完了した際の成績を記録します。

#### テーブル設定
```typescript
{
  tableName: "ScoresTable",
  partitionKey: "QuizSessionId",
  billingMode: "PAY_PER_REQUEST"
}
```

#### 属性定義
| 属性名 | 型 | 説明 |
|--------|----|----|
| `QuizSessionId` | String (PK) | 解答セッションごとの一意のID (UUID) |
| `UserId` | String | 解答したユーザーのID |
| `GroupId` | String | 解答した問題グループのID |
| `Score` | Number | 正解率 (例: 85.5) |
| `CorrectCount` | Number | 正解数 |
| `TotalCount` | Number | 全問題数 |
| `Answers` | List | ユーザーの解答リスト |
| `SubmittedAt` | String | 解答提出日時 (ISO 8601) |
| `StartedAt` | String | 試験開始日時 (ISO 8601) |
| `ExpiresAt` | String | 試験期限日時 (ISO 8601) |

#### Answers 配列の構造
```json
{
  "QuestionId": "問題ID",
  "QuestionText": "問題文",
  "Choices": ["選択肢1", "選択肢2", "選択肢3", "選択肢4"],
  "CorrectChoice": "正解の選択肢",
  "SelectedChoice": "ユーザーが選択した解答",
  "IsCorrect": true,
  "ReferenceURL": "参考URL",
  "AfterCheck": false
}
```

#### グローバルセカンダリインデックス (GSI)
```typescript
{
  indexName: "UserIdIndex",
  partitionKey: "UserId",
  purpose: "特定ユーザーの全成績記録取得"
}
```

### 6. ResourcesTable

問題グループに関連する参考書や学習リソースのリンクを格納します。

#### テーブル設定
```typescript
{
  tableName: "ResourcesTable",
  partitionKey: "ResourceId",
  billingMode: "PAY_PER_REQUEST"
}
```

#### 属性定義
| 属性名 | 型 | 説明 |
|--------|----|----|
| `ResourceId` | String (PK) | 一意のリソースID (UUID) |
| `GroupId` | String | 関連する問題グループのID |
| `URL` | String | リソースのURL |
| `Title` | String | タイトル |
| `ImgSrc` | String | 画像URL |
| `CreatedAt` | String | 作成日時 (ISO 8601) |

#### グローバルセカンダリインデックス (GSI)
```typescript
{
  indexName: "GroupIdIndex",
  partitionKey: "GroupId",
  purpose: "特定グループの全リソース取得"
}
```

## 🔧 設計原則

### 1. マルチテーブル設計
- **分離の原則**: 各エンティティを独立したテーブルで管理
- **保守性**: テーブル構造の変更が他に影響しない
- **可読性**: データ構造が理解しやすい

### 2. インデックス戦略
- **GSI活用**: 効率的なクエリパターンをサポート
- **最小限設計**: 必要最小限のインデックスで運用コスト削減

### 3. TTL (Time To Live) 活用
- **自動削除**: 期限切れデータの自動クリーンアップ
- **ストレージ最適化**: 不要データの蓄積防止

### 4. Pay-per-request 課金
- **コスト効率**: 使用量に応じた課金
- **運用簡素化**: キャパシティ管理不要

## 📈 パフォーマンス考慮事項

### 1. ホットパーティション対策
- **UUID使用**: ランダムなパーティションキーで負荷分散
- **GSI設計**: アクセスパターンに最適化

### 2. クエリ最適化
```javascript
// 効率的なクエリ例
const params = {
  TableName: 'QuestionsTable',
  IndexName: 'GroupIdIndex',
  KeyConditionExpression: 'GroupId = :groupId',
  ExpressionAttributeValues: {
    ':groupId': groupId
  }
};
```

### 3. バッチ操作
```javascript
// バッチ書き込み例
const batchParams = {
  RequestItems: {
    'QuestionsTable': [
      { PutRequest: { Item: question1 } },
      { PutRequest: { Item: question2 } }
    ]
  }
};
```

## 🔐 セキュリティ

### 1. IAM ポリシー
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
        "dynamodb:Query"
      ],
      "Resource": "arn:aws:dynamodb:region:account:table/UsersTable"
    }
  ]
}
```

### 2. データ暗号化
- **保存時暗号化**: AWS KMS
- **転送時暗号化**: HTTPS/TLS

### 3. アクセス制御
- **最小権限**: 必要最小限のアクセス権限
- **ロール分離**: 機能別のIAMロール

## 📊 監視・メトリクス

### CloudWatch メトリクス
- **読み取り/書き込み容量**: 使用量監視
- **スロットリング**: エラー監視
- **レイテンシ**: パフォーマンス監視

### アラーム設定
```javascript
// CloudWatch アラーム例
{
  AlarmName: 'DynamoDB-HighLatency',
  MetricName: 'SuccessfulRequestLatency',
  Threshold: 100,
  ComparisonOperator: 'GreaterThanThreshold'
}
```
