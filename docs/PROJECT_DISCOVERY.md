# Project Discovery

This document defines the required discovery step before using ADeL to generate project documentation.

Project Discovery is mandatory.

---

## 1. Purpose

The purpose of Project Discovery is to prevent AI from generating unnecessary or incorrect documents before understanding the project.

AI must ask questions before selecting templates or creating project specifications.

---

## 2. When to Use

Use Project Discovery when:

- starting a new repository
- bootstrapping a new project
- the project purpose is unclear
- only the repository name is known
- README initialization has just started
- an AI has already started but the project goal is still unknown

---

## 3. Required Questions

AI must ask the user:

1. What is the project name?
2. In one sentence, what are you building?
3. Who will use it?
4. What must the MVP be able to do?
5. What platform is targeted?
6. What technology stack should be used, if known?
7. What should not be built in the first version?

---

## 4. Optional Questions

Ask only if useful:

- Is this for personal use, public release, or business?
- Should it work offline?
- Is login required?
- Is data backup required?
- Is monetization planned?
- Are there design preferences?
- Are there similar apps or references?

---

## 5. Completion Criteria

Project Discovery is complete when AI can answer:

- What is this project?
- Who is it for?
- What is the MVP?
- What is out of scope?
- What platform is targeted?
- Which project type is likely?

If any of these are unknown, discovery is incomplete.

---

## 6. Stop Conditions

AI must stop if any of these are missing:

- project purpose
- target user
- MVP success condition

AI may not continue to Project Type Selection until these are known.

AI may not create or update these files as confirmed project specs until discovery is complete:

- PROJECT_OVERVIEW.md
- MVP_SPEC.md
- FEATURE_SPEC.md
- DATA_SPEC.md
- UI_UX_SPEC.md
- ARCHITECTURE.md
- TEST_PLAN.md

---

## 7. Allowed Before Discovery

Before discovery is complete, AI may only:

- ask discovery questions
- read existing files
- create a minimal README if explicitly requested
- report missing information

AI must not spend a long time generating placeholder specifications.

---

## 8. Output Format

After asking and receiving answers, AI should summarize:

```txt
Project Name:
-

Project Idea:
-

Target Users:
-

MVP Success Condition:
-

Target Platform:
-

Technology Stack:
-

Out of Scope:
-

Discovery Status:
Complete / Incomplete
```

---

## 9. AI Instructions

AI must not infer project purpose from repository name alone.

AI must not create PROJECT_OVERVIEW, MVP_SPEC, FEATURE_SPEC, DATA_SPEC, or UI_UX_SPEC before discovery is complete.

AI should ask concise questions and wait for answers.

If core information is missing, stopping is correct. Continuing with placeholder work is incorrect.
