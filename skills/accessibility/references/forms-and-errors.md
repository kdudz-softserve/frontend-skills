# Forms and Errors

## Labels

- Every input needs a real `<label for="id">` (or the input nested inside the `<label>`) — not a placeholder standing in for a label. Placeholders disappear on input and often fail contrast requirements.
- If a visible label would be redundant with context (e.g. a single search box next to a magnifying-glass icon), use `aria-label`, but prefer a visible label whenever the layout allows it.
- Keep the visible label text and the accessible name aligned — don't set an `aria-label` that says something different from what's on screen.

## Grouping

- Group related controls (a set of radio buttons, a set of checkboxes, an address's street/city/zip) in `<fieldset>` with a `<legend>` describing the group. The legend is the group's accessible name — individual controls still need their own labels.

## Required, Invalid, and Descriptions

- Mark required fields with the native `required` attribute (and a visible indicator, not color alone — see `references/visual-and-motion.md`).
- On validation failure, set `aria-invalid="true"` on the field and associate the error message with `aria-describedby="error-id"` (append to any existing `aria-describedby` for help text rather than replacing it).
- Associate persistent help text the same way — `aria-describedby` pointing at the help text's `id`.

```html
<label for="email">Email</label>
<input id="email" type="email" required aria-invalid="true" aria-describedby="email-error email-hint" />
<p id="email-hint">We'll never share this.</p>
<p id="email-error">Enter a valid email address.</p>
```

## Error Patterns

- Inline errors (next to the field) are enough for short forms. For longer forms, pair inline errors with an error summary at the top of the form: a landmark (e.g. `role="alert"` or a focused container) listing every error with a link/anchor to each field, so keyboard and screen reader users don't have to hunt through the whole form.
- On submit with errors, move focus to the error summary (or the first invalid field if there's no summary) — don't leave focus wherever it was, and don't silently fail to submit with no perceivable feedback.
- Validate on blur or submit, not on every keystroke — keystroke-level validation is noisy for screen reader users and often flags an email as "invalid" before it's even finished being typed.

## Autocomplete and Input Types

- Use the correct `type` (`email`, `tel`, `url`, `number`) and `autocomplete` attribute (`name`, `email`, `street-address`, `cc-number`, etc.) — this benefits every user via browser autofill and is an explicit WCAG 2.2 success criterion (Accessible Authentication / Redundant Entry favor autofill-friendly forms).
- Don't block paste into password or OTP fields — it breaks password managers and is an accessibility (and security) regression.

## Verification

- Tab through the entire form; confirm every control has a label read by the accessibility tree.
- Submit with validation errors and confirm focus moves to the summary or first invalid field, and that a screen reader announces the error.
- Run automated checks (axe flags missing labels and invalid `aria-describedby` references reliably) — see `references/testing-and-tooling.md`.
