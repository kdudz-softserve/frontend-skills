# Keyboard and Focus

Everything operable by mouse must be operable by keyboard alone. This is WCAG's single highest-leverage check — most native HTML gets it for free; most custom widgets break it.

## Tab Order

- Tab order should follow visual/reading order. Avoid positive `tabindex` values (`tabindex="2"`, etc.) — they create a second, competing order that's almost always wrong. Use `tabindex="0"` to add a non-natively-focusable element to the natural order, `tabindex="-1"` to make an element programmatically focusable but skip it in Tab order.
- Don't add `tabindex` to elements that are already natively focusable (`button`, `a href`, `input`) — it's redundant at best, order-breaking at worst.

## Roving Tabindex

- For composite widgets where arrow keys move between items (tabs, menus, toolbars, radio groups), only one item is in the Tab order at a time (`tabindex="0"` on the active item, `tabindex="-1"` on the rest), and arrow keys move both the active item and DOM/visual focus between them. Tab itself moves *out* of the widget, not between its items.

## Focus Trapping and Restoration

- Modal dialogs trap Tab/Shift+Tab within their focusable elements while open — focus should never silently land on content behind the dialog.
- On dialog close (via Escape, cancel, or successful submit), return focus to the element that opened it. Losing focus to `<body>` on close is a common regression — test it explicitly.
- Don't trap focus in anything that isn't modal (a non-modal panel, a sidebar) — that creates a keyboard trap, a WCAG failure.

## Visible Focus

- Never remove `outline` (or an equivalent) without shipping a replacement — `outline: none` with nothing else is a guaranteed AA failure (Focus Visible).
- Use `:focus-visible` rather than `:focus` for custom focus styling, so the indicator shows for keyboard users without adding a ring on every mouse click.
- The focus indicator itself needs enough contrast against its background (WCAG 2.2 AA requires a minimum 3:1 contrast for the focus indicator against adjacent colors) and enough size/thickness to be clearly visible — a 1px outline in a similar shade to the background doesn't count.
- WCAG 2.2 adds "Focus Not Obscured": a sticky header, footer, or cookie banner must not fully hide the focused element as the user tabs through the page.

## Skip Links

- Provide a "Skip to main content" link as the first focusable element on the page, visually hidden until focused, jumping to `main`. This lets keyboard users bypass repeated navigation instead of tabbing through it on every page.

## Keyboard Traps

- Any point where a keyboard user can enter a widget but has no way to Tab or Escape back out is a trap and a hard failure — test every new custom widget for an exit path, not just an entry path.

## Verification

- Unplug the mouse (or just don't touch it) and complete the full flow you built using only Tab, Shift+Tab, Enter, Space, Escape, and arrow keys.
- Confirm focus is visible at every step and lands in a sensible place after every open/close/submit action.
