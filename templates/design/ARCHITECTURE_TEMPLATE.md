# Architecture Template

このテンプレートは、プロジェクトの技術構成・設計方針・実装ルールを定義するためのものです。

AIはこのドキュメントを、コード生成時の設計ルールとして扱います。

---

## Metadata

| Item | Value |
|---|---|
| Project Name | <プロジェクト名> |
| Status | Draft |
| Version | 0.1.0 |
| Created | YYYY-MM-DD |
| Updated | YYYY-MM-DD |

---

## 1. Purpose

このドキュメントの目的は、技術構成を固定し、AIが場当たり的な実装をしないようにすることです。

---

## 2. Technology Stack

| Area | Technology | Reason |
|---|---|---|
| Frontend | <技術名> | <理由> |
| Backend | <技術名> | <理由> |
| Database | <技術名> | <理由> |
| State Management | <技術名> | <理由> |
| Testing | <技術名> | <理由> |
| Deployment | <技術名> | <理由> |

---

## 3. Architecture Overview

```txt
<User>
↓
<UI Layer>
↓
<Application / State Layer>
↓
<Repository / Service Layer>
↓
<Data Source>
```

---

## 4. Directory Structure

```txt
<project-root>/
├─ docs/
├─ src/
│  ├─ features/
│  ├─ models/
│  ├─ services/
│  ├─ repositories/
│  └─ ui/
└─ tests/
```

---

## 5. Layer Responsibilities

| Layer | Responsibility | Must Not Do |
|---|---|---|
| UI | 表示とユーザー操作 | データ保存を直接行わない |
| State | 状態管理 | UI依存の処理を持たない |
| Repository | データ操作 | UIを知らない |
| Data Source | 保存・通信 | ビジネス判断をしない |

---

## 6. Dependency Rules

- 上位レイヤーは下位レイヤーに依存してよい
- 下位レイヤーは上位レイヤーに依存しない
- UIからデータソースを直接呼ばない
- 共通処理は重複させず、適切な場所に分離する

---

## 7. Package / Library Rules

- 新しいライブラリを勝手に追加しない
- 標準機能で実現できる場合は標準機能を優先する
- 追加が必要な場合は理由を記録する
- 大きな技術判断はADRに残す

---

## 8. Naming Rules

| Target | Rule | Example |
|---|---|---|
| File | <命名規則> | <例> |
| Class | <命名規則> | <例> |
| Function | <命名規則> | <例> |
| Variable | <命名規則> | <例> |

---

## 9. Error Handling Policy

- ユーザーに分かるエラー表示を行う
- 失敗してもアプリ全体を停止させない
- ログが必要な場合は責務を分ける
- エラー内容を握りつぶさない

---

## 10. Performance Policy

- MVPでは過剰最適化しない
- 明らかな非効率は避ける
- 大量データを扱う可能性がある箇所は拡張余地を残す

---

## 11. Security Policy

- 秘密情報をコードに直接書かない
- 個人情報を不要に保存しない
- 外部通信がある場合は認証・権限を考慮する

---

## 12. AI Instructions

AIは以下を守ること。

- このアーキテクチャに従って実装する
- ディレクトリ構成を勝手に変更しない
- 新しいライブラリを勝手に追加しない
- レイヤー責務を壊さない
- 技術構成変更が必要な場合はADRを作成する
