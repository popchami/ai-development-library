# Project Generator

This guide defines how AI should generate an initial project documentation structure from this library.

---

## 1. Purpose

The project generator helps AI create a starting `docs/` structure for a new project by selecting and adapting templates.

---

## 2. Input

The generator needs:

- project idea
- project type
- target platform
- main user
- MVP goal
- technology preference if known

---

## 3. Generation Flow

```txt
Project idea
↓
Classify project type
↓
Select templates
↓
Copy templates
↓
Remove _TEMPLATE from filenames
↓
Fill minimum required fields
↓
Create reading order
↓
Create next actions
```

---

## 4. Required Output

The generator should output:

- selected project type
- selected templates
- generated docs structure
- missing decisions
- first AI prompt
- next actions

---

## 5. Minimum Generated Docs

```txt
docs/START_HERE.md
docs/PROJECT_OVERVIEW.md
docs/MVP_SPEC.md
docs/AI_RULES.md
docs/HANDOFF.md
```

---

## 6. Rules

- Do not generate too many documents at first.
- Prefer Minimum MVP Set when unsure.
- Do not invent detailed requirements.
- Mark unknown items as TBD.
- Ask for decisions only when necessary.

---

## 7. AI Instructions

AI should generate a practical starting point, not a perfect final specification.
