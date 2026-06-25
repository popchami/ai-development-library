# AI Workflow

このドキュメントは、AI Development Library を使ったAI駆動開発の標準ワークフローを定義します。

---

## 1. Purpose

複数のAIを使っても、同じルール・同じ品質で開発できるようにすることが目的です。

---

## 2. Basic Workflow

```txt
Project Idea
↓
Project Selection
↓
Template Selection
↓
Docs Creation
↓
Implementation
↓
Review
↓
Test
↓
Release
↓
Handoff
```

---

## 3. AI Roles

| AI | Recommended Role |
|---|---|
| ChatGPT | 要件整理、仕様作成、レビュー、相談 |
| Claude | 長文仕様レビュー、設計レビュー、文章整理 |
| Codex | 実装、コード変更、修正 |
| GitHub Copilot | コード補完、細かい修正、GitHub上の支援 |

---

## 4. Project Start Workflow

1. プロジェクト概要を整理する
2. PROJECT_SELECTION_GUIDE.md で種類を判定する
3. TEMPLATE_SELECTION_GUIDE.md で必要テンプレートを選ぶ
4. テンプレートを対象プロジェクトへコピーする
5. PROJECT_OVERVIEW と MVP_SPEC を埋める
6. AI_RULES を配置する
7. HANDOFF を作成する

---

## 5. Feature Development Workflow

1. FEATURE_SPEC を作成する
2. 関連するUI・データ仕様を確認する
3. AIに実装を依頼する
4. AI_REVIEW_CHECKLIST でレビューする
5. TEST_PLAN に従って確認する
6. HANDOFF を更新する

---

## 6. Review Workflow

1. 変更ファイルを確認する
2. 仕様書との一致を確認する
3. MVP外の実装がないか確認する
4. UI・データ・アーキテクチャの矛盾を確認する
5. 未確認項目を明記する

---

## 7. Release Workflow

1. MVP_SPEC の完了条件を確認する
2. TEST_PLAN を確認する
3. RELEASE_PLAN を確認する
4. CHANGELOG を更新する
5. 既知の問題を整理する
6. 公開後にHANDOFFを更新する

---

## 8. Handoff Workflow

作業を中断・終了する時は、必ずHANDOFFを更新します。

HANDOFFには以下を残します。

- 完了したこと
- 未完了のこと
- 変更ファイル
- 既知の問題
- 次にやること
- 次のAIへの注意点

---

## 9. AI Instructions

AIは以下を守ること。

- 仕様書を読まずに実装しない
- 役割に合わない作業を無理に進めない
- 不明点はHANDOFFまたはKNOWN_ISSUESに残す
- 作業後は確認方法と未完了事項を報告する
