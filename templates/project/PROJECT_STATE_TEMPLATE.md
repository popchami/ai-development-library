# Project State Template

This template defines the current phase, implementation status, and next work of an AI-assisted development project.

AI must check project state before starting work.

---

## Metadata

| Item | Value |
|---|---|
| Project Name | <Project Name> |
| Status | Active |
| Updated | YYYY-MM-DD |
| Owner | <Owner> |

---

## 1. Current Phase

```txt
Discovery
```

Allowed phases:

```txt
Discovery
Bootstrap
Design
Implementation
Testing
Release
Maintenance
```

---

## 2. Phase Status

```txt
In Progress
```

Allowed status values:

```txt
Not Started
In Progress
Blocked
Ready for Next Phase
Done
```

---

## 3. Current Objective

<What should be done in the current phase?>

---

## 4. Current Implementation Status

This section describes only the current implementation state.

Do not write new specifications here.

### Implemented

- <implemented item>

### In Progress

- <in progress item>

### Not Started

- <not started item>

### Known Issues

- <known issue>

---

## 5. Next Task

<Next concrete task>

---

## 6. Blocked By

| Blocker | Required Action |
|---|---|
| <Missing information> | <Ask user / update docs / decide scope> |

If nothing is blocked:

```txt
None
```

---

## 7. Completed Phases

- [ ] Discovery
- [ ] Bootstrap
- [ ] Design
- [ ] Implementation
- [ ] Testing
- [ ] Release
- [ ] Maintenance

---

## 8. Next Phase

```txt
Bootstrap
```

---

## 9. Important Decisions

- <decision>

---

## 10. Open Questions

- <question>

---

## 11. Phase Rules

### Discovery

AI may only ask questions, summarize answers, and identify missing information.

AI must not generate confirmed project specs yet.

### Bootstrap

AI may select templates and create the initial docs structure.

### Design

AI may refine specifications, architecture, UI, data, and feature docs.

### Implementation

AI may write or change code according to approved specs.

During Implementation, AI should not add new specification documents by default.

If implementation changes the actual behavior, AI must update the relevant state and history files.

### Testing

AI may run or describe tests and fix issues found during verification.

### Release

AI may prepare release notes, checklist, and release steps.

### Maintenance

AI may update handoff, known issues, and long-term improvement docs.

---

## 12. AI Instructions

AI must read this file before doing project work.

AI must not perform work from a later phase until the current phase is complete.

If the current phase is Discovery, AI must not create implementation code.

If the current phase is blocked, AI must stop and ask for the required information.

This file replaces CURRENT_STATUS.md in ADeL projects.

Current implementation status must be managed here.
