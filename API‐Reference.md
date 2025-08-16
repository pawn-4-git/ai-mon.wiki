# API リファレンス

「あいもん」のバックエンドAPIの詳細仕様です。全てのAPIはREST形式で、JSON形式のデータを扱います。

## 🌐 ベースURL

```
https://{api-gateway-id}.execute-api.{region}.amazonaws.com/Prod/
```

## 🔐 認証

### セッション認証
- **Cookie**: `sessionId`, `username`, `sessionVersionId`
- **ヘッダー**: `X-CloudFront-Secret` (CloudFront経由の場合)

### 権限レベル
- **一般ユーザー**: 基本的なCRUD操作
- **特権ユーザー**: 管理機能・削除操作
- **システム**: 自動処理・バッチ操作

## 👤 ユーザー管理 API

### POST /users/register
ユーザー登録

#### リクエスト
```json
{
  "accountName": "testuser123",
  "isAnonymous": false
}
```

#### レスポンス
```json
{
  "success": true,
  "data": {
    "userId": "uuid-string",
    "accountName": "testuser123",
    "role": "user",
    "createdAt": "2025-01-01T10:00:00Z"
  },
  "sessionId": "session-uuid"
}
```

#### エラー
- `400`: アカウント名が無効
- `409`: アカウント名が既に存在

---

### POST /users/login
ユーザーログイン

#### リクエスト
```json
{
  "accountName": "testuser123"
}
```

#### レスポンス
```json
{
  "success": true,
  "data": {
    "userId": "uuid-string",
    "accountName": "testuser123",
    "role": "user",
    "lastLoginAt": "2025-01-01T10:00:00Z"
  },
  "sessionId": "session-uuid"
}
```

#### エラー
- `401`: アカウントが存在しない
- `403`: アカウントが無効

---

### GET /users/get
ユーザー情報取得

#### ヘッダー
```
Cookie: sessionId=session-uuid; username=testuser123
```

#### レスポンス
```json
{
  "success": true,
  "data": {
    "userId": "uuid-string",
    "accountName": "testuser123",
    "role": "user",
    "createdAt": "2025-01-01T10:00:00Z",
    "lastLoginAt": "2025-01-01T10:00:00Z"
  }
}
```

#### エラー
- `401`: セッションが無効
- `404`: ユーザーが存在しない

---

### POST /users/logout
ユーザーログアウト

#### レスポンス
```json
{
  "success": true,
  "message": "ログアウトしました"
}
```

---

### DELETE /users/{userId}
ユーザー削除（特権ユーザーのみ）

#### パラメータ
- `userId`: 削除対象のユーザーID

#### レスポンス
```json
{
  "success": true,
  "message": "ユーザーを削除しました"
}
```

#### エラー
- `403`: 権限不足
- `404`: ユーザーが存在しない

## 📚 クイズグループ管理 API

### POST /quiz-groups
クイズグループ作成

#### リクエスト
```json
{
  "name": "数学基礎",
  "timeLimitMinutes": 30,
  "description": "基本的な数学問題集"
}
```

#### レスポンス
```json
{
  "success": true,
  "data": {
    "groupId": "group-uuid",
    "name": "数学基礎",
    "questionCount": 0,
    "timeLimitMinutes": 30,
    "createdAt": "2025-01-01T10:00:00Z",
    "createdBy": "user-uuid"
  }
}
```

---

### GET /quiz-groups
クイズグループ一覧取得

#### クエリパラメータ
- `limit`: 取得件数（デフォルト: 20）
- `offset`: オフセット（デフォルト: 0）

#### レスポンス
```json
{
  "success": true,
  "data": {
    "groups": [
      {
        "groupId": "group-uuid",
        "name": "数学基礎",
        "questionCount": 15,
        "timeLimitMinutes": 30,
        "createdAt": "2025-01-01T10:00:00Z",
        "updatedAt": "2025-01-01T12:00:00Z",
        "lastAttemptAt": "2025-01-01T11:00:00Z",
        "bestScore": 85.5,
        "status": "attempted"
      }
    ],
    "total": 5,
    "hasMore": false
  }
}
```

---

### GET /quiz-groups/{groupId}
クイズグループ詳細取得

