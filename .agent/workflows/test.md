---
description: Automates end-to-end testing: generates comprehensive test suites, executes them in a sandboxed terminal, and triggers self-healing cycles for any detected failures.
---

# /test - Test Generation, Execution & Self-Healing

$ARGUMENTS

---

## Purpose

This command manages the entire testing lifecycle, from generation to execution and self-healing fixes.

---

## Behavior

When `/test` is triggered:

1.  **Generate Test Suites**
    -   Analyze the target code to identify execute paths, edge cases, and error conditions.
    -   Generate comprehensive test cases using the project's testing framework (e.g., Jest, Vitest, Playwright).
    -   Ensure tests cover happy paths, error states, and boundary conditions.

2.  **Execute Tests**
    -   Run the generated tests in a sandboxed terminal environment.
    -   Capture the full output, including potential failures and stack traces.

3.  **Self-Healing Cycle**
    -   If tests fail:
        -   Analyze the failure output to understand the root cause.
        -   Modify the source code or the test code (if the test was incorrect) to fix the issue.
        -   Re-run the tests to verify the fix.
        -   Repeat this cycle until all tests pass or a maximum retry limit is reached.

4.  **Final Report**
    -   Provide a summary of test results: passed tests, fixed tests, and any remaining failing tests.

---

## Output Format

```markdown
## 🧪 Test Execution Report

### 📊 Summary
- **Total Tests**: [Count]
- **Passed**: [Count]
- **Failed**: [Count]
- **Fixed (Self-Healing)**: [Count]

### 🛠️ Self-Healing Actions
- Fixed `[Test Name]` by updating regex in `utils.ts`
- Fixed `[Test Name]` by mocking API response

### ❌ Remaining Failures
- `[Test Name]`: [Error Message]

Run `npm test` to verify locally.
```

---

## Examples

```
/test src/utils/validation.ts
/test auth-flow
/test
```
