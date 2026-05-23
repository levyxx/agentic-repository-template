---
name: api-design
description: RESTful API の設計・実装を行う。URI設計、HTTPメソッド、レスポンス設計、エラーハンドリング、認証・認可、バージョニング、キャッシュ制御、レートリミット、冪等性、OpenAPI仕様の策定など、API設計に必要な全領域を網羅する。「API設計」「API実装」「REST API」「エンドポイント設計」「OpenAPI」「レスポンス設計」「レートリミット」「冪等性」「Idempotency-Key」「APIバージョニング」「APIセキュリティ」「CORS」「ページネーション」「エラーレスポンス」「RFC 7807」で発火。
---

# API Design

RESTful API の設計・実装に関するベストプラクティスを体系的にまとめたスキル。  
URI 設計からセキュリティ、OpenAPI 運用、冪等性制御まで、プロダクション品質の API を構築するために必要なガイドラインを提供する。

## When to Use

- 新しい REST API を設計・実装するとき
- 既存 API のレビュー・改善を行うとき
- OpenAPI 仕様を策定・更新するとき
- API のセキュリティ対策を実装するとき
- レートリミットや冪等性制御を導入するとき
- エラーレスポンスの設計を統一するとき
- API バージョニング戦略を決定するとき

## Quick Start

1. URI とエンドポイントを設計する（URI 設計ガイドラインに従う）
2. OpenAPI 仕様を先に定義する（API ファースト）
3. レスポンス・エラー形式を統一する
4. 認証・認可を設計する
5. キャッシュ・レートリミット・冪等性を実装する
6. 以下のガイドラインとチェックリストで漏れを確認する

---

## Guidelines

### 1. URI 設計

- URI は**短く、入力しやすく、人間が読んで理解できる**ものにする
- **小文字のみ**で構成する
- 単語の区切りには**ハイフン**を使用する（アンダースコアやキャメルケースは避ける）
- **名詞の複数形**を使用する（`/users`, `/orders`）
- スペースやエンコードが必要な文字を含めない
- サーバ側のアーキテクチャ（技術スタック、ディレクトリ構造等）を反映しない
- URI のルール（命名規則、階層構造）はプロジェクト全体で統一する
- 一意なリソースを特定するための情報は**パス**に、フィルタリングや省略可能な情報は**クエリパラメータ**にする

```
# 良い例
GET /api/v1/users
GET /api/v1/users/{user-id}/orders
GET /api/v1/orders?status=pending&sort=created_at

# 悪い例
GET /api/v1/GetUserList          # 動詞を含む、キャメルケース
GET /api/v1/user                 # 単数形
GET /api/v1/users/get_by_status  # フィルタ条件がパスに入っている
```

### 2. エンドポイント共通部分

- `api.{サービスドメイン}/v{メジャーバージョン}` の形式にする

```
https://api.example.com/v1/users
https://api.example.com/v2/orders
```

### 3. HTTP メソッド

- 適切な HTTP メソッドを選択する

| メソッド | 用途 | 冪等性 |
|---------|------|--------|
| GET | リソースの取得 | ○ |
| POST | リソースの作成 | ✕ |
| PUT | リソースの全体更新 | ○ |
| PATCH | リソースの部分更新 | ✕ |
| DELETE | リソースの削除 | ○ |

### 4. レスポンス設計

#### データ形式
- **JSON をデフォルト**のレスポンス形式にする
- `Content-Type: application/json` を返す
- `X-Content-Type-Options: nosniff` ヘッダを返す
- `Accept` ヘッダを認識し、クライアントが指定した形式で返せるようにする
- `Date` ヘッダを返す
- **JSONP は使用しない**

#### データ構造
- レスポンスのトップレベルは**配列ではなくオブジェクト**にする（拡張性・セキュリティ）
- 不要なエンベロープを入れない
- 過度なネストを避ける
- クエリパラメータでクライアントがレスポンス内容を選択できるようにする（`?fields=id,name`）

```json
// 良い例: トップレベルがオブジェクト
{
  "items": [
    { "id": 1, "name": "Alice" },
    { "id": 2, "name": "Bob" }
  ],
  "total_count": 42,
  "next_cursor": "abc123"
}

// 悪い例: トップレベルが配列
[
  { "id": 1, "name": "Alice" },
  { "id": 2, "name": "Bob" }
]
```

