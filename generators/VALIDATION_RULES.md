# Validation Rules

This document defines checks for generated project documentation.

---

## 1. Purpose

Validation ensures that generated docs are usable before implementation starts.

---

## 2. Required File Check

For MVP projects, confirm these files exist:

- START_HERE.md
- PROJECT_OVERVIEW.md
- MVP_SPEC.md
- AI_RULES.md
- HANDOFF.md

---

## 3. Content Check

Each generated document should have:

- title
- purpose
- project-specific values or TBD
- AI instructions when relevant
- no unresolved template filename references

---

## 4. Scope Check

Confirm:

- MVP scope is clear
- out-of-scope items are listed
- required features are listed
- required screens are listed if UI exists
- required data is listed if storage exists

---

## 5. Consistency Check

Confirm:

- terms are consistent
- feature IDs are consistent
- screen IDs are consistent
- data IDs are consistent
- related documents do not conflict

---

## 6. AI Readiness Check

Before implementation, AI should be able to answer:

- What is this project?
- What is the MVP?
- What should not be built?
- What files should be read first?
- What is the next action?

---

## 7. AI Instructions

AI should not start implementation until required docs pass basic validation.