#### レスポンス
```json
{
  "success": true,
  "data": {
    "groupId": "group-uuid",
    "name": "数学基礎",
    "questionCount": 15,
    "timeLimitMinutes": 30,
    "description": "基本的な数学問題集",
    "createdAt": "2025-01-01T10:00:00Z",
    "updatedAt": "2025-01-01T12:00:00Z",
    "createdBy": "user-uuid",
    "questions": [
      {
        "questionId": "question-uuid",
        "questionText": "2 + 2 = ?",
        "createdAt": "2025-01-01T10:30:00Z"
      }
    ]
  }
}
```

---

### PUT /quiz-groups/{groupId}
クイズグループ更新（特権ユーザーのみ）

#### リクエスト
```json
{
  "name": "数学基礎（改訂版）",
  "timeLimitMinutes": 45,
  "description": "更新された数学問題集"
}
```

#### レスポンス
```json
{
  "success": true,
  "data": {
    "groupId": "group-uuid",
    "name": "数学基礎（改訂版）",
    "timeLimitMinutes": 45,
    "updatedAt": "2025-01-01T15:00:00Z"
  }
}
```

---

### DELETE /quiz-groups/{groupId}
クイズグループ削除（特権ユーザーのみ）

#### レスポンス
```json
{
  "success": true,
  "message": "クイズグループを削除しました",
  "deletedQuestions": 15
}
```

## ❓ 問題管理 API

### POST /quiz-groups/{groupId}/questions
問題作成

#### リクエスト
```json
{
  "questionText": "2 + 2 = ?",
  "correctChoice": "4",
  "incorrectChoices": ["3", "5", "6"],
  "explanation": "2に2を足すと4になります。"
}
```

#### レスポンス
```json
{
  "success": true,
  "data": {
    "questionId": "question-uuid",
    "groupId": "group-uuid",
    "questionText": "2 + 2 = ?",
    "choices": {
      "correct": "4",
      "incorrect": ["3", "5", "6"]
    },
    "explanation": "2に2を足すと4になります。",
    "createdAt": "2025-01-01T10:00:00Z"
  }
}
```

---

### GET /quiz-groups/{groupId}/questions
問題一覧取得

#### レスポンス
```json
{
  "success": true,
  "data": {
    "questions": [
      {
        "questionId": "question-uuid",
        "questionText": "2 + 2 = ?",
        "choices": {
          "correct": "4",
          "incorrect": ["3", "5", "6"]
        },
        "explanation": "2に2を足すと4になります。",
        "createdAt": "2025-01-01T10:00:00Z"
      }
    ],
    "total": 15
  }
}
```

---

### GET /questions/{questionId}
問題詳細取得

#### レスポンス
```json
{
  "success": true,
  "data": {
    "questionId": "question-uuid",
    "groupId": "group-uuid",
    "questionText": "2 + 2 = ?",
    "choices": {
      "correct": "4",
      "incorrect": ["3", "5", "6"]
    },
    "explanation": "2に2を足すと4になります。",
    "createdAt": "2025-01-01T10:00:00Z",
    "updatedAt": "2025-01-01T10:00:00Z"
  }
}
```

---

### PUT /questions/{questionId}
問題更新（特権ユーザーのみ）

#### リクエスト
```json
{
  "questionText": "2 + 2 = ? (更新版)",
  "correctChoice": "4",
  "incorrectChoices": ["1", "3", "5"],
  "explanation": "更新された解説文"
}
```

#### レスポンス
```json
{
  "success": true,
  "data": {
    "questionId": "question-uuid",
    "questionText": "2 + 2 = ? (更新版)",
    "updatedAt": "2025-01-01T15:00:00Z"
  }
}
```

---

### DELETE /questions/{questionId}
問題削除（特権ユーザーのみ）

#### レスポンス
```json
{
  "success": true,
  "message": "問題を削除しました"
}
```

## 🎯 クイズ実行 API

### POST /quizzes/user-answer
ユーザー解答選択

#### リクエスト
```json
{
  "questionId": "question-uuid",
  "selectedChoice": "4",
  "afterCheck": false
}
```

#### レスポンス
```json
{
  "success": true,
  "data": {
    "questionId": "question-uuid",
    "selectedChoice": "4",
    "isCorrect": true,
    "afterCheck": false
  }
}
```