#### データ名の規則
- 多くの API で同じ意味に使われている**一般的な単語**を選ぶ
- なるべく**少ない単語数**で表現する
- 変な**省略形**を使わない（`qty` → `quantity`）
- **単数形/複数形**をデータの内容に合わせる
- 単語の連結方法は API 全体で**統一**する（`snake_case` 推奨）

### 5. ページネーション

- 大きなデータセットには**カーソルベース**のページネーションを使用する
- オフセットベースは大量データでパフォーマンスが劣化するため避ける

```json
// リクエスト
GET /api/v1/users?limit=20&cursor=eyJpZCI6MTAwfQ

// レスポンス
{
  "items": [...],
  "next_cursor": "eyJpZCI6MTIwfQ",
  "has_more": true
}
```

### 6. エラーハンドリング

#### HTTP ステータスコード
- 適切なステータスコードを返す

| コード | 用途 |
|--------|------|
| 200 | 成功（GET, PUT, PATCH, DELETE） |
| 201 | リソース作成成功（POST） |
| 204 | 成功（レスポンスボディなし） |
| 400 | リクエスト不正 |
| 401 | 認証エラー |
| 403 | 認可エラー |
| 404 | リソース未発見 |
| 409 | 競合（Idempotency-Key 衝突等） |
| 422 | バリデーションエラー |
| 429 | レートリミット超過 |
| 500 | サーバ内部エラー |
| 503 | メンテナンス中 |

#### エラーレスポンス形式
- **RFC 7807（Problem Details for HTTP APIs）** に沿った形式にする
- クライアントがエラー原因を切り分けられる情報を含める
- エラーの詳細はレスポンスボディに入れる
- **HTML をエラーレスポンスとして返さない**

```json
{
  "type": "https://api.example.com/errors/validation-error",
  "title": "Validation Error",
  "status": 422,
  "detail": "The 'email' field is not a valid email address.",
  "instance": "/api/v1/users",
  "errors": [
    {
      "field": "email",
      "message": "must be a valid email address"
    }
  ]
}
```

- メンテナンス時には **503 Service Unavailable** を返す

### 7. 認証・認可

- 認証や認可が必要な場合は **OpenID Connect (OIDC)** を利用する

### 8. HATEOAS

- 効果が出やすい箇所（ワークフロー的なリソース遷移がある場合など）では適切に HATEOAS を活用する

```json
{
  "id": "order-123",
  "status": "pending",
  "_links": {
    "self": { "href": "/api/v1/orders/order-123" },
    "cancel": { "href": "/api/v1/orders/order-123/cancel", "method": "POST" },
    "payment": { "href": "/api/v1/orders/order-123/payment", "method": "POST" }
  }
}
```

### 9. キャッシュ制御

- クライアントが適切にキャッシュできるよう、以下のレスポンスヘッダを返す
  - `Cache-Control`
  - `ETag`
  - `Last-Modified`
  - `Vary`
- キャッシュさせたくないデータには `Cache-Control: no-cache` を付ける

### 10. バージョニング

- API はバージョンで管理する
- **セマンティックバージョニングのメジャーバージョン**に沿った番号を使用する
- メジャーバージョン番号を**URI に含める**（`/v1/`, `/v2/`）
- API の提供終了を考慮し、**非推奨化と終了の計画**を事前に策定する
- 一般公開 API の場合、**最低提供期間**をドキュメントに明記する

### 11. セキュリティ

- **HTTPS** で API を提供する
- JSON のエスケープを適切に行う
- JSON は `<script>` 要素では読み込めないようにする
- ブラウザからアクセスさせる API では **XSRF トークン**を利用する
- 受け取るパラメータの**不正値チェック**（マイナス値、範囲外の値等）を行う
- リクエストの再送信でデータが重複更新されないようにする
- セキュリティ対策用の各種ヘッダを付与する
- 必要に応じて **CORS** に対応する

### 12. レートリミット

- レートリミットによる制限を実装する
- 制限回数は想定ユースケースに対して**十分な量**を設定する
- 制限超過時のレスポンスに **`Retry-After` ヘッダ**を含める
- ユーザーがレートリミット情報を確認できるようにする（`X-RateLimit-Limit`, `X-RateLimit-Remaining`, `X-RateLimit-Reset` 等）

```
HTTP/1.1 429 Too Many Requests
Retry-After: 60
X-RateLimit-Limit: 1000
X-RateLimit-Remaining: 0
X-RateLimit-Reset: 1672531200
```

### 13. 冪等性制御（Idempotency-Key）

