---
description: Acts as a Senior Lead to audit recent diffs for security vulnerabilities (OWASP), O(n) inefficiencies, and strict adherence to the defined workspace Rule scope.
---

# /review - Senior Code Review & Security Audit

$ARGUMENTS

---

## Purpose

This command acts as a senior reviewer, auditing code changes for quality, security, and performance against 2024 standards.

---

## Behavior

When `/review` is triggered:

1.  **Analyze Diffs**
    -   Examine recent code changes (diffs against the main branch or previous commit).
    -   Identify modified lines, new files, and deleted content.

2.  **Security Audit (OWASP)**
    -   Scan modified code for common security vulnerabilities (e.g., SQL injection, XSS, insecure deserialization).
    -   Verify adherence to secure coding practices.
    -   Flag any sensitive data exposure or insecure dependencies.

3.  **Performance Check (O(n))**
    -   Identify potential performance bottlenecks, specifically looking for O(n) or worse algorithmic complexity in critical paths.
    -   Suggest optimizations for loops, database queries, and data processing logic.

4.  **Rule Adherence**
    -   Verify strict adherence to the workspace's defined rules (e.g., coding style, architectural constraints, mandatory documentation).
    -   Check for compliance with project-specific conventions.

5.  **Review Report**
    -   Generate a detailed review report highlighting issues, suggestions, and blocking concerns.
    -   Categorize feedback by type (Security, Performance, Style, Logic).

---

## Output Format

```markdown
## 🧐 Code Review Report

### 🛡️ Security (OWASP)
- [Severity] [Issue]: Description
- [Severity] [Issue]: Description

### 🚀 Performance
- [Component]: O(n^2) loop detected in `processData`
- [Component]: Unoptimized database query

### 📏 Rule Adherence
- [Rule]: Missing JSDoc for exported function
- [Rule]: Variable naming convention violation

### ✅ Summary
[Approved / Changes Requested]
```

---

## Examples

```
/review
/review src/components/Sidebar.tsx
```
