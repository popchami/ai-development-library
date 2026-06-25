# Template Selection Guide

このドキュメントは、プロジェクト種類に応じて必要なテンプレートを選ぶためのガイドです。

---

## 1. Purpose

新しいプロジェクトを始める時に、必要な仕様書だけを選び、過剰なドキュメントを避けるための基準です。

---

## 2. Minimum MVP Set

迷った場合は、まず以下を選びます。

```txt
project/START_HERE_TEMPLATE.md
project/PROJECT_OVERVIEW_TEMPLATE.md
project/MVP_SPEC_TEMPLATE.md
design/ARCHITECTURE_TEMPLATE.md
design/DATA_SPEC_TEMPLATE.md
design/UI_UX_SPEC_TEMPLATE.md
features/FEATURE_SPEC_TEMPLATE.md
ai/AI_RULES_TEMPLATE.md
quality/TEST_PLAN_TEMPLATE.md
maintenance/HANDOFF_TEMPLATE.md
```

---

## 3. Mobile App Set

```txt
Minimum MVP Set
project/GLOSSARY_TEMPLATE.md
project/ROADMAP_TEMPLATE.md
ai/AI_PROMPTS_TEMPLATE.md
ai/AI_REVIEW_CHECKLIST_TEMPLATE.md
maintenance/KNOWN_ISSUES_TEMPLATE.md
release/RELEASE_PLAN_TEMPLATE.md
```

---

## 4. Game Set

```txt
Minimum MVP Set
project/GLOSSARY_TEMPLATE.md
project/ROADMAP_TEMPLATE.md
ai/AI_REVIEW_CHECKLIST_TEMPLATE.md
maintenance/KNOWN_ISSUES_TEMPLATE.md
```

ゲームでは、必要に応じて以下を追加します。

- バランス仕様
- ステージ仕様
- キャラクター仕様
- アセット仕様

---

## 5. Web Service Set

```txt
Minimum MVP Set
project/GLOSSARY_TEMPLATE.md
project/ROADMAP_TEMPLATE.md
ai/AI_PROMPTS_TEMPLATE.md
ai/AI_REVIEW_CHECKLIST_TEMPLATE.md
maintenance/KNOWN_ISSUES_TEMPLATE.md
release/RELEASE_PLAN_TEMPLATE.md
adr/ADR_TEMPLATE.md
```

Webサービスでは、必要に応じて以下を追加します。

- API仕様
- セキュリティ仕様
- プライバシー仕様
- デプロイ仕様
- 監視仕様

---

## 6. AI Tool Set

```txt
Minimum MVP Set
project/GLOSSARY_TEMPLATE.md
project/ROADMAP_TEMPLATE.md
ai/AI_PROMPTS_TEMPLATE.md
ai/AI_REVIEW_CHECKLIST_TEMPLATE.md
maintenance/KNOWN_ISSUES_TEMPLATE.md
adr/ADR_TEMPLATE.md
```

AIツールでは、必要に応じて以下を追加します。

- プロンプト仕様
- モデル仕様
- 入出力仕様
- 評価仕様

---

## 7. Backend API Set

```txt
project/START_HERE_TEMPLATE.md
project/PROJECT_OVERVIEW_TEMPLATE.md
project/MVP_SPEC_TEMPLATE.md
design/ARCHITECTURE_TEMPLATE.md
design/DATA_SPEC_TEMPLATE.md
features/FEATURE_SPEC_TEMPLATE.md
ai/AI_RULES_TEMPLATE.md
quality/TEST_PLAN_TEMPLATE.md
maintenance/HANDOFF_TEMPLATE.md
release/RELEASE_PLAN_TEMPLATE.md
adr/ADR_TEMPLATE.md
```

Backend APIでは、UI_UX_SPECは通常不要です。

---

## 8. Selection Rule

- UIがあるなら UI_UX_SPEC を入れる
- データ保存があるなら DATA_SPEC を入れる
- 外部通信があるなら API_SPEC を入れる
- 公開するなら RELEASE_PLAN を入れる
- 長期運用するなら HANDOFF と KNOWN_ISSUES を入れる
- 大きな技術判断があるなら ADR を入れる

---

## 9. AI Instructions

AIは以下を守ること。

- まずPROJECT_SELECTION_GUIDEで種類を判定する
- 次にこのガイドから必要テンプレートを選ぶ
- 不要なテンプレートを過剰に追加しない
- 判断に迷った場合はMinimum MVP Setを使う
