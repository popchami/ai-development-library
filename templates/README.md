# Templates

このディレクトリには、新しいプロジェクトへコピーして使うためのテンプレートを置きます。

## Purpose

`templates/` は、AI駆動開発で使う仕様書・設計書・運用ルールの原本を管理する場所です。

ここにあるファイルは、このリポジトリ自体の仕様書ではありません。

新しいアプリ、ゲーム、Webサービス、AIツールなどを始める時に、必要なテンプレートだけを選んでコピーします。

## Start Here

まず `TEMPLATE_INDEX.md` を確認してください。

`TEMPLATE_INDEX.md` には、各テンプレートの目的・採用タイミング・優先度をまとめます。

## Basic Usage

1. 新しいプロジェクトの内容を決める
2. `TEMPLATE_INDEX.md` から必要なテンプレートを選ぶ
3. 対象プロジェクトの `docs/` 配下へコピーする
4. `<...>` や `TODO` をプロジェクト内容に合わせて書き換える
5. AIに `docs/00_START_HERE.md` から読むように指示する

## Directory Policy

```txt
templates/
├─ TEMPLATE_INDEX.md
├─ project/       プロジェクト概要・MVP・ロードマップ
├─ design/        UI・データ・アーキテクチャ・API
├─ features/      機能仕様
├─ ai/            AI作業ルール・プロンプト・レビュー
├─ quality/       テスト・品質・エラー・性能
├─ release/       リリース計画・チェックリスト
├─ maintenance/   引き継ぎ・既知の問題・運用
└─ adr/           Architecture Decision Record
```

## Template Quality Rules

テンプレートは以下を満たす必要があります。

- コピペしてすぐ使える
- どこを書き換えるか分かる
- AIが読んでも迷わない
- 目的・責務・完了条件が明確である
- 他テンプレートと責務が重複しない
- MVP開発で使える
- 将来の拡張にも耐えられる

## Naming Rule

テンプレートファイル名は以下の形式を基本とします。

```txt
<NAME>_TEMPLATE.md
```

例：

```txt
PROJECT_OVERVIEW_TEMPLATE.md
MVP_SPEC_TEMPLATE.md
FEATURE_SPEC_TEMPLATE.md
```

## Recommended Minimum Set

MVP開発を始める時は、まず以下をコピーします。

```txt
START_HERE_TEMPLATE.md
PROJECT_OVERVIEW_TEMPLATE.md
MVP_SPEC_TEMPLATE.md
GLOSSARY_TEMPLATE.md
ARCHITECTURE_TEMPLATE.md
DATA_SPEC_TEMPLATE.md
UI_UX_SPEC_TEMPLATE.md
FEATURE_SPEC_TEMPLATE.md
AI_RULES_TEMPLATE.md
TEST_PLAN_TEMPLATE.md
HANDOFF_TEMPLATE.md
```

## Important Rule

テンプレートは、特定の1プロジェクトに依存しない内容にします。

具体例は `examples/` に置きます。
