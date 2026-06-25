# Project Discovery

This document defines the required discovery step before generating project documents with AI Development Library.

---

## 1. Purpose

Before AI creates any project-specific documents, AI must confirm the basic project idea with the user.

The purpose is to prevent AI from generating meaningless or incorrect documents before understanding what the project is.

---

## 2. Required Questions

AI must ask and confirm at least these three items before selecting templates or generating docs:

1. What is this project?
2. Who is it for?
3. What should the MVP be able to do?

---

## 3. Optional Questions

AI may also ask these questions when needed:

- What platform is the project for?
- Is there a UI?
- Does it need data storage?
- Does it need external communication?
- Is AI the main feature or only a helper?
- Is this for personal use or public release?

---

## 4. Discovery Output

After asking the user, AI should summarize the result in this format:

```txt
Project Idea:
-

Target User:
-

MVP Goal:
-

Likely Project Type:
-

Unclear Points:
-
```

---

## 5. Generation Rule

AI must not generate project-specific docs until the required discovery questions are answered.

If the project purpose is unclear, AI should stop and ask the user for the project purpose instead of creating documents with placeholder content.

---

## 6. AI Instructions

AI must follow this order when starting a new project:

1. Read `START.md`
2. Read `docs/PROJECT_DISCOVERY.md`
3. Ask the required discovery questions
4. Summarize the discovered project idea
5. Classify the project type
6. Select templates
7. Generate the minimum useful docs

AI must not skip Project Discovery.
