# Start Here Template

このテンプレートは、AI・開発者・未来の自分が、プロジェクトを正しく理解して作業を始めるための入口です。

AIで作業する場合は、必ずこのファイルから読み始めます。

---

## 1. Project Rule

このプロジェクトでは、仕様書を正とします。

仕様書とコードが矛盾している場合は、以下の順番で判断します。

1. PROJECT_OVERVIEW.md
2. MVP_SPEC.md
3. GLOSSARY.md
4. ARCHITECTURE.md
5. DATA_SPEC.md
6. UI_UX_SPEC.md
7. FEATURE_SPEC.md
8. HANDOFF.md
9. 実装コード

---

## 2. Required Reading Order

AIが作業する前に読む順番。

1. README.md
2. docs/00_START_HERE.md
3. docs/PROJECT_OVERVIEW.md
4. docs/MVP_SPEC.md
5. docs/GLOSSARY.md
6. docs/ARCHITECTURE.md
7. docs/DATA_SPEC.md
8. docs/UI_UX_SPEC.md
9. docs/AI_RULES.md
10. docs/HANDOFF.md

---

## 3. AI Must Not Do

AIは以下を勝手に行ってはいけません。

- MVP外の機能を追加しない
- 新しい画面を追加しない
- 新しいライブラリを追加しない
- データ構造を変更しない
- 命名規則を変更しない
- UIデザインを独自判断で変更しない
- 指示にない大規模リファクタリングをしない
- 既存機能を壊す変更をしない

---

## 4. Change Rule

仕様変更が必要な場合は、先に関連ドキュメントを更新します。

| Change | Update Document |
|---|---|
| 機能変更 | FEATURE_SPEC.md |
| MVP範囲変更 | MVP_SPEC.md |
| データ変更 | DATA_SPEC.md |
| UI変更 | UI_UX_SPEC.md |
| 技術構成変更 | ARCHITECTURE.md / ADR |

---

## 5. Definition of Done

作業完了条件。

- 仕様に一致している
- MVP範囲を超えていない
- 既存機能を壊していない
- エラー状態を考慮している
- テストまたは確認手順がある
- HANDOFF.md に作業状況を残している

---

## 6. AI Output Rule

AIが作業結果を報告する時は、以下を含めます。

- 実施内容
- 変更ファイル
- 仕様との対応
- 確認方法
- 未完了事項
- 次にやること
