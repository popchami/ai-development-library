# Template Index

このファイルは、AI Development Library に含まれるテンプレートの一覧です。

新しいプロジェクトを始める時は、この一覧から必要なテンプレートだけを選んでコピーします。

---

## 1. Project Templates

| Template | Purpose | Priority | Use When |
|---|---|---|---|
| `project/START_HERE_TEMPLATE.md` | AIが最初に読む入口 | Required | すべてのプロジェクト |
| `project/PROJECT_OVERVIEW_TEMPLATE.md` | プロジェクトの目的・価値・対象範囲 | Required | すべてのプロジェクト |
| `project/MVP_SPEC_TEMPLATE.md` | MVPで作る範囲・作らない範囲 | Required | MVP開発 |
| `project/CURRENT_SPEC_INDEX_TEMPLATE.md` | 最新仕様の入口 | Required | すべてのプロジェクト |
| `project/PROJECT_STATE_TEMPLATE.md` | 現在フェーズ・実装状況・次タスク | Required | すべてのプロジェクト |
| `project/CHANGELOG_TEMPLATE.md` | 変更履歴 | Required | すべてのプロジェクト |
| `project/GLOSSARY_TEMPLATE.md` | 用語統一 | Recommended | 独自用語がある場合 |
| `project/ROADMAP_TEMPLATE.md` | 将来機能・優先順位 | Recommended | MVP後も育てる場合 |

---

## 2. Design Templates

| Template | Purpose | Priority | Use When |
|---|---|---|---|
| `design/ARCHITECTURE_TEMPLATE.md` | 技術構成・設計方針 | Required | すべての開発プロジェクト |
| `design/DATA_SPEC_TEMPLATE.md` | データ構造・保存方法 | Required | データを扱う場合 |
| `design/UI_UX_SPEC_TEMPLATE.md` | 画面・操作体験・表示ルール | Required | UIがある場合 |

---

## 3. Feature Templates

| Template | Purpose | Priority | Use When |
|---|---|---|---|
| `features/FEATURE_SPEC_TEMPLATE.md` | 1機能ごとの詳細仕様 | Required | 機能を実装する場合 |

---

## 4. AI Templates

| Template | Purpose | Priority | Use When |
|---|---|---|---|
| `ai/AI_RULES_TEMPLATE.md` | AI作業ルール | Required | AIと共同開発する場合 |
| `ai/AI_PROMPTS_TEMPLATE.md` | AIへの依頼文テンプレート | Recommended | ChatGPT/Claude/Codexへ依頼する場合 |
| `ai/AI_REVIEW_CHECKLIST_TEMPLATE.md` | AIレビュー基準 | Recommended | 実装レビューを行う場合 |

---

## 5. Quality Templates

| Template | Purpose | Priority | Use When |
|---|---|---|---|
| `quality/TEST_PLAN_TEMPLATE.md` | テスト方針・確認手順 | Required | MVP完成確認を行う場合 |

---

## 6. Release Templates

| Template | Purpose | Priority | Use When |
|---|---|---|---|
| `release/RELEASE_PLAN_TEMPLATE.md` | リリース準備・公開手順 | Recommended | 公開・配布する場合 |

---

## 7. Maintenance Templates

| Template | Purpose | Priority | Use When |
|---|---|---|---|
| `maintenance/HANDOFF_TEMPLATE.md` | 作業状況の引き継ぎ | Required | AI作業を継続する場合 |
| `maintenance/KNOWN_ISSUES_TEMPLATE.md` | 既知の問題管理 | Recommended | バグや制限がある場合 |

---

## 8. ADR Templates

| Template | Purpose | Priority | Use When |
|---|---|---|---|
| `adr/ADR_TEMPLATE.md` | 重要な設計判断の記録 | Recommended | 技術選定・設計変更がある場合 |

---

## Recommended Sets

### Minimum MVP Set

```txt
project/START_HERE_TEMPLATE.md
project/PROJECT_OVERVIEW_TEMPLATE.md
project/MVP_SPEC_TEMPLATE.md
project/CURRENT_SPEC_INDEX_TEMPLATE.md
project/PROJECT_STATE_TEMPLATE.md
project/CHANGELOG_TEMPLATE.md
design/ARCHITECTURE_TEMPLATE.md
design/DATA_SPEC_TEMPLATE.md
design/UI_UX_SPEC_TEMPLATE.md
features/FEATURE_SPEC_TEMPLATE.md
ai/AI_RULES_TEMPLATE.md
quality/TEST_PLAN_TEMPLATE.md
maintenance/HANDOFF_TEMPLATE.md
```

### Personal Development Set

```txt
Minimum MVP Set
project/GLOSSARY_TEMPLATE.md
project/ROADMAP_TEMPLATE.md
ai/AI_PROMPTS_TEMPLATE.md
ai/AI_REVIEW_CHECKLIST_TEMPLATE.md
maintenance/KNOWN_ISSUES_TEMPLATE.md
adr/ADR_TEMPLATE.md
```

### Release Set

```txt
Personal Development Set
release/RELEASE_PLAN_TEMPLATE.md
```

## Selection Rule

迷った場合は、Minimum MVP Set から始めます。

必要になったテンプレートだけを後から追加します。
