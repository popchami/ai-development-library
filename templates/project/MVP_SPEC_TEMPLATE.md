# MVP Specification Template

このテンプレートは、MVPで作る範囲と作らない範囲を明確にするためのものです。

AIはこのドキュメントを、初期開発の実装範囲として扱います。

---

## Metadata

| Item | Value |
|---|---|
| Project Name | <プロジェクト名> |
| Document Type | MVP Specification |
| Status | Draft / Approved / Deprecated |
| Version | 0.1.0 |
| Created | YYYY-MM-DD |
| Updated | YYYY-MM-DD |
| Owner | <オーナー名> |

---

## 1. MVP Purpose

<このMVPで達成したい目的を書く>

---

## 2. MVP Goals

MVP完成時に達成しているべきことを書く。

- <ゴール1>
- <ゴール2>
- <ゴール3>

---

## 3. MVP Principles

- 最小機能で完成させる
- 将来機能を先に作らない
- 便利機能より主要体験を優先する
- 複雑にしすぎない
- 後で壊れやすい構成にはしない

---

## 4. Target Platforms

| Platform | MVP Target | Notes |
|---|---|---|
| iOS | Yes / No |  |
| Android | Yes / No |  |
| Web | Yes / No |  |
| Desktop | Yes / No |  |
| Other | Yes / No |  |

---

## 5. MVP Screens

| Screen ID | Screen Name | Purpose | MVP |
|---|---|---|---|
| SCREEN-001 | <画面名> | <目的> | Yes |
| SCREEN-002 | <画面名> | <目的> | Yes |

---

## 6. MVP Features

| Feature ID | Feature Name | Purpose | Priority | Related Screen |
|---|---|---|---|---|
| FEATURE-001 | <機能名> | <目的> | High | SCREEN-001 |
| FEATURE-002 | <機能名> | <目的> | High | SCREEN-002 |

---

## 7. Required Data

| Data ID | Entity | Purpose | Required |
|---|---|---|---|
| DATA-001 | <データ名> | <目的> | Yes |

詳細は `DATA_SPEC.md` に書きます。

---

## 8. Not Included in MVP

| Item | Reason | Future Candidate |
|---|---|---|
| <機能名> | <理由> | Yes / No |
| <機能名> | <理由> | Yes / No |

---

## 9. MVP User Flow

```txt
<開始画面>
↓
<操作>
↓
<入力>
↓
<保存・処理>
↓
<結果確認>
```

---

## 10. Acceptance Criteria

- [ ] MVP対象画面がすべて存在する
- [ ] MVP対象機能がすべて動作する
- [ ] 必要なデータが保存・取得できる
- [ ] 主要ユーザーフローが最後まで完了できる
- [ ] MVP外の機能を実装していない
- [ ] 重大なクラッシュがない
- [ ] 基本的なエラー表示がある
- [ ] 手動確認手順がある
- [ ] 引き継ぎ情報が `HANDOFF.md` に残っている

---

## 11. Manual Test Checklist

| No | Test | Expected Result |
|---|---|---|
| 1 | <操作> | <期待結果> |
| 2 | <操作> | <期待結果> |
| 3 | <操作> | <期待結果> |

---

## 12. Related Documents

| Document | Role |
|---|---|
| PROJECT_OVERVIEW.md | プロジェクト全体方針 |
| FEATURE_SPEC.md | 機能詳細 |
| UI_UX_SPEC.md | 画面仕様 |
| DATA_SPEC.md | データ仕様 |
| TEST_PLAN.md | テスト方針 |
| RELEASE_PLAN.md | リリース手順 |
| HANDOFF.md | 作業状況の引き継ぎ |

---

## 13. AI Instructions

AIはMVP開発時、以下を守ること。

- MVP Features にない機能を勝手に実装しない
- Not Included in MVP にあるものを実装しない
- MVP Screens にない画面を勝手に追加しない
- Required Data にないデータ項目を勝手に追加しない
- 思いついた改善は実装せず、将来候補として記録する
- 作業後は Acceptance Criteria と Manual Test Checklist を確認する
