# Lab 4: Accessible Data Tables

**Lesson Guide:** [Day 4 — Structured Data Tables](../../study-material/day-04.md)  
**Lab File:** [`index.html`](./index.html)

## What You Are Learning
- Structuring tabular data cleanly with `<caption>`, `<thead>`, `<tbody>`, and `<tfoot>`.
- Using `<th scope="col">` and `<th scope="row">` so screen readers announce column and row headers for every cell.
- Spanning multiple columns with `colspan="3"` in the table footer.

## How to Run & What to Test
1. Open `index.html` in your browser.
2. Inspect the table in DevTools → **Accessibility** pane (in Chrome Elements sidebar) to see how each `<th>` maps to `columnheader` and `rowheader` roles.
3. Try adding a 4th row inside `<tbody>` and verify the `<tfoot>` summary stays at the bottom.
