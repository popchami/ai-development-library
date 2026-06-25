# START

This is the human entry point for ADeL: AI Development Library.

If you are an AI assistant, read `AI_START.md` first.

---

## 1. What is ADeL?

ADeL is a reusable framework for AI-assisted development.

It helps humans and AI:

- clarify a project idea
- avoid starting before the purpose is known
- select the right templates
- create useful project docs
- guide design, implementation, review, and handoff

---

## 2. Important Rule

ADeL starts with discovery, not document generation.

Before project-specific docs are created, the project purpose, target user, and MVP success condition must be known.

If these are unknown, AI must stop and ask questions.

---

## 3. Human Usage

When starting a new project, tell AI:

```txt
This project will use ADeL.
Read AI_START.md first.
Do not generate project documents yet.
Start with Project Discovery and ask me the required questions.
```

---

## 4. Correct Flow

```txt
New repository
↓
Minimal README initialization
↓
Tell AI to use ADeL
↓
AI reads AI_START.md
↓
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

## 5. Core Files

Humans can read these files to understand the library:

1. `README.md`
2. `AI_START.md`
3. `docs/PROJECT_DISCOVERY.md`
4. `docs/LIBRARY_PHILOSOPHY.md`
5. `docs/PROJECT_BOOTSTRAP_GUIDE.md`
6. `docs/PROJECT_SELECTION_GUIDE.md`
7. `docs/TEMPLATE_SELECTION_GUIDE.md`
8. `templates/TEMPLATE_INDEX.md`
9. `docs/AI_WORKFLOW.md`

---

## 6. Source of Truth

For this library:

- `docs/` defines philosophy, architecture, and operating rules.
- `templates/` contains reusable files for new projects.
- `examples/` contains concrete usage examples.
- `prompts/` contains reusable AI prompts.
- `standards/` defines quality and writing rules.
- `generators/` defines project generation workflows.
- `.github/` defines GitHub operation support.

---

## 7. Final Rule

The goal is not to create many documents.

The goal is to create the minimum useful documentation set that lets AI and humans build the project correctly.

Project Discovery must happen before document generation.
