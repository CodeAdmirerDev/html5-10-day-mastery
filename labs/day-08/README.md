# Lab 8: Graphics — Inline `<svg>` vs. HTML5 `<canvas>`

**Lesson Guide:** [Day 8 — Graphics: SVG vs. Canvas](../../study-material/day-08.md)  
**Lab File:** [`index.html`](./index.html)

## What You Are Learning
- Drawing scalable vector graphics in the DOM with `<svg>`, `<circle>`, `stroke-dasharray`, and `viewBox`.
- Drawing immediate-mode 2D bitmap shapes (`fillRect`, `fillText`, `arc`) on `<canvas>` using `getContext("2d")`.
- Understanding the real-world crispness and DOM-accessibility differences between SVG and Canvas.

## How to Run & What to Test
1. Open `index.html` in your browser.
2. Zoom in to **300%** (`Ctrl + +`)—notice how the **SVG** progress ring stays razor-sharp while the **Canvas** text/circle begins to show pixel edges.
3. Inspect the `<svg>` in DevTools Elements tab to see each `<circle>` and `<text>` node directly in the DOM, versus `<canvas>` which is a single element.
