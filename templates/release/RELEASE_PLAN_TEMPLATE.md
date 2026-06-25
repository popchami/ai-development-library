# Release Plan Template

このテンプレートは、MVPまたは正式版を公開するための手順・条件・確認項目を定義するためのものです。

AIはこのドキュメントを、リリース準備と公開前確認の基準として扱います。

---

## Metadata

| Item | Value |
|---|---|
| Project Name | <プロジェクト名> |
| Release Version | v0.1.0 |
| Release Type | MVP / Beta / Stable |
| Status | Draft |
| Created | YYYY-MM-DD |
| Updated | YYYY-MM-DD |

---

## 1. Release Purpose

<このリリースの目的を書く>

---

## 2. Release Scope

今回のリリースに含める内容。

- <機能1>
- <機能2>
- <修正1>

---

## 3. Not Included

今回のリリースに含めない内容。

- <含めないもの>
- <次回以降に回すもの>

---

## 4. Pre-Release Checklist

- [ ] MVP_SPEC の完了条件を満たしている
- [ ] TEST_PLAN の確認が完了している
- [ ] 重大な既知バグがない
- [ ] CHANGELOG を更新している
- [ ] バージョン番号を更新している
- [ ] README の説明が古くない
- [ ] HANDOFF に現在状態を記録している

---

## 5. Release Steps

1. 実装状態を確認する
2. テスト結果を確認する
3. 既知の問題を整理する
4. バージョン番号を決める
5. CHANGELOG を更新する
6. 公開作業を行う
7. リリース後確認を行う

---

## 6. Post-Release Checklist

- [ ] 公開後に起動確認した
- [ ] 主要機能を確認した
- [ ] 重大な不具合がないか確認した
- [ ] 次回対応項目を整理した

---

## 7. Rollback Plan

問題が起きた場合の対応を書く。

- <公開停止>
- <前バージョンへ戻す>
- <修正版を出す>
- <ユーザーへ案内する>

---

## 8. AI Instructions

AIは以下を守ること。

- 未確認項目を完了扱いにしない
- リリース対象外の機能を含めない
- 既知の問題を隠さない
- リリース後の次アクションを明記する