---

### POST /quizzes/{quizId}/answers
解答提出

#### リクエスト
```json
{
  "answers": [
    {
      "questionId": "question-uuid-1",
      "selectedChoice": "4",
      "afterCheck": false
    },
    {
      "questionId": "question-uuid-2",
      "selectedChoice": "正解",
      "afterCheck": true
    }
  ]
}
```

#### レスポンス
```json
{
  "success": true,
  "data": {
    "quizSessionId": "session-uuid",
    "score": 85.5,
    "correctCount": 17,
    "totalCount": 20,
    "submittedAt": "2025-01-01T11:00:00Z"
  }
}
```

---

### POST /quizzes/completion
クイズ完了処理

#### リクエスト
```json
{
  "groupId": "group-uuid",
  "answers": [
    {
      "questionId": "question-uuid",
      "selectedChoice": "4",
      "afterCheck": false
    }
  ],
  "startedAt": "2025-01-01T10:00:00Z"
}
```

#### レスポンス
```json
{
  "success": true,
  "data": {
    "quizSessionId": "session-uuid",
    "score": 85.5,
    "correctCount": 17,
    "totalCount": 20,
    "results": [
      {
        "questionId": "question-uuid",
        "questionText": "2 + 2 = ?",
        "selectedChoice": "4",
        "correctChoice": "4",
        "isCorrect": true,
        "explanation": "解説文",
        "afterCheck": false
      }
    ]
  }
}
```

---

### GET /results/{quizSessionId}
結果取得

#### レスポンス
```json
{
  "success": true,
  "data": {
    "quizSessionId": "session-uuid",
    "groupId": "group-uuid",
    "groupName": "数学基礎",
    "score": 85.5,
    "correctCount": 17,
    "totalCount": 20,
    "submittedAt": "2025-01-01T11:00:00Z",
    "results": [
      {
        "questionId": "question-uuid",
        "questionText": "2 + 2 = ?",
        "choices": ["3", "4", "5", "6"],
        "selectedChoice": "4",
        "correctChoice": "4",
        "isCorrect": true,
        "explanation": "解説文",
        "afterCheck": false
      }
    ],
    "resources": [
      {
        "title": "数学参考書",
        "imageUrl": "https://example.com/image.jpg",
        "detailUrl": "https://example.com/book"
      }
    ]
  }
}
```

## 📊 成績管理 API

### POST /scores
成績記録作成

#### リクエスト
```json
{
  "quizSessionId": "session-uuid",
  "saveScore": true
}
```

#### レスポンス
```json
{
  "success": true,
  "message": "成績を記録しました"
}
```

---

### GET /scores
成績履歴取得

#### クエリパラメータ
- `groupId`: 特定グループの成績のみ取得
- `limit`: 取得件数
- `offset`: オフセット

#### レスポンス
```json
{
  "success": true,
  "data": {
    "scores": [
      {
        "quizSessionId": "session-uuid",
        "groupId": "group-uuid",
        "groupName": "数学基礎",
        "score": 85.5,
        "correctCount": 17,
        "totalCount": 20,
        "submittedAt": "2025-01-01T11:00:00Z"
      }
    ],
    "total": 25,
    "groupStats": [
      {
        "groupId": "group-uuid",
        "groupName": "数学基礎",
        "averageScore": 78.5,
        "bestScore": 95.0,
        "attemptCount": 12,
        "lastAttemptAt": "2025-01-01T11:00:00Z"
      }
    ]
  }
}
```

---

### DELETE /scores/{quizSessionId}
成績記録削除

#### レスポンス
```json
{
  "success": true,
  "message": "成績記録を削除しました"
}
```

---

### GET /users/{userId}/performance-analysis
成績分析取得

#### レスポンス
```json
{
  "success": true,
  "data": {
    "weaknessAnalysis": {
      "weakKeywords": [
        {
          "keyword": "微分",
          "errorRate": 65.0,
          "questionCount": 8
        }
      ],
      "weakQuestionTypes": [
        {
          "type": "計算問題",
          "correctRate": 45.0,
          "questionCount": 20
        }
      ],
      "suggestions": [
        "基礎計算の反復練習",
        "公式の暗記強化"
      ]
    },
    "scoreHistory": [
      {
        "groupId": "group-uuid",
        "groupName": "数学基礎",
        "recentScores": [75, 80, 85, 90, 95],
        "dates": ["2025-01-01", "2025-01-03", "2025-01-05", "2025-01-07", "2025-01-09"]
      }
    ]
  }
}
```

