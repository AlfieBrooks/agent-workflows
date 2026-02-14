---
description: Conducts a technical debt assessment across 8 core quality vectors, identifying scaling bottlenecks and proposing a long-term architectural improvement roadmap.
---

# /audit - Technical Debt Assessment

$ARGUMENTS

---

## Purpose

This command evaluates the codebase's long-term health, scalability, and technical debt across 8 core quality vectors.

---

## Behavior

When `/audit` is triggered:

1.  **Assess Quality Vectors**
    -   Evaluate the codebase across 8 dimensions:
        1.  **Code Complexity**: Cyclomatic complexity, nesting depth.
        2.  **Test Coverage**: Unit, integration, and E2E coverage.
        3.  **Documentation**: API docs, README, code comments.
        4.  **Security**: Vulnerabilities, dependency risks.
        5.  **Performance**: Execution speed, resource usage.
        6.  **Maintainability**: Modularity, coupling, cohesion.
        7.  **Reliability**: Error handling, logging, uptime.
        8.  **Scalability**: ability to handle increased load.

2.  **Identify Bottlenecks**
    -   Pinpoint specific areas that limit growth or velocity.
    -   Highlight legacy code, outdated dependencies, or architectural flaws.

3.  **Propose Improvement Roadmap**
    -   Create a prioritized list of refactoring tasks and improvements.
    -   Estimate effort and impact for each item.
    -   Outline a long-term strategy for paying down technical debt.

4.  **Audit Report**
    -   Generate a comprehensive report summarizing findings and recommendations.

---

## Output Format

```markdown
## 📊 Technical Debt Audit

### 🚨 Critical Issues
- **Security**: 2 high-severity vulnerabilities in dependencies.
- **Scalability**: Database query in main loop (O(n^2)).

### 📈 Quality Vectors
- Complexity: ⚠️ High
- Coverage: ❌ Low (30%)
- Maintainability: ✅ Good

### 🛣️ Improvement Roadmap
1. [P0] Upgrade `axios` to fix CVE-2024-1234.
2. [P1] Refactor `OrderService` to reduce complexity.
3. [P2] Increase test coverage for `Payment` module.
```

---

## Examples

```
/audit
```
