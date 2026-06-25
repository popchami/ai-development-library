# Generators

This directory stores rules and guides for generating project documentation from this library.

## Purpose

Generators define how AI should create an initial `docs/` structure for a new project by selecting templates, copying them, and customizing them.

## Planned Categories

```txt
generators/
├─ project-bootstrap/
├─ template-selection/
├─ docs-generation/
├─ prompt-generation/
└─ validation/
```

## Rules

- Generators should describe repeatable workflows.
- They should not depend on one specific project.
- They should use templates from `templates/`.
- They should reference `docs/PROJECT_BOOTSTRAP_GUIDE.md` when possible.
