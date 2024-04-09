# API設計書

## 目的
- FastAPIによって作成されるWebAPIについて、その目的やリクエスト、レスポンスやについて記述することを目的とする

## 前提条件
- FQDNは省略し、パスパラメータのみ記述する。
- `/books/:id`のように動的にリソースを指定するパラメータに関しては`:id`を利用することとする
- 各フィールドの型については記述しない

### レビューの新規登録

#### 目的
- レビューの作成を行うため

#### メソッドとエンドポイント
- [POST] /books/:id/reviews

#### リクエスト
- ボディ
下記の形式とする
``` json
{
    "review": {
        "reviewer_name": "new reviewer_name",
        "content": "new content",
        "rating": 5
    }
}
```

#### レスポンス
- ボディ
``` json
{
    "id": 3,
    "content": "new content",
    "created_at": "2024-04-09T11:11:56",
    "book_id": 1,
    "reviewer_name": "new reviewer_name",
    "rating": 5,
    "updated_at": "2024-04-09T11:11:56"
}
```

- ステータスコード
    - 201
- ヘッダー
    - Location(リソースが作成された場所を示す。今回の例では`/books/1/reviews/3`)

#### 想定されるエラー
- 500
- 422

### レビューの一覧取得

#### 目的
- レビューの一覧を取得するため

#### メソッドとエンドポイント
- [GET] /books/:id/reviews

#### リクエスト
- ボディ
    - 特になし

#### レスポンス
- ボディ
``` json
[
    {
        "id": 1,
        "reviewer_name": "Reviewer 1",
        "content": "Great book",
        "rating": 5
    },
    {
        "id": 2,
        "reviewer_name": "Reviewer 2",
        "content": "Excellent read",
        "rating": 4
    },...
```
- ステータスコード
    - 200
- ヘッダー
    - 特になし

#### 想定されるエラー
- 500

### レビューの詳細情報取得

#### 目的
- レビューの詳細情報を取得するため

#### メソッドとエンドポイント
- [GET] /books/:id/reviews/:id

#### リクエスト
- ボディ
    - 特になし

#### レスポンス
- ボディ
``` json
{
    "reviewer_name": "Reviewer 1",
    "content": "Great book",
    "rating": 5
}
```
- ステータスコード
    - 200
- ヘッダー
    - 特になし

#### 想定されるエラー
- 500

### レビューの更新

#### 目的
- レビューの情報を更新するため

#### メソッドとエンドポイント
- [PUT] /books/:id/reviews/:id

#### リクエスト
- ボディ
``` json
{
    "review": {
        "reviewer_name": "changed",
        "content": "changed",
        "rating": 1
    }
}
```

#### レスポンス
- ボディ
``` json
{
    "reviewer_name": "changed",
    "content": "changed",
    "rating": 1
}
```

- ステータスコード
    - 200
- ヘッダー
    - 特になし

#### 想定されるエラー
- 500
- 404
- 422

### レビューの削除

#### 目的
- レビューを削除するため

#### メソッドとエンドポイント
- [DELTE] /books/:id/reviews/:id

#### リクエスト
- ボディ
    - なし

#### レスポンス
- ボディ
    - なし
- ステータスコード
    - 204
- ヘッダー
    - 特になし

#### 想定されるエラー
- 500
- 404
