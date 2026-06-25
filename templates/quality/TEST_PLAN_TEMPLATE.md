# Test Plan Template

このテンプレートは、プロジェクトのテスト方針・確認手順・完了条件を定義するためのものです。

AIはこのドキュメントを、実装後の確認基準として扱います。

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

このドキュメントの目的は、実装が仕様通りに動作しているかを確認する基準を明確にすることです。

---

## 2. Test Scope

| Area | Included | Notes |
|---|---|---|
| MVP Features | Yes / No |  |
| UI Flow | Yes / No |  |
| Data Save / Load | Yes / No |  |
| Error Handling | Yes / No |  |
| Performance | Yes / No |  |
| Security | Yes / No |  |

---

## 3. Test Types

- Manual Test
- Unit Test
- Widget / UI Test
- Integration Test
- Regression Test

---

## 4. Manual Test Checklist

| No | Feature | Step | Expected Result | Status |
|---|---|---|---|---|
| 1 | <機能名> | <操作> | <期待結果> | Not Started |
| 2 | <機能名> | <操作> | <期待結果> | Not Started |

---

## 5. Feature Test Cases

## FEATURE-000: <Feature Name>

| Case | Expected Result |
|---|---|
| 正常系 | <期待結果> |
| 入力不足 | <期待結果> |
| 保存失敗 | <期待結果> |
| データなし | <期待結果> |

---

## 6. Regression Checklist

- 既存機能が壊れていない
- 既存データが読み込める
- 画面遷移が壊れていない
- 主要操作が最後まで完了できる

---

## 7. Done Criteria

- [ ] 主要機能の確認が完了している
- [ ] MVP範囲の確認が完了している
- [ ] エラーケースを確認している
- [ ] 既存機能が壊れていない
- [ ] 未確認項目が記録されている

---

## 8. AI Instructions

AIは以下を守ること。

- 実装後に確認方法を必ず提示する
- 仕様に対応したテストケースを作る
- 確認できていない項目を明記する
- テスト未実施なのに完了と判断しない
