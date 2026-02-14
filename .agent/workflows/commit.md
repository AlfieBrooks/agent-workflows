---
description: Analyzes staged diffs to generate a mission-aligned semantic commit (Conventional Commits) that accurately summarizes intent and logic changes.
---

# /commit - Semantic Commit Generation

$ARGUMENTS

---

## Purpose

This command automates the creation of strictly formatted, high-quality semantic commit messages based on staged changes.

---

## Behavior

When `/commit` is triggered:

1.  **Analyze Staged Diffs**
    -   Examine the changes staged for commit (`git diff --staged`).
    -   Identify the scope and nature of changes (feat, fix, refactor, docs, etc.).
    -   Extract key modifications and their intent.

2.  **Generate Semantic Message**
    -   Construct a commit message following the Conventional Commits specification.
    -   Format: `<type>(<scope>): <subject>`
    -   Ensure the subject is concise and imperative (e.g., "add user authentication" not "added user authentication").
    -   Include a detailed body if necessary, explaining the "why" and "how".
    -   Reference relevant issue IDs or ticket numbers (e.g., "Closes #123").

3.  **Review & Confirm**
    -   Present the generated message to the user for final approval or editing.
    -   (Optional) Execute the commit if approved.

---

## Output Format

```
feat(auth): add google oauth provider

- Implement GoogleStrategy in auth.service
- Add callback route handler
- Update user schema to support social login

Closes #42
```

---

## Examples

```
/commit
```
