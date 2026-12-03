# Day 10: Performance (`defer`/`async`), SEO/Open Graph, Security & Capstone

**Level:** Advanced  
**Estimated Time:** 90 mins  
**Prerequisites:** Days 1–9 completed

---

## 1. Concept Guide (Production-Ready HTML5)

### 1. Script Loading Performance (`defer` vs. `async`)
- **`<script src="app.js">` (Default):** Blocks HTML parsing while downloading and executing!
- **`<script defer src="app.js">` (Recommended):** Downloads in parallel and executes **in order** right after HTML parsing finishes (before `DOMContentLoaded`).
- **`<script async src="analytics.js">`:** Downloads in parallel and executes **immediately** when ready (order not guaranteed—best for independent analytics).

### 2. SEO & Social Sharing (Open Graph)
```html
<meta name="description" content="10-day HTML5 portfolio project" />
<link rel="canonical" href="https://example.com/" />
<meta property="og:title" content="Developer Portfolio" />
<meta property="og:description" content="Built with semantic, accessible HTML5." />
<meta property="og:type" content="website" />
```

### 3. Security Hygiene in HTML
- Never inject untrusted user input with `element.innerHTML = userText` (XSS vulnerability)—always use **`element.textContent`**.
- Use `rel="noopener noreferrer"` on `target="_blank"` links and `sandbox` on untrusted `<iframe>` embeds.

---

## 2. Day 10 Capstone Project:
> **Runnable Lab File:** Open [labs/day-10/index.html](../labs/day-10/index.html) in your browser to inspect and test the working solution.
 Build a Complete HTML5 Developer Hub

Create `capstone.html` combining everything from Days 1–10:
1. **Valid Head (Days 1 & 10):** `<!DOCTYPE html>`, `lang`, `charset`, `viewport`, `description`, Open Graph tags, and `<script defer>`.
2. **Semantic Landmarks (Days 2, 5 & 7):** Skip link, `<header>` + `<nav>`, `<main>` with `<article>` + `<aside>`, `<details>`/`<summary>`, and `<footer>`.
3. **Media & Table (Days 3 & 4):** Responsive `<figure>`/`<img>` with `alt` + `width`/`height`, and an accessible Skills `<table`> (`<caption>`, `<thead>`, `<th scope="col">`).
4. **Validated Form & Modal (Days 5 & 6):** Contact `<form>` with `<label>`, `type="email"`, `pattern`, and a native `<dialog>` confirmation modal.
5. **SVG & `localStorage` (Days 8 & 9):** Inline `<svg>` logo/badge and a persistent `localStorage` Quick Notes widget using `<template>` and `textContent`.

---

## 3. Quick Self-Check

1. **What is the difference between `<script defer>` and `<script async>`?**  
   *Answer:* `defer` preserves script order and runs after HTML parsing completes; `async` runs immediately upon download in unpredictable order.
2. **Why should you use `textContent` instead of `innerHTML` when displaying user input?**  
   *Answer:* `textContent` escapes HTML tags automatically, preventing Cross-Site Scripting (XSS) attacks.

---

## 4. Final Interview Q&A

**Q:** *How does `<script defer>` improve First Contentful Paint (FCP) compared to placing `<script>` in `<head>` without attributes?*

> **Model Answer:**  
> "A blocking `<script>` in `<head>` pauses HTML parsing while the browser fetches and executes the script, delaying rendering. Adding `defer` downloads the script in the background without blocking HTML parsing and guarantees ordered execution right before `DOMContentLoaded`."
