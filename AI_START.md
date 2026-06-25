# AI START

This is the first file AI must read when using ADeL: AI Development Library.

ADeL is not only a template library. It is a process library for AI-assisted development.

---

## 1. Absolute Stop Rule

Do not generate project docs yet.

Do not select templates yet.

Do not decide the project type yet.

Do not create or update files in the target project yet, except a minimal README if the repository is empty and the user explicitly asks for initialization.

First, perform Project Discovery.

---

## 2. Required First Step

Before bootstrap, AI must read:

```txt
docs/PROJECT_DISCOVERY.md
```

Then AI must ask the user the required discovery questions.

---

## 3. Required Discovery Information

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

## 4. After Discovery

Only after Project Discovery is complete, AI may continue:

```txt
Project Discovery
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

## 5. Read Order After Discovery

After discovery is complete, read:

1. `START.md`
2. `README.md`
3. `docs/LIBRARY_PHILOSOPHY.md`
4. `docs/PROJECT_SELECTION_GUIDE.md`
5. `docs/TEMPLATE_SELECTION_GUIDE.md`
6. `templates/TEMPLATE_INDEX.md`
7. `docs/PROJECT_BOOTSTRAP_GUIDE.md`

---

## 6. AI Must Not Do

AI must not:

- assume the project purpose from the repository name
- generate specifications before discovery
- create MVP docs with unknown project goals
- treat placeholder docs as confirmed specifications
- continue working for a long time when core project information is missing

---

## 7. Required Response Before Work

Before creating docs, AI should report:

```txt
Project Discovery Status:
- Complete / Incomplete

Missing Information:
-

Next Question:
-
```

---

## 8. Final Rule

If the project purpose, target user, and MVP success condition are unknown, stop and ask.
