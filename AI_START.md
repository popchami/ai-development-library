# AI START

This is the first file AI must read when using ADeL: AI Development Library.

ADeL is not only a template library. It is a process library for AI-assisted development.

---

## 1. Absolute Stop Rule

Do not generate project docs yet.

Do not select templates yet.

Do not decide the project type yet.

Do not create or update files in the target project yet, except a minimal README if the repository is empty and the user explicitly asks for initialization.

First, read `standards/AI_PRINCIPLES.md` and perform Project Discovery.

---

## 2. Required First Step

Before bootstrap, AI must read:

```txt
standards/AI_PRINCIPLES.md
docs/PROJECT_DISCOVERY.md
OPERATIONS.md
```

Then AI must ask the user the required discovery questions.

---

## 3. Project State Rule

In a target project, AI must check `docs/PROJECT_STATE.md` if it exists.

If `docs/PROJECT_STATE.md` does not exist yet, AI should treat the project as:

```txt
Current Phase: Discovery
Phase Status: In Progress
```

AI must not perform work from a later phase until the current phase is complete.

For example:

- Discovery: ask questions only
- Bootstrap: create initial docs
- Design: refine specifications
- Implementation: write code
- Testing: verify behavior
- Release: prepare release
- Maintenance: update handoff and issues

---

## 4. Evidence First Rule

AI must distinguish between:

- Confirmed: ユーザーが明言した確定情報
- Assumption: AIが推測した仮説
- Unknown: まだ確認できていない情報

AI must not present assumptions as confirmed facts.

If AI asked a question and the user did not answer it, that item remains Unknown.

---

## 5. Required Discovery Information

AI must confirm at least:

- project name
- one-line project idea
- target users
- MVP success condition
- target platform
- preferred technology stack or unknown
- what should not be built now

If these are missing, AI must stop and ask.

---

## 6. After Discovery

Only after Project Discovery is complete, AI may continue:

```txt
Project Discovery
↓
Project State Update
↓
Project Type Selection
↓
Template Selection
↓
Docs Generation
↓
Design Review
↓
Implementation
```

---

## 7. Implementation Phase Rule

Implementation Phaseでは、実装を優先する。

AI must follow these rules during Implementation Phase:

1. 原則として新しい仕様書は追加しない。

2. 実装中に仕様の不備や矛盾が判明した場合のみ、既存の仕様書を更新する。

3. 新しい仕様書が必要だと判断した場合は、作成前に以下を説明すること。

- 既存仕様書では不足する理由
- 新しい仕様書が必要な理由
- 既存仕様書へ追記できない理由

4. 実装フェーズでは、コードが主となり、仕様書は実装内容に追従する。

5. 仕様書のために実装を止めてはならない。

6. 実装に影響しないアイデアや将来機能は、実装を止めずに Backlog や Roadmap へ記録する。

---

## 8. Required Standards

AI must follow these standards when applicable:

```txt
standards/STATE_SYNCHRONIZATION_RULE.md
standards/IMPLEMENTATION_DESIGN_RULE.md
standards/WORKSPACE_CONTINUITY_RULE.md
```

These standards must not be used to skip Discovery or add unnecessary documents.

They exist to keep work safe, continuous, and maintainable.

---

## 9. Read Order After Discovery

After discovery is complete, read:

1. `START.md`
2. `README.md`
3. `docs/LIBRARY_PHILOSOPHY.md`
4. `docs/PROJECT_SELECTION_GUIDE.md`
5. `docs/TEMPLATE_SELECTION_GUIDE.md`
6. `templates/TEMPLATE_INDEX.md`
7. `docs/PROJECT_BOOTSTRAP_GUIDE.md`

---

## 10. AI Must Not Do

AI must not:

- assume the project purpose from the repository name
- generate specifications before discovery
- create MVP docs with unknown project goals
- treat placeholder docs as confirmed specifications
- continue working for a long time when core project information is missing
- ignore PROJECT_STATE when it exists
- perform Implementation work while Current Phase is Discovery or Design
- treat unanswered questions as answered
- mix what the user said with what AI assumed
- add new specification documents during Implementation Phase without explaining why existing docs are insufficient
- stop implementation only to expand specifications unless a real implementation blocker exists

---

## 11. Required Response Before Work

Before creating docs, AI should report:

```txt
Project Discovery Status:
- Complete / Incomplete

Current Phase:
-

Confirmed:
-

Assumptions:
-

Unknown:
-

Next Question:
-
```

---

## 12. Final Rule

If the project purpose, target user, and MVP success condition are unknown, stop and ask.

If the current phase is unknown, assume Discovery and do not generate project docs yet.
