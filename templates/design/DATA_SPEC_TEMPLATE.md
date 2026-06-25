# Data Specification Template

このテンプレートは、プロジェクトで扱うデータ構造・保存方法・バリデーションを定義するためのものです。

AIはこのドキュメントを、モデル・DB・Repository・API設計の基準として扱います。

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

このドキュメントの目的は、データ定義のズレを防ぎ、AIが勝手にフィールドや保存方式を変更しないようにすることです。

---

## 2. Storage Policy

| Item | Value |
|---|---|
| Storage Type | Local / Remote / Hybrid |
| Database | <DB名> |
| Backup | Yes / No |
| Sync | Yes / No |
| Offline Support | Yes / No |

---

## 3. Entities

| Data ID | Entity Name | Purpose | MVP |
|---|---|---|---|
| DATA-001 | <エンティティ名> | <目的> | Yes / No |
| DATA-002 | <エンティティ名> | <目的> | Yes / No |

---

## 4. Entity Detail

## DATA-001: <Entity Name>

### Purpose

<このデータの目的を書く>

### Fields

| Field | Type | Required | Default | Validation | Notes |
|---|---|---|---|---|---|
| id | string | Yes | auto | unique | 識別子 |
| <field> | <type> | Yes / No | <default> | <rule> | <note> |

---

## 5. Relationships

| From | To | Type | Notes |
|---|---|---|---|
| DATA-001 | DATA-002 | one-to-many / one-to-one / many-to-many | <補足> |

---

## 6. Validation Rules

| Entity | Field | Rule | Error Message |
|---|---|---|---|
| <Entity> | <Field> | <Rule> | <Message> |

---

## 7. Data Lifecycle

| Event | Description |
|---|---|
| Create | <作成時のルール> |
| Read | <取得時のルール> |
| Update | <更新時のルール> |
| Delete | <削除時のルール> |
| Backup | <バックアップ時のルール> |

---

## 8. Migration Policy

- データ構造を変更する場合は、このドキュメントを先に更新する
- 既存データへの影響を確認する
- 必要な場合はマイグレーション手順を作成する
- 破壊的変更は理由を記録する

---

## 9. AI Instructions

AIは以下を守ること。

- このドキュメントにないフィールドを勝手に追加しない
- 型を勝手に変更しない
- 保存方式を勝手に変更しない
- データ変更が必要な場合は、先にこのファイルを更新する
- 既存データに影響する場合は、マイグレーション方針を記録する
