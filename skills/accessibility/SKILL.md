---
name: accessibility
description: MUST use before writing, generating, or reviewing any HTML/UI/component code. Enforces WCAG 2.2 AA accessibility by checking semantic HTML and ARIA usage, full keyboard operability with visible focus, correctly labeled and validated forms, sufficient color contrast, and respect for reduced motion.
metadata:
  version: 1.0.0
  archetypes: Front-End Engineering
  source: external
  tags: accessibility, a11y, wcag, aria, html, ui
---

# Accessibility

Framework-agnostic guidance for producing WCAG 2.2 AA-conformant UI code by default. Applies to any HTML/CSS/JS output, regardless of framework.

## Use When

- Writing or generating any markup, UI, or component code.
- Reviewing UI code, diffs, or pull requests for accessibility regressions.
- Building forms, dialogs, menus, tabs, comboboxes, tooltips, toasts, or other interactive widgets.
- Fixing a reported accessibility issue or WCAG failure.

## Core Workflow

1. Reach for native semantic HTML first (`button`, `a`, `nav`, `main`, `label`, `table`, `dialog`) before reaching for `div`/`span` + ARIA. See `references/semantics-and-landmarks.md`.
2. Give every interactive element an accessible name — visible text, `aria-label`, `aria-labelledby`, or an associated `<label>`. Never ship an icon-only control with no name.
3. Verify keyboard operability: everything a mouse can do, a keyboard can do. Confirm a visible focus indicator survives your styling. See `references/keyboard-and-focus.md`.
4. If the widget has no native element (menu, tabs, combobox, dialog, tooltip, toast), implement it against the matching WAI-ARIA Authoring Practices pattern rather than improvising roles/states. See `references/aria-patterns.md`.
5. For any form, pair every control with a real label, group related controls, and associate error/help text with `aria-describedby`. See `references/forms-and-errors.md`.
6. Check color contrast against WCAG 2.2 AA ratios, never rely on color alone to convey meaning, and respect `prefers-reduced-motion`. See `references/visual-and-motion.md`.
7. Run or state verification — automated lint/axe checks and a manual keyboard/screen-reader smoke test where practical. See `references/testing-and-tooling.md`.

## Inspect First

- Existing design-system or component-library primitives — most accessibility work is choosing the accessible primitive that already exists, not building one.
- Current landmark/heading structure of the page or app shell being extended.
- Any existing focus-management utilities (focus traps, restore-focus hooks) before writing a new one.
- Any existing accessibility lint config (`eslint-plugin-jsx-a11y`, `eslint-plugin-vuejs-accessibility`, etc.) and CI checks (axe, Lighthouse budgets).

## Common Mistakes

- "Div soup": clickable `div`/`span` instead of `button`/`a`, losing keyboard operability and semantics for free.
- Icon-only controls with no accessible name, or a name that only exists in a tooltip.
- Removing `outline` for focus styling without shipping an equivalent `:focus-visible` replacement.
- ARIA overuse: adding roles/states that duplicate or fight native semantics (`role="button"` on an actual `<button>`, redundant `aria-label` that duplicates visible text incorrectly).
- Color-only signaling for state (red/green text with no icon, label, or pattern).
- Keyboard traps: focus that enters a widget (menu, modal, custom select) and can't Tab or Escape back out.
- Form errors that appear visually but are never associated with their field for assistive tech.

## Verification

- Run available automated checks: accessibility lint rules, `axe-core`/`@axe-core/playwright`, Lighthouse accessibility score.
- Do a keyboard-only pass on anything new: Tab/Shift+Tab order, visible focus, Enter/Space activation, Escape on dismissible UI.
- For significant new widgets, do a quick screen reader smoke test (see `references/testing-and-tooling.md`).
- If a check cannot run, state what remains unverified rather than silently skipping it.

## Advanced References

- Read `references/semantics-and-landmarks.md` for native element choice, landmarks, heading hierarchy, and document structure.
- Read `references/aria-patterns.md` for dialog, menu, tabs, accordion, combobox, tooltip, and toast/live-region patterns.
- Read `references/forms-and-errors.md` for labels, grouping, validation, and accessible error handling.
- Read `references/keyboard-and-focus.md` for tab order, focus trapping/restoration, and visible focus styling.
- Read `references/visual-and-motion.md` for contrast ratios, color-only signaling, reduced motion, reflow, and target size.
- Read `references/testing-and-tooling.md` for automated tooling and manual verification checklists.
