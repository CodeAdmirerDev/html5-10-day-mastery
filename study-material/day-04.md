# Day 4: Structured Data Tables (`thead`, `tbody`, `scope`, `caption`)

**Level:** Basic  
**Estimated Time:** 60–90 mins  
**Prerequisites:** Day 3 completed

---

## 1. Concept Guide (From Scratch)

### Tables Are for Tabular Data Only (Never Page Layout!)
In the 2000s, developers used `<table>` to build page layouts. Today, CSS Flexbox and Grid handle layouts—`<table>` is strictly for **structured rows and columns** (schedules, pricing, metrics).

### Accessible HTML5 Table Anatomy
```html
<table>
  <caption>10-Day HTML5 Study Schedule</caption>
  <thead>
    <tr>
      <th scope="col">Day</th>
      <th scope="col">Topic</th>
      <th scope="col">Level</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th scope="row">Day 1</th>
      <td>HTML5 Skeleton &amp; Metadata</td>
      <td>Basic</td>
    </tr>
    <tr>
      <th scope="row">Day 4</th>
      <td>Accessible Tables</td>
      <td>Basic</td>
    </tr>
  </tbody>
  <tfoot>
    <tr>
      <td colspan="3">Total Core Modules: 10 Days</td>
    </tr>
  </tfoot>
</table>
```
- **`<caption>`:** Acts as the table's accessible title.
- **`<thead>`, `<tbody>`, `<tfoot>`:** Separate headers, data rows, and summary footers cleanly.
- **`scope="col"` / `scope="row"`:** Explicitly tells screen readers whether a `<th>` labels a column or a row!
- **`colspan` / `rowspan`:** Merge cells horizontally or vertically.

---

## 2. Common Beginner Mistakes to Avoid

1. **Using `<td><strong>Header</strong></td>` instead of `<th>`:** Screen readers won't announce column headers as you navigate cells!
2. **Omitting `<caption>` and `scope`:** Makes complex tables nearly unusable for visually impaired users.

---

## 3. Hands-On Practice

> **Runnable Lab File:** Open [labs/day-04/index.html](../labs/day-04/index.html) in your browser to inspect and test the working solution.


1. Create `day04.html` containing a **Course Pricing & Feature Comparison** table.
2. Include `<caption>`, `<thead>`, `<tbody>`, and `<tfoot>`.
3. Use `<th scope="col">` for column headers and `<th scope="row">` for feature names.
4. Use `colspan="2"` in a summary row inside `<tfoot>` (and test `rowspan="2"` on one grouped category cell).

---

## 4. Quick Self-Check

1. **What does `scope="col"` do on a `<th>` element?**  
   *Answer:* Tells assistive technology that the header applies to all cells below it in that column.
2. **Which tag provides an accessible title for an HTML table?**  
   *Answer:* `<caption>` (placed immediately inside `<table>`).

---

## 5. Interview Q&A

**Q:** *What makes an HTML data table accessible to screen reader users?*

> **Model Answer:**  
> "Using a descriptive `<caption>`, semantic `<thead>`/`<tbody>` sections, proper `<th>` elements (never styled `<td>`s) with `scope="col"` or `scope="row"` attributes, and avoiding overly nested `colspan`/`rowspan` structures where simpler tables work."
