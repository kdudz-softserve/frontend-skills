# ARIA Patterns

For interactive widgets with no native HTML equivalent, follow the WAI-ARIA Authoring Practices (APG) pattern rather than improvising roles and keyboard behavior. Each pattern below lists the required roles/states, keyboard map, and focus behavior for the patterns that get hand-built most often.

## Dialog / Modal

- Container: `role="dialog"` (or `alertdialog` for a confirmation that interrupts a destructive action) with `aria-modal="true"` and `aria-labelledby` pointing at the visible title.
- On open: move focus to the dialog (typically its first focusable element or the dialog container itself), and trap Tab/Shift+Tab within it.
- Escape closes the dialog. Clicking outside (if supported) closes it too.
- On close: return focus to the element that triggered the dialog.
- The rest of the page must be inert to assistive tech while the dialog is open (`inert` attribute on siblings, or an equivalent from your dialog primitive).

```html
<button id="edit-trigger">Edit profile</button>
<div role="dialog" aria-modal="true" aria-labelledby="dialog-title">
  <h2 id="dialog-title">Edit profile</h2>
  <!-- focus moves here on open, returns to #edit-trigger on close -->
</div>
```

## Menu (application menu, not navigation)

- Use `role="menu"` only for command/action lists that behave like a native OS menu (closes after selection, arrow-key navigation). For navigation link lists, use a plain `nav > ul` — don't reach for `role="menu"`.
- Trigger: `aria-haspopup="menu"` and `aria-expanded` reflecting open state.
- Items: `role="menuitem"` (or `menuitemcheckbox`/`menuitemradio` for toggleable items).
- Keyboard: Down/Up arrows move between items, Enter/Space activates, Escape closes and returns focus to the trigger, typeahead jumps to a matching item.

## Tabs

- Container: `role="tablist"` with `aria-label` or `aria-labelledby`.
- Tab: `role="tab"`, `aria-selected`, `aria-controls` pointing to its panel. Panel: `role="tabpanel"`, `aria-labelledby` pointing back to its tab.
- Keyboard: Left/Right arrows (or Up/Down for vertical tabs) move selection; only the selected tab is in the Tab order (roving `tabindex`), panel content is reached with a subsequent Tab.

## Accordion

- Each trigger is a real `<button>` with `aria-expanded` reflecting state and `aria-controls` pointing to its panel; the panel has a matching `id`.
- Don't require a `role` on the panel beyond a region if it needs to be independently landmarked — a plain `div` is fine.
- Keyboard: Enter/Space toggles the trigger (native `<button>` behavior — no custom key handling needed).

## Combobox / Autocomplete

- Input: `role="combobox"`, `aria-expanded`, `aria-controls` pointing at the listbox, `aria-activedescendant` pointing at the currently highlighted option (don't move DOM focus off the input).
- Listbox: `role="listbox"`; options: `role="option"` with `aria-selected`.
- Keyboard: Down/Up arrows move the active descendant, Enter selects, Escape closes the listbox without clearing input, typing filters.

## Tooltip

- Trigger: `aria-describedby` pointing at the tooltip content (use `aria-labelledby` only if the tooltip *is* the control's name, which is rare).
- Tooltip appears on focus as well as hover, and dismisses on Escape or blur — never make hover the only way to reveal it.
- Don't put interactive content or essential information only in a tooltip; keep it supplementary.

## Toast / Live Region

- Non-interactive status updates: `role="status"` (polite) or `role="alert"` (assertive, for urgent/error messages) — or the equivalent `aria-live="polite"`/`aria-live="assertive"` container that exists in the DOM before the message is injected.
- Keep the live region's content change minimal and readable as a sentence; don't dump an entire re-rendered panel into it.
- Toasts that auto-dismiss should also stay reachable by keyboard while visible (dismiss button, not just a timeout) and shouldn't steal focus from what the user was doing.

## Disclosure

- A single `<button aria-expanded>` toggling a following block of content is the disclosure pattern — no extra roles needed on the content.

## Verification

- Confirm role/name/state in the browser accessibility tree for each pattern used.
- Test the full keyboard map listed above for that pattern, not just Tab/Enter.
- Run `references/testing-and-tooling.md`'s automated and manual checks on any new widget.