## 🤖 AI機能 API

### POST /ai/generate-question
AI問題生成

#### リクエスト
```json
{
  "text": "微分とは、関数の変化率を求める数学的操作です。",
  "groupId": "group-uuid"
}
```

#### レスポンス
```json
{
  "success": true,
  "data": {
    "questionText": "微分の定義として正しいものはどれですか？",
    "correctChoice": "関数の変化率を求める操作",
    "generatedChoices": [
      "関数の積分を求める操作",
      "関数の最大値を求める操作",
      "関数のグラフを描く操作",
      "関数の定義域を求める操作"
    ]
  }
}
```

---

### POST /ai/generate-choices
AI選択肢生成

#### リクエスト
```json
{
  "questionText": "2 + 2 = ?",
  "correctAnswer": "4"
}
```

#### レスポンス
```json
{
  "success": true,
  "data": {
    "generatedChoices": [
      "3", "5", "6", "7", "8", "1", "2", "9", "0", "10"
    ]
  }
}
```

## 📚 リソース管理 API

### POST /quiz-groups/{groupId}/resources
リソース作成

#### リクエスト
```json
{
  "url": "https://example.com/book",
  "title": "数学参考書",
  "imgSrc": "https://example.com/image.jpg"
}
```

#### レスポンス
```json
{
  "success": true,
  "data": {
    "resourceId": "resource-uuid",
    "groupId": "group-uuid",
    "url": "https://example.com/book",
    "title": "数学参考書",
    "imgSrc": "https://example.com/image.jpg",
    "createdAt": "2025-01-01T10:00:00Z"
  }
}
```

---

### GET /quiz-groups-resources/{groupId}/
グループリソース一覧取得

#### レスポンス
```json
{
  "success": true,
  "data": {
    "resources": [
      {
        "resourceId": "resource-uuid",
        "url": "https://example.com/book",
        "title": "数学参考書",
        "imgSrc": "https://example.com/image.jpg",
        "createdAt": "2025-01-01T10:00:00Z"
      }
    ]
  }
}
```

---

### GET /resources/all
全リソース取得

#### レスポンス
```json
{
  "success": true,
  "data": {
    "resources": [
      {
        "resourceId": "resource-uuid",
        "groupId": "group-uuid",
        "groupName": "数学基礎",
        "url": "https://example.com/book",
        "title": "数学参考書",
        "imgSrc": "https://example.com/image.jpg"
      }
    ]
  }
}
```

---

### DELETE /resources/{resourceId}
リソース削除（特権ユーザーのみ）

#### レスポンス
```json
{
  "success": true,
  "message": "リソースを削除しました"
}
```

## 🔧 システム管理 API

### DELETE /users/inactive
非アクティブユーザー削除（システム）

#### レスポンス
```json
{
  "success": true,
  "data": {
    "deletedUsers": 5,
    "deletedQuestions": 23,
    "deletedScores": 156,
    "executionTime": "2.5s"
  }
}
```

## 📋 共通仕様

### エラーレスポンス形式
```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "入力値が無効です",
    "details": {
      "field": "accountName",
      "reason": "8文字以上の英数字である必要があります"
    }
  }
}
```

### HTTPステータスコード
- `200`: 成功
- `201`: 作成成功
- `400`: リクエストエラー
- `401`: 認証エラー
- `403`: 権限エラー
- `404`: リソースが存在しない
- `409`: 競合エラー
- `500`: サーバーエラー

### レート制限
- **一般API**: 100リクエスト/分
- **AI API**: 10リクエスト/分
- **認証API**: 20リクエスト/分

### CORS設定
```
Access-Control-Allow-Origin: https://your-domain.com
Access-Control-Allow-Methods: GET, POST, PUT, DELETE, OPTIONS
Access-Control-Allow-Headers: Content-Type, Authorization
Access-Control-Allow-Credentials: true
```
