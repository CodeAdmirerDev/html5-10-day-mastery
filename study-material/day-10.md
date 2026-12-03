# Day 10: Shipping Production HTML5 — `defer`/`async`, SEO, Security & Capstone

**Level:** Advanced · **Estimated Reading & Practice:** 90 mins  
**Prerequisites:** [Days 1–9](./day-01.md) completed

---

## 1. Speed, Search Engines & Safety

1. **Non-Blocking Script Loading (`defer` vs. `async`):**
   - Plain `<script src="app.js">` in `<head>` **freezes HTML parsing** until the script downloads and runs!
   - **`<script defer src="app.js">`** downloads in the background and runs **in order** right after HTML finishes parsing. *(Best default!)*
   - **`<script async src="analytics.js">`** downloads in the background and runs **immediately** whenever ready (order not guaranteed—best for independent analytics).
2. **SEO & Social Previews (Open Graph):**
   - `<meta name="description" ...>`, `<link rel="canonical" ...>`, and `<meta property="og:title" ...>` control how Google and LinkedIn/Teams preview your page link.
3. **XSS Security Hygiene:**
   - Never render untrusted user input with `innerHTML`—always use **`textContent`**.

---

## 2. Interactive Check: Predict the Result!

**Puzzle 1:** You have `a.js` (defines helper functions) and `b.js` (calls those helpers). Both are in `<head>`. Should you use `async` or `defer`?
<details>
<summary><strong>Click to reveal answer</strong></summary>

Use **`defer`**! With `async`, if `b.js` finishes downloading before `a.js`, `b.js` runs first and crashes! `defer` guarantees `a.js` executes before `b.js`.

</details>

---

## 3. Day 10 Capstone Project

Combine all 10 days (SEO/Open Graph `<head>`, Skip Link, Semantic Landmarks, Accessible `<table>`, Inline `<svg>`, Persistent `localStorage` + `<template>` Notes, and Validated `<form>` + `<dialog>`) in:  
→ **[Lab 10 (Capstone): HTML5 Developer Hub](../labs/day-10/README.md)** ([Open `index.html`](../labs/day-10/index.html))

---

## 4. Final Interview Q&A

**Q:** *How does `<script defer>` improve First Contentful Paint (FCP) compared to a blocking `<script>` in `<head>`?*  
> **Model Answer:** "A blocking `<script>` pauses HTML parsing while the browser downloads and executes the file, delaying screen rendering. `defer` downloads the script in parallel without blocking HTML parsing and guarantees ordered execution right before `DOMContentLoaded`."
