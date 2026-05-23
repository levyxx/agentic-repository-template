---
name: unit-testing
description: |
  ユニットテストを作成する。
  「テスト書いて」「テスト追加」「カバレッジ」「write tests」で発火。
---

# Unit Testing

## When to Use

- 新しいテストを追加するとき
- カバレッジを向上させたいとき
- テスト対象の関数やモジュールが指定されたとき

## Quick Start

1. テスト対象のファイルを特定する
2. テンプレートに従ってテストファイルを作成する
3. 正常系・異常系・エッジケースを網羅する

## Guidelines

- テストファイルは `__tests__/` または `*.test.ts` に配置する
- Arrange-Act-Assert パターンに従う
- モックは最小限にし、実際の挙動をテストする
- テスト名は日本語で「〜の場合、〜すること」の形式にする

## References

- [テストテンプレート](./templates/test-template.ts)
