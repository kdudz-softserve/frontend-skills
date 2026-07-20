# Testing and Tooling

Automated tools catch roughly a third of WCAG failures reliably (missing labels, contrast, invalid ARIA, missing landmarks) — they're a fast first pass, not a substitute for a manual keyboard/screen-reader check on anything new.

## Automated: Lint

- JavaScript/JSX: `eslint-plugin-jsx-a11y` for React/JSX; Vue projects use `eslint-plugin-vuejs-accessibility`; Svelte has built-in a11y warnings from the Svelte compiler itself.
- Turn these on in CI, not just as editor warnings — a lint rule nobody sees before merge doesn't prevent regressions.

## Automated: Runtime/CI Checks

- `axe-core` is the standard automated accessibility engine. Run it in:
  - Component/unit tests via `jest-axe` or the framework-equivalent, asserting `expect(results).toHaveNoViolations()` on rendered output.
  - End-to-end tests via `@axe-core/playwright` or `cypress-axe`, run against real rendered pages so CSS/computed-contrast issues surface too.
- Lighthouse's accessibility score (Chrome DevTools, or `lighthouse-ci` for a CI gate) is a good coarse signal and catches contrast/labeling issues at the page level, but treat a 100 score as "no automated red flags," not "fully accessible" — it doesn't test keyboard operation or screen reader behavior at all.

## Manual: Keyboard-Only Pass

Required for anything new — takes under a minute per flow and catches what automated tools structurally cannot:

1. Unplug the mouse or otherwise stop using it.
2. Tab through the entire flow in order; confirm the order matches visual/reading order.
3. Confirm a visible focus indicator at every stop.
4. Activate every control with Enter and/or Space as appropriate.
5. Escape out of any dialog, menu, or overlay; confirm focus returns to the trigger.
6. Confirm there's no point where Tab/Shift+Tab/Escape fails to move you somewhere sensible (no traps).

## Manual: Screen Reader Smoke Test

Not a full audit — a quick pass to catch what a keyboard-only test can't (bad accessible names, unannounced state changes, redundant or confusing announcements). Do this for any significant new widget (forms, dialogs, custom menus/comboboxes), not for every small change.

- **macOS**: VoiceOver — `Cmd+F5` to toggle, `Ctrl+Option+Right/Left Arrow` to move through content, `Ctrl+Option+Space` to activate.
- **Windows**: NVDA (free) — `Ctrl+Alt+N` to start, `Down Arrow` (in browse mode) to move through content, `Enter`/`Space` to activate.
- Listen for: does every control announce a role and a name that matches its purpose? Do state changes (expanded/collapsed, selected, error) get announced without requiring the user to re-navigate to the element? Is anything announced twice or in a confusing order?

## Zoom/Reflow Check

- Zoom the page to 400% (or resize the browser to a 320px-wide viewport) and confirm content reflows to one column with no horizontal scroll and nothing clipped.

## What to Run When

| Change | Minimum check |
|---|---|
| New page/route | Lint + axe in CI, keyboard pass, zoom/reflow check |
| New form | All of the above + screen reader smoke test on submit/error flow |
| New custom widget (menu, dialog, combobox, tabs) | All of the above + screen reader smoke test on open/close/select |
| Style-only change (color, spacing) | Contrast check if colors changed |
| Copy-only change | None beyond existing CI lint/axe |

If a check can't run in the current environment, say so explicitly rather than silently skipping it.
