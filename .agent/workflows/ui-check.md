---
description: Dispatches a browser sub-agent to verify UX integrity across various breakpoints, capturing state-based Artifacts (recordings/screenshots) for visual verification.
---

# /ui-check - Visual UX Verification

$ARGUMENTS

---

## Purpose

This command automates UI/UX testing using a browser sub-agent to verify visual integrity and capture evidence.

---

## Behavior

When `/ui-check` is triggered:

1.  **Dispatch Browser Sub-Agent**
    -   Initialize a browser session.
    -   Navigate to the target URL(s) or component preview(s).

2.  **Verify UX Integrity**
    -   Check rendering across different breakpoints (mobile, tablet, desktop).
    -   Verify layout stability, responsiveness, and visual consistency.
    -   Interact with key UI elements (buttons, forms, navigation) to ensure functionality.

3.  **Capture Artifacts**
    -   Take screenshots of critical UI states and potential issues.
    -   Record videos of interaction flows (if supported/requested).
    -   Save artifacts to the project's artifact directory for review.

4.  **Visual Report**
    -   Generate a report linking to the captured artifacts.
    -   Highlight any visual regressions or UX anomalies detected.

---

## Output Format

```markdown
## 👁️ UI Verification Report

### 📱 Breakpoint Checks
- **Mobile (375px)**: ✅ Pass
- **Tablet (768px)**: ⚠️ Layout shift in header
- **Desktop (1440px)**: ✅ Pass

### 🖼️ Artifacts Captured
- [Screenshot]: `artifacts/mobile-view.png`
- [Video]: `artifacts/nav-interaction.webm`

### 📝 Findings
- Formatting issue on tablet view for `UserCard`.
- Button hover state missing on mobile.
```

---

## Examples

```
/ui-check http://localhost:3000/dashboard
/ui-check
```
