# Lab 6: HTML5 Forms & Native Constraint Validation

**Lesson Guide:** [Day 6 — Forms, Input Types & Validation](../../study-material/day-06.md)  
**Lab File:** [`index.html`](./index.html)

## What You Are Learning
- Pairing every `<input>` with an explicit `<label for="...">` and grouping fields with `<fieldset>` + `<legend>`.
- Using modern input types (`email`, `date`, `range`) and `<datalist>` autocomplete suggestions.
- Enforcing client-side rules with `required` and `pattern="EMP-\d{4}"` without writing regex JS.

## How to Run & What to Test
1. Open `index.html` in your browser.
2. Click **Submit Registration** while empty to observe native browser validation tooltips.
3. Type `1234` in **Employee ID** and submit—confirm it rejects until you enter `EMP-1234`.
4. Click into **Learning Track** to test `<datalist>` autocomplete suggestions while still allowing custom text.
