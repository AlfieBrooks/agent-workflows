---
description: Executes a deep-dive systematic debugging protocol to identify, isolate, and fix complex bugs. Combines hypothesis testing with self-healing patches.
---

# /fix - Systematic Debugging, Investigation & Self-Healing

$ARGUMENTS

---

## Purpose

This command employs a systematic, scientific approach to identify, isolate, and fix complex bugs. It combines investigative hypothesis testing with verified resolution.

---

## Behavior

When `/fix` is triggered:

1.  **Gather Information**
    -   Examine terminal output, console logs, and stack traces.
    -   Identify patterns, error codes, and potential root causes.
    -   Gather context: file paths, recent changes, user actions.

2.  **Form Hypotheses (Investigative Phase)**
    -   List possible causes ordered by likelihood.
    -   *If `--investigate` flag is present, stop here and report hypotheses.*

3.  **Systematic Investigation**
    -   Test each hypothesis using elimination.
    -   Attempt to reproduce the issue using a minimal reproduction case.
    -   Isolate the bug to a specific component, function, or data flow.

4.  **Implement Self-Healing Patch**
    -   Develop a fix based on the confirmed root cause.
    -   Verify the fix by running the reproduction case and the project's test suite.
    -   Ensures the fix doesn't introduce regressions.

5.  **Verification & Report**
    -   Run targeted tests to confirm resolution.
    -   Provide a detailed report explaining the root cause, the applied fix, and verification steps.

---

## Output Format

```markdown
## 🔧 Bug Fix Report

### 🐞 Issue Investigation
- **Symptom**: Application crashes on login.
- **Hypothesis**: Null pointer in user profile data.
- **Confirmed Root Cause**: `UserProfile.tsx` missing safety check for new users.

### 🛠️ Fix Applied
- Added optional chaining `user?.profile`.
- Added fallback value for missing data.

### ✅ Verification
- Reproduction case: **Fixed**
- Tests: **All Passing**

Issue resolved.
```

---

## Examples

```
/fix
/fix login-error
/fix --investigate (only diagnose, do not fix)
```
