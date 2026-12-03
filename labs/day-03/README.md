# Lab 3: Responsive Media & Sandboxed Embeds

**Lesson Guide:** [Day 3 — Media & Embeds](../../study-material/day-03.md)  
**Lab File:** [`index.html`](./index.html)

## What You Are Learning
- Grouping images with captions using `<figure>` and `<figcaption>`.
- Switching image sources by screen width using `<picture>` and `<source media="...">`.
- Preventing Cumulative Layout Shift (CLS) with explicit `width` and `height`, plus `loading="lazy"`.
- Embedding external pages safely with `<iframe title="..." sandbox="...">`.

## How to Run & What to Test
1. Open `index.html` in your browser.
2. Open DevTools (`F12`) → **Device Toolbar** (`Ctrl+Shift+M`) and resize below `600px` wide to observe `<picture>` switching to the smaller `400/250` image.
3. Inspect the `<iframe>` and note how `sandbox="allow-scripts"` restricts popups and top-level navigation.
