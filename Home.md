# あいもん (AI-Mon) - プロジェクト Wiki

自作の問題集を作成するためのアプリケーション「あいもん」の包括的なドキュメントです。

## 📋 目次

### 🏗️ [インフラ構成](https://github.com/pawn-4-git/ai-mon/wiki/Infrastructure%E2%80%90Configuration)
- AWS サーバーレスアーキテクチャ
- Lambda 関数一覧（30+ 関数）
- API Gateway 設定
- CloudFront 配信設定

### 🛠️ [技術スタック](https://github.com/pawn-4-git/ai-mon/wiki/Technology%E2%80%90Stack)
- フロントエンド技術
- バックエンド技術
- 開発・デプロイメント環境

### 🗄️ [DynamoDB テーブル構成](https://github.com/pawn-4-git/ai-mon/wiki/DynamoDB%E2%80%90Tables)
- 6つのテーブル詳細
- スキーマ定義
- インデックス設計

### ⚡ [機能詳細・使い方](https://github.com/pawn-4-git/ai-mon/wiki/Features%E2%80%90and%E2%80%90Usage)
- 8つの主要機能
- ユーザー向け操作ガイド
- 管理者機能

### 🔌 [API リファレンス](https://github.com/pawn-4-git/ai-mon/wiki/API%E2%80%90Reference)
- エンドポイント一覧
- Lambda 関数マッピング
- リクエスト・レスポンス仕様

### 🚀 [デプロイメント・セットアップ](https://github.com/pawn-4-git/ai-mon/wiki/Deployment%E2%80%90Setup)
- インフラデプロイ手順
- 開発環境構築
- 設定ファイル説明

---

## 🎯 プロジェクト概要

「あいもん」は、ユーザーが独自の問題集を作成し、クイズ形式で学習できるWebアプリケーションです。

### 主な特徴
- **ユーザーアカウント管理**: 簡単な登録・ログイン（パスワード不要オプション）
- **問題作成**: 手動作成 + AI自動生成（Amazon Bedrock Nova Lite）
- **クイズ機能**: ランダム出題・成績記録・解説表示
- **成績分析**: 苦手傾向分析・得点推移グラフ
- **リソース管理**: 参考書リンク・学習リソース
- **自動データ管理**: 非アクティブユーザーの自動削除

### アーキテクチャ概要
- **フロントエンド**: Next.js 15.3.5 + React 19 + TypeScript
- **バックエンド**: AWS Lambda (Node.js 22.x) + API Gateway
- **データベース**: Amazon DynamoDB（6テーブル構成）
- **配信**: Amazon CloudFront + S3
- **AI機能**: Amazon Bedrock Nova Lite
- **セキュリティ**: AWS Secrets Manager + CloudFront Functions

---

## 🚀 クイックスタート

1. **[インフラ構成](https://github.com/pawn-4-git/ai-mon/wiki/Infrastructure%E2%80%90Configuration)** - システム全体のアーキテクチャを理解
2. **[技術スタック](https://github.com/pawn-4-git/ai-mon/wiki/Technology%E2%80%90Stack)** - 使用技術の詳細を確認
3. **[DynamoDB テーブル構成](https://github.com/pawn-4-git/ai-mon/wiki/DynamoDB%E2%80%90Tables)** - データモデルを把握
4. **[機能詳細・使い方](https://github.com/pawn-4-git/ai-mon/wiki/Features%E2%80%90and%E2%80%90Usage)** - アプリケーションの機能を学習

---

## 📞 サポート・貢献

このプロジェクトに関する質問や改善提案がある場合は、GitHubのIssuesをご利用ください。

**作成者**: [@pawn-4-git](https://github.com/pawn-4-git)  
**リポジトリ**: [pawn-4-git/ai-mon](https://github.com/pawn-4-git/ai-mon)
