# Feature Specification Template

このテンプレートは、1機能ごとの仕様を定義するためのものです。

AIはこのドキュメントを、機能実装・レビュー・テストの基準として扱います。

---

## Metadata

| Item | Value |
|---|---|
| Feature ID | FEATURE-000 |
| Feature Name | <機能名> |
| Status | Draft |
| Priority | High / Medium / Low |
| MVP | Yes / No |
| Created | YYYY-MM-DD |
| Updated | YYYY-MM-DD |

---

## 1. Purpose

<この機能の目的を書く>

---

## 2. Scope

この機能で実装する範囲。

- <実装すること>
- <実装すること>
- <実装すること>

---

## 3. Out of Scope

この機能では実装しない範囲。

- <実装しないこと>
- <実装しないこと>

---

## 4. User Story

```txt
ユーザーとして、
<やりたいこと>したい。
なぜなら、<理由>だから。
```

---

## 5. Related IDs

| Type | ID |
|---|---|
| Screen | SCREEN-000 |
| Data | DATA-000 |
| API | API-000 |
| Component | COMPONENT-000 |
| Issue | # |
| PR | # |

---

## 6. Functional Requirements

- <要件1>
- <要件2>
- <要件3>

---

## 7. Input

| Field | Type | Required | Validation | Note |
|---|---|---|---|---|
| <field> | <type> | Yes / No | <rule> | <note> |

---

## 8. Output

| Output | Description |
|---|---|
| <出力> | <説明> |

---

## 9. UI Flow

```txt
<画面A>
↓
<操作>
↓
<画面B>
↓
<結果表示>
```

---

## 10. Data Changes

| Entity | Field | Change |
|---|---|---|
| <Entity> | <Field> | <変更内容> |

データ変更がある場合は、必ず `DATA_SPEC.md` を更新する。

---

## 11. Business Rules

- <この機能固有のルール>
- <この機能固有のルール>

---

## 12. Error Handling

| Error | Cause | Message | Recovery |
|---|---|---|---|
| <エラー> | <原因> | <表示文言> | <復旧方法> |

---

## 13. Edge Cases

- 入力が空の場合
- データが存在しない場合
- 保存失敗
- 通信失敗
- 連続操作
- 権限不足

---

## 14. Acceptance Criteria

- [ ] 仕様通りに動作する
- [ ] MVP範囲を超えていない
- [ ] 入力チェックがある
- [ ] エラー時の表示がある
- [ ] データが正しく保存・取得される
- [ ] UI仕様に従っている
- [ ] 既存機能を壊していない
- [ ] テストまたは確認手順がある

---

## 15. Test Cases

| No | Case | Expected |
|---|---|---|
| 1 | 正常入力 | 成功する |
| 2 | 必須項目なし | エラーになる |
| 3 | 保存失敗 | エラー表示される |

---

## 16. Related Documents

| Document | Purpose |
|---|---|
| PROJECT_OVERVIEW.md | プロジェクト全体方針 |
| MVP_SPEC.md | MVP対象か確認 |
| DATA_SPEC.md | 使用するデータ |
| UI_UX_SPEC.md | 画面仕様 |
| ARCHITECTURE.md | 実装方針 |
| TEST_PLAN.md | テスト方針 |

---

## 17. AI Instructions

AIは以下を守ること。

- 実装前に関連ドキュメントを確認する
- Scope にない機能を勝手に追加しない
- Out of Scope を実装しない
- UI仕様とデータ仕様を勝手に変更しない
- 新しいライブラリを勝手に追加しない
- 作業後は変更内容・確認方法・未完了事項を報告する
