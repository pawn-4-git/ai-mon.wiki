# 技術スタック

「あいもん」で使用されている技術スタックの詳細です。

## 🎨 フロントエンド

### 主要フレームワーク・ライブラリ

#### Next.js 15.3.5
- **App Router**: 最新のルーティングシステム
- **Server Components**: サーバーサイドレンダリング
- **TypeScript**: 型安全性の確保
- **Turbopack**: 高速開発サーバー

#### React 19.0.0
- **最新機能**: Concurrent Features対応
- **Hooks**: 状態管理・副作用処理
- **コンポーネント設計**: 再利用可能なUI部品

#### スタイリング
- **Tailwind CSS 4.0**: ユーティリティファーストCSS
- **PostCSS**: CSS後処理
- **レスポンシブデザイン**: モバイルファースト

#### 開発ツール
- **TypeScript 5.x**: 静的型チェック
- **ESLint 9.x**: コード品質管理
- **Next.js ESLint Config**: Next.js専用ルール

#### UI/UX ライブラリ
- **react-hot-toast**: 通知・トースト表示

### フロントエンド構成

```
frontend/
├── src/
│   ├── app/                    # App Router ページ
│   │   ├── answer-status/      # 解答状況画面
│   │   ├── create-quiz/        # クイズ作成画面
│   │   ├── quiz-group/         # クイズグループ管理
│   │   ├── quiz-list/          # クイズ一覧
│   │   ├── quiz-play/          # クイズ実行画面
│   │   ├── quiz-result/        # 結果表示画面
│   │   ├── score-history/      # 成績履歴
│   │   └── terms/              # 利用規約
│   ├── components/             # 再利用可能コンポーネント
│   │   ├── Announcements.tsx   # お知らせ表示
│   │   ├── Button.tsx          # ボタンコンポーネント
│   │   ├── Card.tsx            # カードコンポーネント
│   │   ├── Footer.tsx          # フッター
│   │   └── Header.tsx          # ヘッダー
│   ├── context/                # React Context
│   ├── data/                   # 静的データ
│   ├── lib/                    # ユーティリティ関数
│   └── types/                  # TypeScript型定義
├── public/                     # 静的ファイル
├── package.json                # 依存関係管理
├── next.config.ts              # Next.js設定
├── tsconfig.json               # TypeScript設定
├── eslint.config.mjs           # ESLint設定
└── postcss.config.mjs          # PostCSS設定
```

### ビルド・デプロイ

```json
{
  "scripts": {
    "dev": "next dev --turbopack",
    "build": "next build",
    "start": "next start",
    "lint": "next lint"
  }
}
```

## ⚙️ バックエンド

### 主要技術

#### Node.js 22.x
- **最新LTS**: 安定性とパフォーマンス
- **ES Modules**: モダンなモジュールシステム
- **非同期処理**: Promise/async-await

#### AWS Lambda
- **サーバーレス**: インフラ管理不要
- **オートスケーリング**: 負荷に応じた自動拡張
- **Pay-per-use**: 使用量ベース課金

#### AWS SAM (Serverless Application Model)
- **Infrastructure as Code**: インフラのコード管理
- **ローカル開発**: SAM CLI による開発環境
- **デプロイ自動化**: CloudFormation統合

### バックエンド構成

```
backend/
├── src/
│   ├── lambda/                 # Lambda関数群
│   │   ├── usersRegister/      # ユーザー登録
│   │   ├── usersLogin/         # ログイン
│   │   ├── questionsCreate/    # 問題作成
│   │   ├── aiGenerateQuestion/ # AI問題生成
│   │   └── ...                 # その他30+ 関数
│   └── nodejs/                 # 共有ライブラリ層
└── iac/                        # Infrastructure as Code
    └── dynamodb/               # DynamoDB テーブル定義
        ├── UsersTable/         # ユーザーテーブル
        ├── QuestionsTable/     # 問題テーブル
        └── ...                 # その他テーブル
```

### Lambda 関数アーキテクチャ

#### 共有ライブラリ層
```javascript
// 共通ユーティリティ
- 認証・認可処理
- DynamoDB操作ヘルパー
- エラーハンドリング
- レスポンス形成
```

