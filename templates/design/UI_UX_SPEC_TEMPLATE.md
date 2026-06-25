# UI/UX Specification Template

このテンプレートは、プロジェクトの画面・操作体験・表示ルールを定義するためのものです。

AIはこのドキュメントを、UI実装時の基準として扱います。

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

このドキュメントの目的は、AIが勝手に画面・レイアウト・文言・操作体験を変更しないようにすることです。

---

## 2. Design Concept

| Item | Value |
|---|---|
| Design Theme | <例：シンプル / 高級感 / ポップ / レトロ> |
| Main Color | <色> |
| Accent Color | <色> |
| Font | <フォント> |
| Mood | <印象> |

---

## 3. Screen List

| Screen ID | Screen Name | Purpose | MVP |
|---|---|---|---|
| SCREEN-001 | <画面名> | <目的> | Yes / No |
| SCREEN-002 | <画面名> | <目的> | Yes / No |

---

## 4. Navigation

```txt
<Screen A>
↓
<Screen B>
↓
<Screen C>
```

---

## 5. Screen Detail

## SCREEN-001: <Screen Name>

### Purpose

<この画面の目的を書く>

### Main Elements

- <要素1>
- <要素2>
- <要素3>

### Primary Action

- <最も重要な操作>

### Secondary Actions

- <補助操作>

### Empty State

<データがない場合の表示>

### Error State

<エラー時の表示>

---

## 6. Component Rules

| Component ID | Name | Purpose | Used In |
|---|---|---|---|
| COMPONENT-001 | <部品名> | <目的> | SCREEN-001 |

---

## 7. Text and Labels

| Location | Label | Meaning |
|---|---|---|
| <画面> | <表示文言> | <意味> |

---

## 8. Interaction Rules

- ボタン連打時の挙動を書く
- 入力中の挙動を書く
- 保存成功時の挙動を書く
- 保存失敗時の挙動を書く
- 戻る操作の挙動を書く

---

## 9. Accessibility

- 文字サイズを極端に小さくしない
- タップ領域を十分に確保する
- 色だけで状態を判断させない
- 重要な操作には確認を入れる

---

## 10. AI Instructions

AIは以下を守ること。

- このドキュメントにない画面を勝手に追加しない
- 色・フォント・レイアウトを勝手に変更しない
- 仕様にないボタンや導線を追加しない
- UI変更が必要な場合は、このファイルを先に更新する
- MVP外の画面や演出を実装しない
