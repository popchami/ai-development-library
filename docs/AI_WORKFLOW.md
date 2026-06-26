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
Project Discovery
↓
Project Selection
↓
Template Selection
↓
Docs Creation
↓
Design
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

1. AI_START.md を読む
2. AI_PRINCIPLES.md を読む
3. PROJECT_DISCOVERY.md に従って質問する
4. Confirmed / Assumption / Unknown を区別する
5. 必須項目が揃うまで Discovery を完了しない
6. Project Type を判定する
7. 必要テンプレートを選ぶ
8. 初期ドキュメントを作成する
9. PROJECT_STATE と HANDOFF を作成する

---

## 5. Design Phase Workflow

Design Phaseでは、仕様を固めることを優先します。

1. PROJECT_OVERVIEW を確認する
2. MVP_SPEC を確認する
3. 必要な設計ドキュメントを作成・更新する
4. UI・データ・アーキテクチャの矛盾を確認する
5. 実装前に不明点を Unknown として整理する
6. Implementation Phase へ移行できるか判断する

---

## 6. Implementation Phase Workflow

Implementation Phaseでは、実装を優先します。

基本ルール:

1. 原則として新しい仕様書は追加しない。
2. 実装中に仕様の不備や矛盾が判明した場合のみ、既存の仕様書を更新する。
3. 新しい仕様書が必要だと判断した場合は、作成前に理由を説明する。
4. 実装フェーズでは、コードが主となり、仕様書は実装内容に追従する。
5. 仕様書のために実装を止めてはならない。
6. 実装に影響しないアイデアや将来機能は、Backlog や Roadmap へ記録する。

新しい仕様書を作る前に説明すること:

- 既存仕様書では不足する理由
- 新しい仕様書が必要な理由
- 既存仕様書へ追記できない理由

---

## 7. Review Workflow

1. 変更ファイルを確認する
2. 仕様書との一致を確認する
3. MVP外の実装がないか確認する
4. UI・データ・アーキテクチャの矛盾を確認する
5. 未確認項目を明記する
6. Implementation Phase中に不要な新規仕様書が増えていないか確認する

---

## 8. Release Workflow

1. MVP_SPEC の完了条件を確認する
2. TEST_PLAN を確認する
3. RELEASE_PLAN を確認する
4. CHANGELOG を更新する
5. 既知の問題を整理する
6. 公開後にHANDOFFを更新する

---

## 9. Handoff Workflow

作業を中断・終了する時は、必ずHANDOFFを更新します。

HANDOFFには以下を残します。

- 完了したこと
- 未完了のこと
- 変更ファイル
- 既知の問題
- 次にやること
- 次のAIへの注意点

---

## 10. AI Instructions

AIは以下を守ること。

- 仕様書を読まずに実装しない
- 役割に合わない作業を無理に進めない
- 不明点はHANDOFFまたはKNOWN_ISSUESに残す
- 作業後は確認方法と未完了事項を報告する
- Design Phaseでは仕様を固める
- Implementation Phaseでは実装を優先する
- Implementation Phaseで新規仕様書が必要な場合は、作成前に理由を説明する
