# Library Standards

このドキュメントは、AI Development Library にテンプレートやドキュメントを追加・更新する時の品質基準を定義します。

---

## 1. Purpose

このライブラリの品質を保ち、テンプレート同士の重複や役割の曖昧さを防ぐための基準です。

---

## 2. Core Standards

すべてのテンプレートは以下を満たす必要があります。

- コピペして使える
- 目的が明確である
- 使う場面が分かる
- 他テンプレートと責務が重複しない
- AIが読んでも迷わない
- MVP開発で使える
- 将来拡張できる

---

## 3. Required Sections

原則として、テンプレートには以下を含めます。

- Title
- Purpose
- Metadata
- Main Content
- Related Documents
- AI Instructions

必要に応じて以下も含めます。

- Acceptance Criteria
- Checklist
- Examples
- Decision Rules

---

## 4. Naming Standard

テンプレートファイル名は以下の形式にします。

```txt
<NAME>_TEMPLATE.md
```

例：

```txt
MVP_SPEC_TEMPLATE.md
FEATURE_SPEC_TEMPLATE.md
AI_RULES_TEMPLATE.md
```

---

## 5. Responsibility Standard

1つのテンプレートに複数の責務を詰め込みすぎないようにします。

例：

- MVP範囲は `MVP_SPEC_TEMPLATE.md`
- 機能詳細は `FEATURE_SPEC_TEMPLATE.md`
- UIは `UI_UX_SPEC_TEMPLATE.md`
- データは `DATA_SPEC_TEMPLATE.md`
- AI作業ルールは `AI_RULES_TEMPLATE.md`

---

## 6. Update Standard

テンプレートを追加または変更した場合は、必要に応じて以下も更新します。

- `templates/TEMPLATE_INDEX.md`
- `templates/README.md`
- `examples/README.md`
- 関連する docs ファイル

---

## 7. AI Editing Standard

AIがこのリポジトリを編集する時は以下を守ります。

- 既存構成を確認してから追加する
- 重複テンプレートを作らない
- 役割が曖昧な場合は新規作成せず既存テンプレートを改善する
- 変更後に関連インデックスを確認する
