# Day 9: Browser Memory & Templates — `localStorage`, `<template>`, `data-*` & Drag-Drop

**Level:** Advanced · **Estimated Reading & Practice:** 60–90 mins  
**Prerequisites:** [Day 8](./day-08.md)

---

## 1. Remembering Data Without a Backend Server

Normally, refreshing a browser tab wipes all JavaScript variables. HTML5 gives you built-in **Web Storage**:
- **`localStorage`:** Saves key-value strings (~5–10 MB) on the user's device **even after closing the browser** (great for themes, study progress, draft notes). *Use `JSON.stringify` / `JSON.parse` for arrays and objects!*
- **`sessionStorage`:** Same API, **but** cleared automatically when that browser tab closes.

### Two Clean HTML5 Helpers for Dynamic UIs
- **`<template>`:** An invisible cookie-cutter! Put reusable HTML markup inside `<template>`—the browser parses it but doesn't display it or run it until JS clones it (`tpl.content.cloneNode(true)`).
- **`data-*` Attributes:** Store custom metadata cleanly on HTML tags (`<li data-status="open">`) and read it in JS via `el.dataset.status`.

---

## 2. Interactive Check: Predict the Result!

**Puzzle 1:** A developer runs `localStorage.setItem("tasks", ["Learn HTML5"]);` without `JSON.stringify`. What gets saved?
<details>
<summary><strong>Click to reveal answer</strong></summary>

`localStorage` only stores **strings**, so JS converts the array to `"Learn HTML5"` (and an object `{a:1}` becomes `"[object Object]"`!). Always wrap with `JSON.stringify(...)` on save and `JSON.parse(...)` on load.

</details>

---

## 3. Next Step: Hands-On Lab

Build a persistent task list using `localStorage`, `<template>`, and XSS-safe `.textContent` in:  
→ **[Lab 9: Browser APIs & Storage](../labs/day-09/README.md)** ([Open `index.html`](../labs/day-09/index.html))

---

## 4. Interview Q&A

**Q:** *Compare `localStorage`, `sessionStorage`, and `Cookies` for storing client-side state.*  
> **Model Answer:** "`localStorage` (~5–10MB) persists across browser restarts and is never sent with HTTP requests. `sessionStorage` (~5MB) is scoped to one tab and cleared on close. Cookies (~4KB) are sent automatically with matching HTTP requests and support `HttpOnly` + `Secure` flags, making `HttpOnly` cookies safer for authentication tokens."
