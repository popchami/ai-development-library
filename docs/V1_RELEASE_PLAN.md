# V1 Release Plan

This document defines the release plan for AI Development Library v1.0.

---

## 1. Purpose

v1.0 is the first practical release of AI Development Library.

The goal is to make this library usable for personal AI-assisted development projects.

---

## 2. v1.0 Goal

v1.0 should allow a user to start a new project by asking AI to:

```txt
Read START.md and select the required documents for this project.
```

AI should then be able to:

- understand the library purpose
- classify the project type
- select required templates
- generate an initial docs structure
- explain next actions

---

## 3. Release Scope

v1.0 includes:

- library philosophy
- library architecture
- project bootstrap guide
- project selection guide
- template selection guide
- AI workflow
- reusable templates
- prompt directory
- standards directory
- generators directory
- examples directory
- GitHub operation templates
- START.md

---

## 4. Required Checks

Before v1.0 release, confirm:

- [ ] `START.md` exists
- [ ] `README.md` explains the library purpose
- [ ] `docs/` explains library rules and workflow
- [ ] `templates/TEMPLATE_INDEX.md` lists available templates
- [ ] minimum MVP template set exists
- [ ] `.github/` contains basic operation templates
- [ ] `prompts/` exists
- [ ] `standards/` exists
- [ ] `generators/` exists
- [ ] `examples/` exists

---

## 5. Quality Checks

- [ ] No duplicate template responsibility
- [ ] No project-specific private information
- [ ] Naming is consistent
- [ ] AI reading order is clear
- [ ] New project bootstrap flow is clear
- [ ] Templates are reusable across projects
- [ ] Placeholder files are marked clearly

---

## 6. Known Gaps Before v1.0

These may remain open if documented:

- detailed examples are not complete
- prompt catalog is not complete
- doctor system is not implemented
- some files may need future expansion

---

## 7. Recommended Final Tasks

Before tagging v1.0:

1. Create `docs/V1_AUDIT.md`
2. Review all top-level README files
3. Check `templates/TEMPLATE_INDEX.md`
4. Add at least one example project
5. Expand placeholder files if needed
6. Decide version tag name

---

## 8. Release Criteria

v1.0 can be released when:

- a new project can be started using this library
- the minimum template set is complete
- AI can understand the reading order
- required directories have clear roles
- known gaps are documented

---

## 9. Post-Release Plan

After v1.0:

- test with a real project
- collect missing document patterns
- improve templates based on actual use
- add example projects
- consider adding doctor diagnostics

---

## 10. AI Instructions

AI should not treat v1.0 as perfect.

AI should treat v1.0 as the first practical baseline for real project testing.
