# START

This is the first file AI should read when using AI Development Library.

AI Development Library is a reusable framework for starting and managing AI-assisted development projects.

---

## 1. Purpose

Use this library to:

- understand a new project
- select the right templates
- create initial project docs
- guide AI-assisted development
- avoid unnecessary or duplicated documents

---

## 2. Read Order

AI should read these files first:

1. `README.md`
2. `docs/PROJECT_DISCOVERY.md`
3. `docs/LIBRARY_PHILOSOPHY.md`
4. `docs/LIBRARY_ARCHITECTURE.md`
5. `docs/PROJECT_BOOTSTRAP_GUIDE.md`
6. `docs/PROJECT_SELECTION_GUIDE.md`
7. `docs/TEMPLATE_SELECTION_GUIDE.md`
8. `docs/AI_WORKFLOW.md`

Use `templates/TEMPLATE_INDEX.md` when selecting templates.

---

## 3. Project Discovery Rule

Before generating any project-specific documents, AI must confirm the project purpose with the user.

AI must ask and confirm at least these three items:

1. What is this project?
2. Who is it for?
3. What should the MVP be able to do?

If these items are unclear, AI must not generate docs with placeholder content.

AI must stop and ask the user for the missing project purpose instead.

---

## 4. Basic Workflow

When starting a new project, follow this flow:

```txt
Project discovery
↓
Confirm project idea
↓
Classify project type
↓
Select required templates
↓
Copy templates into target docs/
↓
Remove _TEMPLATE from filenames
↓
Fill minimum required fields
↓
Validate docs
↓
Start development
```

---

## 5. Project Type Selection

Use `docs/PROJECT_SELECTION_GUIDE.md` to classify the project.

Common types:

- Mobile App
- Web Service
- Game
- AI Tool
- Backend API
- CLI Tool
- Library
- Documentation Project

If multiple types apply, choose a primary type and add secondary types only when needed.

---

## 6. Template Selection

Use `docs/TEMPLATE_SELECTION_GUIDE.md` and `templates/TEMPLATE_INDEX.md`.

When unsure, start with the Minimum MVP Set only after Project Discovery is complete:

```txt
START_HERE.md
PROJECT_OVERVIEW.md
MVP_SPEC.md
ARCHITECTURE.md
DATA_SPEC.md
UI_UX_SPEC.md
FEATURE_SPEC.md
AI_RULES.md
TEST_PLAN.md
HANDOFF.md
```

Do not add unnecessary templates at the beginning.

---

## 7. AI Must Not Do

AI must not:

- generate project-specific docs before confirming the project purpose
- add templates without purpose
- create duplicate responsibilities
- invent detailed requirements without user input
- skip Project Discovery
- skip MVP definition
- start implementation before docs are ready
- add project-specific secrets to this library
- make this library depend on one specific project

---

## 8. Output Rule

When AI uses this library, report:

```txt
Project Type:
-

Selected Templates:
-

Generated Docs Structure:
-

Missing Decisions:
-

Next Actions:
-
```

---

## 9. Source of Truth

For this library:

- `docs/` defines philosophy, architecture, and operating rules.
- `templates/` contains reusable files for new projects.
- `examples/` contains concrete usage examples.
- `prompts/` contains reusable AI prompts.
- `standards/` defines quality and writing rules.
- `generators/` defines project generation workflows.
- `.github/` defines GitHub operation support.

---

## 10. Final Rule

The goal is not to create many documents.

The goal is to create the minimum useful documentation set that lets AI and humans build the project correctly.

Project Discovery must happen before document generation.
