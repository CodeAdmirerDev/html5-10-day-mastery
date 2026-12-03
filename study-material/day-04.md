# Day 4: Structured Data Tables (`caption`, `thead`, `tbody`, `scope`)

**Level:** Basic · **Estimated Reading & Practice:** 60–90 mins  
**Prerequisites:** [Day 3](./day-03.md)

---

## 1. Tables Are for Data (Not Page Layouts!)

If you have a pricing comparison, schedule, or financial report, use **`<table>`**. (Never use `<table>` to lay out a website's sidebar/header—that's CSS Grid's job!)

### How Screen Readers Read a Table (`scope` & `caption`)
When a sighted person looks at cell `B3`, their eyes glance up to the column header and left to the row header. A screen reader user relies on **two HTML attributes** to get that same context:
- **`<caption>`:** The table's accessible title (placed right inside `<table>`).
- **`<th scope="col">` / `<th scope="row">`:** Tells assistive tech *"This header labels the column below"* or *"This header labels the row to the right"*.
- **`<thead>`, `<tbody>`, `<tfoot>`:** Cleanly separate headers, body rows, and summary totals (`colspan`).

### Syntax Example
```html
<table>
  <caption>HTML5 Plan Comparison</caption>
  <thead>
    <tr><th scope="col">Feature</th><th scope="col">Pro</th></tr>
  </thead>
  <tbody>
    <tr><th scope="row">ARIA</th><td>Included</td></tr>
  </tbody>
  <tfoot>
    <tr><td colspan="2">Includes hands-on labs</td></tr>
  </tfoot>
</table>
```

---

## 2. Interactive Check: Predict the Result!

**Puzzle 1:** A developer styles the top row using `<td style="font-weight:bold">Price</td>` instead of `<th scope="col">Price</th>`. What breaks?
<details>
<summary><strong>Click to reveal answer</strong></summary>

Visually it looks bold, **but** screen readers treat it as a normal data cell—so users navigating down the column never hear *"Price"* announced! Always use `<th>` with `scope`.

</details>

---

## 3. Next Step: Hands-On Lab

Inspect table Accessibility roles in DevTools in:  
→ **[Lab 4: Accessible Data Tables](../labs/day-04/README.md)** ([Open `index.html`](../labs/day-04/index.html))

---

## 4. Interview Q&A

**Q:** *What makes an HTML data table accessible to screen reader users?*  
> **Model Answer:** "Including a descriptive `<caption>`, semantic `<thead>`/`<tbody>`/`<tfoot>` sections, real `<th>` elements (not styled `<td>`s) with `scope='col'` or `scope='row'`, and avoiding overly complex nested cell spans."