- 重大な副作用を伴う操作（注文作成、課金、送信、予約確定など）で**二重実行を防止**する
- 冪等化が必要な `POST` / `PATCH` で **`Idempotency-Key` ヘッダ**をサポートする
- スコープを明確にする（例：「認証主体 + エンドポイント + key」で一意）
- 同一キーの再送時に**初回と同一のレスポンス**を返す
- 同一キーで**異なるリクエストボディ**が送られた場合は **409 Conflict** で拒否する
- キーの保存期間（TTL）を定義する（例：24時間）
- サーバ側の永続化/キャッシュ障害時でも二重実行が起きない設計にする（少なくとも発生条件を明文化する）
- タイムアウト/通信断を想定したリトライ方針をクライアント向けに文書化する

```
# リクエスト
POST /api/v1/orders
Idempotency-Key: 550e8400-e29b-41d4-a716-446655440000
Content-Type: application/json

{ "item_id": "prod-42", "quantity": 1 }

# 再送時（同一キー・同一ボディ）→ 初回と同じレスポンスを返す
# 再送時（同一キー・異なるボディ）→ 409 Conflict
```

### 14. OpenAPI 仕様

- **OpenAPI（OAS 3.1 推奨）** で API 仕様を定義する
- OpenAPI を**実装と一致する単一の真実（SSOT）** として運用する
- 主要エンドポイントのリクエスト/レスポンスの**スキーマ（型・required・制約）** を明記する
- 代表的な成功/エラーレスポンスの **example** を含める
- 認証方式を `securitySchemes` と各 operation の `security` に反映する
- エラー形式を明確に定義する（例：`application/problem+json`）
- ページネーションのパラメータとレスポンスを定義する
- `Idempotency-Key` の利用を該当 operation にヘッダパラメータとして定義する

#### CI との統合
- OpenAPI の **lint**（命名規約・型・レスポンス整合）を CI で実施する
- OpenAPI の**破壊的変更（breaking change）** 検知を CI で実施する
- OpenAPI からドキュメント（Swagger UI / Redoc 等）を**自動生成**し、常に最新版を公開する
- OpenAPI からモック/スタブ/SDK を生成する場合、生成物の更新を**自動化**する

### 15. Go 実装固有

- Go で API を実装する場合、ルーティングに [`go-chi/chi`](https://github.com/go-chi/chi) を使用する

### 16. Chatty API の回避

- 1つのユースケースに多数のリクエストが必要になる「Chatty API」を避ける
- 関連するデータをまとめて返すエンドポイントを設計する

---

## チェックリスト（実装後の確認用）

実装完了後、以下の全項目を確認すること。詳細版は [references/api-checklist.md](./references/api-checklist.md) を参照。

| # | カテゴリ | 確認ポイント |
|---|---------|-------------|
| 1 | URI 設計 | 短く・読みやすく・小文字・ハイフン区切り・複数形・統一ルール |
| 2 | HTTP メソッド | 適切なメソッド選択・URI で一般的な単語を使用 |
| 3 | レスポンス | JSON デフォルト・適切な Content-Type・オブジェクトで返却・ネスト最小化 |
| 4 | エラー | RFC 7807 準拠・詳細エラー・HTML で返さない・適切なステータスコード |
| 5 | 認証・認可 | OAuth 2.0 / OIDC 適用 |
| 6 | キャッシュ | Cache-Control / ETag / Last-Modified / Vary / Date ヘッダ |
| 7 | バージョニング | URI にメジャーバージョン・セマンティックバージョニング・終了計画 |
| 8 | セキュリティ | HTTPS / JSON エスケープ / XSRF / パラメータ検証 / セキュリティヘッダ |
| 9 | レートリミット | 制限実装・Retry-After・情報公開 |
| 10 | 冪等性 | Idempotency-Key サポート・スコープ定義・TTL・衝突検知 |
| 11 | OpenAPI | SSOT 運用・スキーマ定義・example・CI lint・破壊的変更検知 |
| 12 | ページネーション | カーソルベース・パラメータ定義 |
| 13 | CORS | 必要な場合に対応 |

## References

- [API チェックリスト（原本）](./references/api-checklist.md)
- [RFC 7807 – Problem Details for HTTP APIs](https://www.rfc-editor.org/rfc/rfc7807)
- [OpenAPI Specification](https://spec.openapis.org/oas/latest.html)
- [go-chi/chi](https://github.com/go-chi/chi)

````