#### 関数構成パターン
```javascript
// 標準的なLambda関数構造
exports.lambdaHandler = async (event, context) => {
    try {
        // 1. リクエスト検証
        // 2. 認証・認可チェック
        // 3. ビジネスロジック実行
        // 4. データベース操作
        // 5. レスポンス返却
    } catch (error) {
        // エラーハンドリング
    }
};
```

## 🗄️ データベース

### Amazon DynamoDB
- **NoSQL**: スキーマレス設計
- **マネージドサービス**: 運用管理不要
- **オートスケーリング**: 負荷に応じた自動調整
- **Pay-per-request**: 使用量ベース課金

### CDK (Cloud Development Kit)
- **TypeScript**: 型安全なインフラ定義
- **再利用可能**: コンポーネント化
- **テスト可能**: ユニットテスト対応

## 🤖 AI・機械学習

### Amazon Bedrock
- **Nova Lite v1.0**: 軽量で高速なLLM
- **リージョン**: ap-northeast-1 (東京)
- **用途**: 
  - 問題文自動生成
  - ダミー選択肢生成
  - テキスト解析

### AI統合パターン
```javascript
// AI API呼び出し例
const response = await bedrock.invokeModel({
    modelId: 'amazon.nova-lite-v1:0',
    body: JSON.stringify({
        prompt: questionPrompt,
        max_tokens: 500
    })
});
```

## 🔐 セキュリティ

### AWS Secrets Manager
- **API キー管理**: OpenAI/Gemini キー
- **設定値管理**: 機密設定情報
- **自動ローテーション**: セキュリティ強化

### 認証・認可
- **セッション管理**: DynamoDB + TTL
- **CloudFront Functions**: エッジでの認証
- **IAM**: 最小権限の原則

## 📦 パッケージ管理

### フロントエンド
```json
{
  "dependencies": {
    "next": "15.3.5",
    "react": "^19.0.0",
    "react-dom": "^19.0.0",
    "react-hot-toast": "^2.5.2"
  },
  "devDependencies": {
    "@types/node": "^20",
    "@types/react": "^19",
    "@types/react-dom": "^19",
    "eslint": "^9",
    "tailwindcss": "^4",
    "typescript": "^5"
  }
}
```

### バックエンド
```json
{
  "dependencies": {
    "aws-sdk": "^2.x",
    "@aws-sdk/client-dynamodb": "^3.x",
    "@aws-sdk/client-bedrock": "^3.x"
  }
}
```

## 🚀 開発・デプロイメント

### 開発環境
```bash
# フロントエンド開発サーバー
npm run dev

# バックエンドローカル実行
sam local start-api

# DynamoDB ローカル
docker run -p 8000:8000 amazon/dynamodb-local
```

### CI/CD
- **GitHub Actions**: 自動ビルド・テスト
- **SAM Pipeline**: デプロイ自動化
- **CloudFormation**: インフラ管理

### 環境分離
- **開発環境**: ローカル + AWS開発アカウント
- **本番環境**: AWS本番アカウント
- **設定管理**: 環境変数 + Secrets Manager

## 📊 監視・ログ

### CloudWatch
- **ログ管理**: Lambda関数ログ
- **メトリクス**: パフォーマンス監視
- **アラーム**: 異常検知

### ログ形式
```json
{
  "timestamp": "2025-01-01T00:00:00Z",
  "level": "INFO",
  "requestId": "uuid",
  "message": "処理完了",
  "duration": 100
}
```

## 🔧 設定管理

### 環境設定
```typescript
// config.ts
export const config = {
  apiBaseUrl: process.env.NEXT_PUBLIC_API_URL,
  region: process.env.AWS_REGION,
  stage: process.env.STAGE
};
```

### 型定義
```typescript
// types/index.ts
export interface User {
  userId: string;
  accountName: string;
  role: 'admin' | 'user';
  createdAt: string;
}
```

## 📈 パフォーマンス最適化

### フロントエンド
- **Code Splitting**: 動的インポート
- **Image Optimization**: Next.js Image
- **Caching**: SWR/React Query

### バックエンド
- **Connection Pooling**: DynamoDB接続最適化
- **Cold Start対策**: Provisioned Concurrency
- **レスポンス圧縮**: gzip/brotli
