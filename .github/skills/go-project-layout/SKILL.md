---
name: go-project-layout
description: Goプロジェクトの標準レイアウト・ディレクトリ構造を設計・適用する。プロジェクト新規作成時のディレクトリ設計、リファクタ時の構造見直し、パッケージ配置の判断、cmd/internal/pkg の使い分け、vendor管理、APIやデプロイ設定の配置方針を提供する。「Goプロジェクト構成」「ディレクトリ設計」「プロジェクトレイアウト」「cmd internal pkg」「Go標準構成」「リファクタ」「パッケージ設計」「プロジェクト設計」「Go project layout」で発火。
---

# Go Project Layout

Goプロジェクトの標準的なディレクトリ構造・設計方針をまとめたスキル。  
プロジェクト新規作成時・リファクタ時・設計レビュー時に参照し、一貫性のある構成を維持するためのガイドラインを提供する。

詳細なレイアウト仕様: [go_layout.md](../../../go_layout.md)

## When to Use

- 新しいGoプロジェクトを開始するとき
- 既存プロジェクトのディレクトリ構造をリファクタするとき
- パッケージをどのディレクトリに配置すべきか迷ったとき
- `cmd` / `internal` / `pkg` の使い分けを判断するとき
- ライブラリ vs アプリケーションの構成を決定するとき
- プロジェクト設計レビューを行うとき

## Quick Start

```
myapp/
├── cmd/
│   └── myapp/
│       └── main.go        # エントリポイント（薄く保つ）
├── internal/
│   ├── app/               # アプリ固有のロジック
│   └── pkg/               # 内部共有ライブラリ
├── pkg/                   # 外部公開可能なライブラリ
├── api/                   # OpenAPI/Swagger/Proto定義
├── configs/               # 設定ファイルテンプレート
├── scripts/               # ビルド・インストール・解析スクリプト
├── build/                 # パッケージング・CI設定
├── deployments/           # Kubernetes/Helm/docker-compose等
├── test/                  # 外部テストアプリ・テストデータ
├── docs/                  # ドキュメント
├── go.mod
└── go.sum
```

---

## Guidelines

### ディレクトリ選択の判断基準

| 配置先 | 条件 |
|--------|------|
| `/cmd/{appname}/` | 実行バイナリのエントリポイント。`main.go` のみで薄く保つ |
| `/internal/` | 他プロジェクトにインポートさせたくないプライベートコード（Goコンパイラが強制） |
| `/pkg/` | 外部プロジェクトへの公開を許可するライブラリコード |
| `/vendor/` | 依存関係のローカルコピー（Go Modules使用時は省略可） |
| `/api/` | OpenAPI/Swagger仕様、JSONスキーマ、Proto定義 |
| `/configs/` | 設定ファイルテンプレート・デフォルト設定 |
| `/scripts/` | ビルド・インストール・解析スクリプト（Makefileを薄く保つため） |
| `/build/` | Docker/AMI/OS パッケージ設定、CI設定 |
| `/deployments/` | k8s/Helm/docker-compose/terraform等のデプロイ設定 |
| `/test/` | 外部テストアプリ・テストデータ |

### 重要な原則

1. **`/cmd` は薄く保つ**  
   `main.go` には `internal` や `pkg` からコードをインポートして呼び出すだけの最小限の処理のみ記述する。ビジネスロジックは絶対に書かない。

2. **`/internal` を積極的に使う**  
   外部公開の必要がないコードは必ず `/internal` に配置する。`/pkg` に置くものは「他者が使っても問題ない」と確信できるものだけ。

3. **`/src` は作らない**  
   Java由来の `/src` ディレクトリはGoプロジェクトでは使用しない。

4. **小規模プロジェクトはシンプルに**  
   プロジェクトが小さければ `main.go` 1ファイルから始めて良い。構造は必要になってから追加する。

5. **Go Modules を使用する**  
   Go 1.14以降は `go.mod` ベースのモジュール管理を使用する。`$GOPATH` の制約を受けない。

### ライブラリ開発の場合の注意

- `/vendor` ディレクトリに依存関係をコミットしない
- `cmd/` は不要な場合が多い
- 公開APIは `/pkg` に、内部実装は `/internal` に配置する

### プロジェクト規模別の推奨構成

**小規模（PoC・個人プロジェクト）**
```
myapp/
├── main.go
├── go.mod
└── go.sum
```

**中規模（チーム開発・単一バイナリ）**
```
myapp/
├── cmd/myapp/main.go
├── internal/
│   └── (ビジネスロジック)
├── go.mod
└── go.sum
```

**大規模（マイクロサービス・複数バイナリ・ライブラリ公開あり）**
```
myapp/
├── cmd/
│   ├── server/main.go
│   └── worker/main.go
├── internal/
│   ├── app/
│   └── pkg/
├── pkg/
├── api/
├── configs/
├── deployments/
├── scripts/
├── build/
├── test/
├── docs/
├── go.mod
└── go.sum
```

## References

- [Go Project Layout 詳細仕様](../../../go_layout.md)
- [Effective Go](https://golang.org/doc/effective_go.html#names)
- [Go Code Review Comments](https://go.dev/wiki/CodeReviewComments)
- [Style guideline for Go packages](https://rakyll.org/style-packages)
