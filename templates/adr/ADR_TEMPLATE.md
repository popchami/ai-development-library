# ADR Template

ADR は Architecture Decision Record の略です。

このテンプレートは、重要な技術判断・設計判断を記録するためのものです。

---

## Metadata

| Item | Value |
|---|---|
| ADR ID | ADR-000 |
| Title | <判断タイトル> |
| Status | Proposed / Accepted / Deprecated / Superseded |
| Created | YYYY-MM-DD |
| Updated | YYYY-MM-DD |
| Decision Maker | <名前> |

---

## 1. Context

この判断が必要になった背景を書く。

- <背景1>
- <背景2>
- <制約>

---

## 2. Problem

解決したい問題を書く。

<問題の説明>

---

## 3. Options

検討した選択肢を書く。

| Option | Description | Pros | Cons |
|---|---|---|---|
| Option A | <説明> | <利点> | <欠点> |
| Option B | <説明> | <利点> | <欠点> |

---

## 4. Decision

採用した判断を書く。

```txt
<採用した選択肢>
```

---

## 5. Reason

なぜその判断にしたのかを書く。

- <理由1>
- <理由2>
- <理由3>

---

## 6. Consequences

この判断による影響を書く。

### Positive

- <良い影響>

### Negative

- <悪い影響・注意点>

### Future Consideration

- <将来見直す可能性>

---

## 7. Related Documents

| Document | Relation |
|---|---|
| ARCHITECTURE.md | 技術構成への影響 |
| DATA_SPEC.md | データ設計への影響 |
| FEATURE_SPEC.md | 機能への影響 |

---

## 8. AI Instructions

AIは以下を守ること。

- 大きな技術変更を行う前にADRを確認する
- 既存ADRに反する変更を勝手に行わない
- 判断を変更する場合は、既存ADRを書き換えず新しいADRを作成する
- 採用理由と影響を明記する
