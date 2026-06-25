# AI Review Checklist Template

このテンプレートは、AIが実装や仕様変更をレビューする時の確認項目を定義するためのものです。

---

## Metadata

| Item | Value |
|---|---|
| Project Name | <プロジェクト名> |
| Review Target | <対象機能 / PR / ファイル> |
| Reviewer | <AI / 人間> |
| Date | YYYY-MM-DD |
| Status | Draft / Reviewed / Needs Fix |

---

## 1. Purpose

このレビューの目的を書く。

- 仕様との一致確認
- MVP範囲の確認
- 既存機能への影響確認
- テスト不足の確認

---

## 2. Required Documents

レビュー前に確認するドキュメント。

- README.md
- PROJECT_OVERVIEW.md
- MVP_SPEC.md
- FEATURE_SPEC.md
- UI_UX_SPEC.md
- DATA_SPEC.md
- ARCHITECTURE.md
- TEST_PLAN.md

---

## 3. Specification Check

- [ ] PROJECT_OVERVIEW の目的と矛盾していない
- [ ] MVP_SPEC の範囲を超えていない
- [ ] FEATURE_SPEC の要件を満たしている
- [ ] UI_UX_SPEC と矛盾していない
- [ ] DATA_SPEC と矛盾していない
- [ ] ARCHITECTURE の方針に従っている

---

## 4. Code Check

- [ ] 変更範囲が必要最小限である
- [ ] 命名が分かりやすい
- [ ] 重複コードが増えていない
- [ ] 既存機能を壊していない
- [ ] 不要なライブラリを追加していない
- [ ] 大規模リファクタリングを勝手にしていない

---

## 5. UI Check

- [ ] 仕様にない画面を追加していない
- [ ] 仕様にないボタンを追加していない
- [ ] 空状態を考慮している
- [ ] エラー状態を考慮している
- [ ] 操作後のフィードバックがある

---

## 6. Data Check

- [ ] DATA_SPEC にないフィールドを追加していない
- [ ] 型を勝手に変更していない
- [ ] 保存・更新・削除の挙動が明確である
- [ ] 既存データへの影響を考慮している

---

## 7. Test Check

- [ ] 確認方法が書かれている
- [ ] 正常系を確認している
- [ ] 異常系を確認している
- [ ] 既存機能の回帰確認をしている

---

## 8. Review Result

| Item | Result | Notes |
|---|---|---|
| Specification | OK / NG |  |
| Code | OK / NG |  |
| UI | OK / NG |  |
| Data | OK / NG |  |
| Test | OK / NG |  |

---

## 9. Required Fixes

- <修正が必要な点>
- <修正が必要な点>

---

## 10. AI Instructions

AIは以下を守ること。

- 推測でOK判定しない
- 未確認項目は未確認と明記する
- 仕様違反は必ず指摘する
- 修正案は優先度付きで出す
