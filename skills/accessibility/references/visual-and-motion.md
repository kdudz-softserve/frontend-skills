# Visual and Motion

## Contrast (WCAG 2.2 AA)

- Normal text (under ~18pt / 24px, or under ~14pt / 18.66px bold): minimum **4.5:1** contrast against its background.
- Large text (at least 18pt / 24px, or 14pt / 18.66px bold): minimum **3:1**.
- UI components and graphical objects that convey meaning (icons, chart lines, input borders, focus indicators): minimum **3:1** against adjacent colors.
- Logos, disabled controls, and purely decorative graphics are exempt.
- Check actual rendered color combinations, not design-file swatches — opacity, overlays, and background images all change effective contrast.

## Never Color Alone

- Don't use color as the only way to convey state (form errors, required fields, chart series, link styling within body text). Pair it with an icon, text label, underline, or pattern.
- Links within body text need a non-color distinguishing feature (underline is the standard) unless they have at least 3:1 contrast against surrounding text *and* a distinguishing feature appears on hover/focus.

## Motion

- Respect `prefers-reduced-motion: reduce` — disable or substantially shorten non-essential animation (parallax, auto-playing decorative motion, large transitions) for users who've set this.

```css
@media (prefers-reduced-motion: reduce) {
  * {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
  }
}
```

- Never auto-play content that flashes more than three times per second (seizure risk) — this is a WCAG Level A hard failure, not just an AA nicety.
- Give users control over anything that moves, blinks, or auto-updates for more than 5 seconds (carousels, auto-advancing tickers): a pause/stop control, not just hover-to-pause.

## Reflow and Zoom

- Content must reflow to a single column and remain fully usable at 400% zoom (equivalent to a 320px CSS viewport) without horizontal scrolling, for anything other than content that's inherently two-dimensional (tables, images, maps, code blocks — those may scroll within their own container).
- Support text resizing up to 200% via browser zoom without loss of content or function. Avoid fixed pixel heights on text containers that clip enlarged text.
- Respect user text-spacing overrides (WCAG 1.4.12): content must not break when line-height, paragraph spacing, letter spacing, and word spacing are increased to the criterion's specified minimums.

## Target Size (WCAG 2.2)

- Interactive targets (buttons, links styled as controls, form controls) need at least a **24×24 CSS px** hit area, or sufficient spacing from adjacent targets so their hit areas don't overlap — this is new in 2.2's AA-adjacent "Target Size (Minimum)" criterion. Exceptions: inline text links, targets governed by the browser/OS (native `<input>` controls at default size), and cases with an equivalent-function alternative available elsewhere on the page.

## Verification

- Check contrast with a color contrast checker (browser DevTools color picker shows a live ratio) on real rendered colors, not source tokens.
- Toggle `prefers-reduced-motion` in OS settings (or DevTools emulation) and confirm animations reduce.
- Zoom the page to 400% and confirm no horizontal scroll on primary content, and that nothing is clipped or overlapping.
