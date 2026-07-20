# Semantics and Landmarks

Native HTML carries accessibility semantics for free — role, state, keyboard behavior, and focusability all come from the browser and platform accessibility APIs without any extra code. Reach for ARIA only when native HTML can't express the interaction.

## Structure

- Use landmarks for page regions: `header`, `nav`, `main` (exactly one per page), `aside`, `footer`. Name multiple instances of the same landmark type with `aria-label` (e.g. two `nav` elements: "Primary" and "Breadcrumb").
- Every page/view needs exactly one `h1`. Keep headings hierarchical (`h1` → `h2` → `h3`) and descriptive of the content that follows — don't skip levels to get smaller default text size; change the visual size with CSS instead.
- Use `ul`/`ol` for any repeated or grouped set of items (nav links, option lists, card grids), and `table` (with `thead`/`th scope`) for genuinely tabular data. Don't lay out tabular data with `div`/CSS grid and expect it to read correctly to assistive tech.
- Use `button` for actions (submit, toggle, open, delete) and `a href` for navigation (changes the URL / goes somewhere). A control that does both — navigates and mutates state — should still be an `a` if its primary effect is navigation.
- Set a descriptive, unique `<title>` per page/route, and set `lang` on `<html>` (and on any inline content in a different language).

## Choosing native over ARIA

- A native `<button disabled>` is keyboard-inert and announced as disabled automatically; `<div role="button" aria-disabled="true">` requires you to manually block Enter/Space, remove it from the tab order, and keep the ARIA state in sync — and is easy to get wrong.
- `<select>`, `<input type="checkbox">`, `<input type="radio">`, `<details>/<summary>`, and `<dialog>` all ship built-in keyboard handling and platform semantics. Prefer them over custom-built equivalents unless the design genuinely can't be expressed natively — and even then, check `references/aria-patterns.md` before improvising.
- Use ARIA to *add* meaning HTML can't express (`aria-expanded` on a disclosure trigger, `aria-current="page"` on the active nav link), not to *replace* an element that already has the semantics you need.

## Verification

- Inspect the accessibility tree (browser DevTools → Accessibility panel) and confirm the role, name, and landmark structure match intent.
- Run an automated landmark/heading check (axe, Lighthouse) — see `references/testing-and-tooling.md`.
