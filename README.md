# Agent Workflows

This repository contains a collection of agentic workflows designed to automate various development tasks. These workflows are intended to be used with an AI agent to enhance productivity and code quality.

## Workflows

These workflows are located in the `.agent/workflows` directory.

### Core Workflows

- **/onboard**: Initializes mission context by recursively scanning the repository structure, indexing local dependencies, and aligning current state with global standards.
- **/refactor**: Performs a comprehensive architectural audit to detect SOLID/DRY violations and generates a modular Implementation Plan for decoupled logic reorganization.
- **/test**: Automates end-to-end testing: generates comprehensive test suites, executes them in a sandboxed terminal, and triggers self-healing cycles for any detected failures.
- **/review**: Acts as a Senior Lead to audit recent diffs for security vulnerabilities (OWASP), O(n) inefficiencies, and strict adherence to the defined workspace Rule scope.
- **/ui-check**: Dispatches a browser sub-agent to verify UX integrity across various breakpoints, capturing state-based Artifacts (recordings/screenshots) for visual verification.
- **/doc**: Synchronizes internal documentation by analyzing exported functions for TSDoc/JSDoc compliance and updating the project README to reflect the current architectural state.
- **/fix**: Executes a deep-dive debugging protocol: analyzes terminal/console logs, isolates root causes through systematic reproduction, and implements a verified self-healing patch.
- **/commit**: Analyzes staged diffs to generate a mission-aligned semantic commit (Conventional Commits) that accurately summarizes intent and logic changes.
- **/audit**: Conducts a technical debt assessment across 8 core quality vectors, identifying scaling bottlenecks and proposing a long-term architectural improvement roadmap.

### Additional Workflows

- **brainstorm.md**
- **create.md**
- **deploy.md**
- **enhance.md**
- **orchestrate.md**
- **plan.md**
- **preview.md**
- **status.md**
- **ui-ux-pro-max.md**

## Sources & Inspiration

This collection is inspired by and references the following sources:

- **Antigravity Kit**: [https://github.com/vudovn/antigravity-kit](https://github.com/vudovn/antigravity-kit)
- **Reddit Discussion**: [Share your best Google Antigravity Skills & Rules](https://www.reddit.com/r/google_antigravity/comments/1r3hlis/share_your_best_google_antigravity_skills_rules/)

Special thanks to the community for sharing these high-performance agentic configurations.
