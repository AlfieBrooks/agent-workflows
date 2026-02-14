---
description: Performs a comprehensive architectural audit to detect SOLID/DRY violations and generates a modular Implementation Plan for decoupled logic reorganization.
---

# /refactor - Architectural Audit & Refactoring

$ARGUMENTS

---

## Purpose

This command performs a deep audit of the codebase to identify architectural weaknesses and plans a refactor.

---

## Behavior

When `/refactor` is triggered:

1.  **Architectural Audit**
    -   Analyze the target file(s) or module(s) for adherence to SOLID principles (Single Responsibility, Open/Closed, Liskov Substitution, Interface Segregation, Dependency Inversion).
    -   Scan for DRY (Don't Repeat Yourself) violations and duplicated logic.
    -   Identify tight coupling and circular dependencies.

2.  **Violation Detection Report**
    -   List specific violations found, citing line numbers and potential impact.
    -   Categorize issues by severity (Critical, Major, Minor).

3.  **Generate Implementation Plan**
    -   Create a comprehensive `implementation_plan.md`.
    -   Propose a modular architecture that decouples logic and improves maintainability.
    -   Define existing code to be moved, abstract interfaces to be created, and new modules to be introduced.
    -   Include a step-by-step migration strategy to minimize disruption.

4.  **User Review**
    -   Present the Implementation Plan to the user for approval before executing any code changes.

---

## Output Format

```markdown
## 🏗️ Refactoring Plan Generated

### 🔍 Audit Findings
- **SOLID Violations**: [Count]
- **DRY Violations**: [Count]
- **Coupling Issues**: [Count]

### 📋 Proposed Plan
- **Goal**: Decouple logic in `[Module Name]`
- **Plan File**: `implementation_plan.md`

### ⚠️ Critical Issues
- [Issue 1]: Description
- [Issue 2]: Description

Please review `implementation_plan.md` and approve to proceed.
```

---

## Examples

```
/refactor src/components/auth
/refactor user-service module
/refactor
```
