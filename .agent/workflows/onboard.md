---
description: Initializes mission context by recursively scanning the repository structure, indexing local dependencies, and aligning current state with GEMINI.md global standards.
---

# /onboard - Mission Context Initialization

$ARGUMENTS

---

## Purpose

This command initializes the agent's context for the current mission by scanning the environment and aligning with global standards.

---

## Behavior

When `/onboard` is triggered:

1.  **Scan Repository Structure**
    -   Use `list_dir` to map the root directory and key subdirectories (src, docs, .agent).
    -   Identify the project type (Next.js, Python, etc.) based on file indicators (package.json, requirements.txt).

2.  **Index Local Dependencies**
    -   Read `package.json` (or equivalent) to understand available libraries and tools.
    -   Check for a `CODEBASE.md` or similar documentation to understand key architectural patterns.

3.  **Align with Global Standards**
    -   Read `GEMINI.md` (if it exists) or the project's primary rule file.
    -   Internalize the project's coding standards, style guides, and agent protocols.
    -   Verify that the agent's current operating mode matches the required standards.

4.  **Report Readiness**
    -   Output a summary of the project structure, key dependencies, and active rules.
    -   Confirm readiness to accept tasks.

---

## Output Format

```markdown
## 🚀 Mission Onboarding Complete

### 📂 Project Structure
- Type: [Next.js / Python / etc.]
- Key Dirs: `src`, `docs`, `.agent`

### 📦 Dependencies
- Major Frameworks: [React, Tailwind, etc.]
- Tools: [Jest, ESLint, etc.]

### 📜 Active Rules (GEMINI.md)
- [Rule 1]
- [Rule 2]

### ✅ Readiness
Agent is primed and ready to accept tasks in this workspace.
```

---

## Examples

```
/onboard
```
