# Project Overview Template

> このテンプレートは、新しいプロジェクトの目的・価値・対象範囲を定義するためのものです。
> AIはこのドキュメントを、プロジェクト全体の最上位方針として扱います。

---

## Metadata

| Item | Value |
|---|---|
| Project Name | <プロジェクト名> |
| Document Type | Project Overview |
| Status | Draft / Approved / Deprecated |
| Version | 0.1.0 |
| Created | YYYY-MM-DD |
| Updated | YYYY-MM-DD |
| Owner | <オーナー名> |

---

## 1. Project Summary

このプロジェクトを1〜3文で説明します。

```txt
<例：このプロジェクトは、ユーザーが〇〇を簡単に管理・記録・共有できるアプリです。>
```

---

## 2. Concept

プロジェクトの核となるコンセプトを書きます。

```txt
<例：貼って、飾って、コレクション。>
```

---

## 3. Vision

最終的にどのようなプロダクトにしたいかを書きます。

- <将来的な理想像>
- <ユーザーに提供したい価値>
- <長期的に目指す状態>

---

## 4. Problem

このプロジェクトが解決する問題を書きます。

- <ユーザーが困っていること>
- <既存サービスの不満>
- <手作業・非効率・面倒な点>

---

## 5. Solution

このプロジェクトが問題をどう解決するかを書きます。

- <主な解決方法>
- <提供する体験>
- <他の方法より優れている点>

---

## 6. Target Users

### Primary User

- <最も重要なユーザー>

### Secondary User

- <将来的に対象になるユーザー>

### Not Target

- <このプロジェクトでは対象にしないユーザー>

---

## 7. User Value

ユーザーがこのプロジェクトを使う理由を書きます。

- <価値1>
- <価値2>
- <価値3>

---

## 8. Product Goals

### MVP Goal

MVPで達成する最低限のゴール。

- <MVPゴール1>
- <MVPゴール2>

### Version 1 Goal

正式版で達成したいゴール。

- <V1ゴール1>
- <V1ゴール2>

### Future Goal

将来の拡張目標。

- <将来ゴール1>
- <将来ゴール2>

---

## 9. Out of Scope

このプロジェクトで今は作らないものを書きます。

- <今は作らない機能>
- <対象外のユーザー>
- <対象外のプラットフォーム>
- <対象外のビジネス要件>

---

## 10. Success Criteria

このプロジェクトが成功したと判断する条件を書きます。

### Product Success

- <ユーザーが主要機能を使える>
- <MVP機能が一通り完成している>

### Technical Success

- <クラッシュしない>
- <データが安全に保存される>
- <基本テストに通る>

### Business Success

- <公開できる>
- <ユーザーが継続利用する>
- <収益化の可能性がある>

---

## 11. Constraints

制約条件を書きます。

### Development Constraints

- <個人開発>
- <MVP優先>
- <低コスト>
- <短期間>

### Technical Constraints

- <使用技術>
- <対象OS>
- <外部サービスの有無>

### Business Constraints

- <予算>
- <料金>
- <公開範囲>

---

## 12. Priority Rules

判断に迷った場合の優先順位を書きます。

1. MVP完成を優先する
2. 仕様にない機能を増やさない
3. ユーザー体験を壊さない
4. 実装を複雑にしない
5. 将来拡張できる余地を残す

---

## 13. Related Documents

| Document | Role |
|---|---|
| MVP_SPEC.md | MVP範囲を定義する |
| FEATURE_SPEC.md | 機能ごとの詳細を定義する |
| UI_UX_SPEC.md | 画面と操作体験を定義する |
| DATA_SPEC.md | データ構造を定義する |
| ARCHITECTURE.md | 技術構成を定義する |
| AI_RULES.md | AI作業ルールを定義する |
| HANDOFF.md | 作業状況を引き継ぐ |

---

## 14. AI Usage

AIはこのドキュメントを以下の目的で利用します。

- プロジェクトの目的を理解する
- MVP外の提案を避ける
- UIや機能追加の判断基準にする
- 技術選定や設計判断の前提にする
- 他仕様書と矛盾した場合の最上位方針として参照する

---

## 15. AI Instructions

AIはこのプロジェクトで作業する時、以下を守ること。

- このドキュメントの目的から外れる機能を追加しない
- Out of Scope に書かれた内容を勝手に実装しない
- MVP Goal を最優先する
- 判断に迷った場合は Priority Rules に従う
- 仕様変更が必要な場合は、先に関連ドキュメントを更新する
