# Project Bootstrap Guide

このドキュメントは、AI Development Library を使って新しいプロジェクトを開始する手順を定義します。

---

## 1. Purpose

新しいプロジェクト開始時に、必要なテンプレートを選び、対象リポジトリへ配置し、AIが作業を始められる状態を作ることが目的です。

---

## 2. Bootstrap Flow

```txt
Project Idea
↓
Project Type Selection
↓
Template Selection
↓
Copy Templates
↓
Customize Docs
↓
Start AI Development
```

---

## 3. Step 1: Define Project Idea

まず以下を1〜3文で整理します。

- 何を作るか
- 誰のために作るか
- MVPで何ができればよいか

---

## 4. Step 2: Select Project Type

`PROJECT_SELECTION_GUIDE.md` を使って分類します。

例：

- Mobile App
- Web Service
- Game
- AI Tool
- Backend API
- Documentation Project

複数に当てはまる場合は、主目的をPrimary Typeにします。

---

## 5. Step 3: Select Templates

`TEMPLATE_SELECTION_GUIDE.md` を使って、必要なテンプレートを選びます。

迷った場合は Minimum MVP Set を使います。

---

## 6. Step 4: Copy Templates

選んだテンプレートを、新しいプロジェクトの `docs/` 配下へコピーします。

コピー後はファイル名から `_TEMPLATE` を外します。

例：

```txt
PROJECT_OVERVIEW_TEMPLATE.md
↓
PROJECT_OVERVIEW.md
```

---

## 7. Step 5: Customize Docs

コピーしたテンプレート内の `<...>` を、プロジェクト内容に合わせて書き換えます。

最初に埋めるべきファイル：

1. START_HERE.md
2. CURRENT_SPEC_INDEX.md
3. PROJECT_STATE.md
4. PROJECT_OVERVIEW.md
5. MVP_SPEC.md
6. AI_RULES.md
7. HANDOFF.md
8. CHANGELOG.md

---

## 8. Step 6: Start AI Development

AIには以下のように依頼します。

```txt
このリポジトリの docs/START_HERE.md を読んでください。
次に CURRENT_SPEC_INDEX.md、PROJECT_STATE.md、HANDOFF.md、CHANGELOG.md を確認してください。
その後、PROJECT_OVERVIEW.md と MVP_SPEC.md に従って、次にやるべき作業を整理してください。
まだ実装はしないでください。
```

---

## 9. Completion Criteria

ブートストラップ完了条件。

- [ ] プロジェクト種類が決まっている
- [ ] 必要テンプレートが選ばれている
- [ ] docs配下に仕様書・状態管理ファイルが配置されている
- [ ] CURRENT_SPEC_INDEX が配置されている
- [ ] PROJECT_STATE が配置されている
- [ ] PROJECT_OVERVIEW が埋まっている
- [ ] MVP_SPEC が埋まっている
- [ ] AI_RULES が配置されている
- [ ] HANDOFF が作成されている
- [ ] CHANGELOG が作成されている

---

## 10. AI Instructions

AIは以下を守ること。

- テンプレートを過剰に追加しない
- プロジェクト種類を決めつけない
- `_TEMPLATE` を外して対象プロジェクト用ファイルにする
- 実装前に仕様書と状態管理ファイルを優先して整える
- PROJECT_STATE を CURRENT_STATUS の代わりとして使う
