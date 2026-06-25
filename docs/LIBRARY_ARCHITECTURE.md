# Library Architecture

このドキュメントは、AI Development Library 自体の構造と責務を定義します。

---

## 1. Purpose

このライブラリは、AI駆動開発で使うテンプレート・ルール・サンプルを管理します。

目的は、どのプロジェクトでも再利用できる標準ドキュメントを提供することです。

---

## 2. Top-Level Structure

```txt
ai-development-library/
├─ README.md
├─ docs/
├─ templates/
├─ examples/
└─ .github/
```

---

## 3. Directory Responsibilities

| Directory | Responsibility |
|---|---|
| `docs/` | このライブラリ自体の思想・構造・運用ルール |
| `templates/` | 新しいプロジェクトへコピーして使う汎用テンプレート |
| `examples/` | テンプレートを使った具体例 |
| `.github/` | GitHub上でのIssue・PR・Copilot運用 |

---

## 4. Template Categories

| Category | Purpose |
|---|---|
| `project/` | プロジェクト概要、MVP、ロードマップ、用語集 |
| `design/` | UI、データ、アーキテクチャなどの設計 |
| `features/` | 1機能ごとの仕様 |
| `ai/` | AI作業ルール、依頼文、レビュー基準 |
| `quality/` | テスト、品質、確認手順 |
| `release/` | リリース計画、公開前後の確認 |
| `maintenance/` | 引き継ぎ、既知の問題、運用 |
| `adr/` | 重要な設計判断の記録 |

---

## 5. Design Rule

テンプレートは以下の原則で設計します。

- 1ファイル1責務
- 具体例は `examples/` に分離
- 特定プロジェクト専用にしない
- AIが読む前提で構造化する
- MVP開発で使えることを優先する

---

## 6. Growth Rule

テンプレートを増やす前に、既存テンプレートで吸収できないか確認します。

新規テンプレートを追加する場合は、`templates/TEMPLATE_INDEX.md` も更新します。
