# URL設計書

## 目的
各ページが持つ役割とそのリソースの場所を明確するために記述する。

## 前提条件
`/books/:id`のように:idがついているものはリソースのidを示すものとする。(/books/1であればbooksテーブルのid = 1となるリソース)

##　URLとその役割
以下に本アプリケーションのURLとそのURLがもつ役割を示す。

url | ページの役割
-- | --
/books | 本の一覧を閲覧する
/books/:id | 本の詳細情報を閲覧する
/books/new | 本の新規作成を行う
/books/:id/edit | 本の更新を行う
/books/:id/reviews | レビューの一覧を閲覧する
/books/:id/reviews/:id | レビューの詳細情報を閲覧する
/books/:id/reviews/new | レビューの新規作成を行う
/books/:id/reviews/:id/edit | レビューの更新を行う

