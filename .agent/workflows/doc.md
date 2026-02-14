---
description: Synchronizes internal documentation by analyzing exported functions for TSDoc/JSDoc compliance and updating the project README to reflect the current architectural state.
---

# /doc - Documentation Synchronization

$ARGUMENTS

---

## Purpose

This command ensures documentation stays in sync with the codebase by automating TSDoc/JSDoc updates and README refreshes.

---

## Behavior

When `/doc` is triggered:

1.  **Analyze Exported Functions**
    -   Scan the codebase for exported functions, classes, and types.
    -   Check for the presence and completeness of TSDoc/JSDoc comments.
    -   Identify undocumented or outdated API signatures.

2.  **Generate/Update Comments**
    -   Automatically generate or update TSDoc/JSDoc comments based on function signatures and implementation logic.
    -   Ensure consistent formatting and parameter descriptions.

3.  **Update Project README**
    -   Analyze the project structure and key components.
    -   Update the `README.md` to reflect the current architectural state, installation instructions, and usage examples.
    -   Ensure the README accurately describes the project's purpose and features.

4.  **Documentation Report**
    -   Summary of updated files and documentation coverage improvements.

---

## Output Format

```markdown
## 📚 Documentation Update Report

### 📝 Code Comments (TSDoc/JSDoc)
- **Updated**: `src/utils/api.ts` (3 functions)
- **Created**: `src/hooks/useAuth.ts` (1 hook)

### 📄 README.md
- Updated "Architecture" section
- Added new "Usage" examples

### ✅ Status
Documentation is now synchronized with codebase state.
```

---

## Examples

```
/doc src/utils
/doc
```
