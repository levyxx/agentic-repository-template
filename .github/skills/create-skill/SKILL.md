---
name: create-skill
description: 新しい Agent Skill を作成する。新しいスキルやAgent Skill、SKILLS.md などを作成するように頼まれたときにこのスキルを使用してください。スキルのディレクトリ構造、SKILL.md のテンプレート、ベストプラクティスに従って新しいスキルを scaffolding する。
---

# Create Skill

新しい Agent Skill を作成するためのガイドスキル。

## When to Use

- 新しい Agent Skill を作成するとき
- SKILL.md のテンプレートが必要なとき
- スキルのディレクトリ構造をセットアップするとき
- 既存のスキルを参考にして新しいスキルを追加するとき

## Quick Start

1. スキル名を決める（小文字、ハイフン区切り、最大64文字）
2. `.github/skills/{skill-name}/` ディレクトリを作成する
3. `SKILL.md` を作成する（YAML フロントマター + Markdown 本文）
4. 必要に応じてサブディレクトリ（`scripts/`, `references/`, `examples/`, `assets/`）を追加する

## ディレクトリ構造

新しいスキルは以下の構造で作成すること：

```
.github/skills/{skill-name}/
├── SKILL.md            # 必須：スキル定義ファイル
├── scripts/            # オプション：ヘルパースクリプト・自動化ツール
├── references/         # オプション：参照ドキュメント・API仕様
├── examples/           # オプション：実装例・サンプルコード
└── assets/             # オプション：テンプレート・アーキテクチャ図
```

シンプルなスキルであれば `SKILL.md` のみで十分動作する。

## SKILL.md の書き方

### YAML フロントマター

```yaml
---
name: skill-name          # 必須：最大64文字、小文字・ハイフン区切り
description: |             # 必須：最大1024文字、発火判定に使用される
  スキルの説明。いつ使うべきかを明記。
  「トリガーワード1」「トリガーワード2」で発火。
---
```

### フィールド一覧

| フィールド   | 必須 | 制限         | 説明                                   |
| ------------ | ---- | ------------ | -------------------------------------- |
| name         | ✅   | 最大64文字   | スキル識別子（小文字、ハイフン区切り） |
| description  | ✅   | 最大1024文字 | 発火判定に使われる（重要！）           |
| license      | ❌   | –            | ライセンス情報                         |

### Markdown 本文テンプレート

```markdown
# スキル名

## When to Use

- 発火条件1
- 発火条件2

## Quick Start

1. ステップ1
2. ステップ2

## Guidelines

- ガイドライン1
- ガイドライン2

## References

- 参照ドキュメント(`./references/doc.md`)
```

## Guidelines

### 命名規則

- スキル名は **小文字** で **ハイフン区切り** にする（例：`unit-testing`, `blog-scraper`）
- 最大 **64文字** まで
- 分かりやすく、スキルの目的が名前から推測できること

### description の書き方（最重要）

`description` は Copilot がスキルを読み込むかどうかを判断する材料になる。以下を必ず含めること：

1. **何をするスキルか** を1行で説明
2. **いつ使うべきか** を具体的に記述
3. **トリガーとなる自然言語フレーズ** を「」で列挙（日本語・英語両方推奨）

#### 良い例

```yaml
description: |
  ユニットテストを作成する。
  「テスト書いて」「テスト追加」「カバレッジ」で発火。
```

#### 悪い例

```yaml
description: テスト関連のスキル
```

### ファイル参照

- スキル内のファイルは相対パスで参照する
- 例：`./scripts/helper.sh`, `./assets/template.ts`
- SKILL.md から参照されたファイルは Copilot のコンテキストに読み込まれる

### スキルの粒度

- 1つのスキルは **1つの明確な責務** を持つようにする
- 複数の目的を持つ場合は、スキルを分割することを検討する

## References

- [VS Code Docs – Agent Skills](https://code.visualstudio.com/docs/copilot/customization/agent-skills)
- [GitHub Docs – About Agent Skills](https://docs.github.com/en/copilot/concepts/agents/about-agent-skills)
- [SKILL.md テンプレート](./assets/skill-template.md)
- [実装例](./examples/)
