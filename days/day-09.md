# Day 9: Browser APIs (`localStorage`, Geolocation, Drag & Drop, `data-*`, `<template>`)

**Level:** Advanced  
**Estimated Time:** 60–90 mins  
**Prerequisites:** Day 8 completed

---

## 1. Concept Guide (From Scratch)

Modern HTML5 isn't just static tags—browsers expose built-in APIs that eliminate the need for heavy libraries:

1. **Web Storage (`localStorage` vs. `sessionStorage`):**
   - `localStorage`: Persists across browser restarts (~5–10 MB per origin, string key-value pairs—use `JSON.stringify` / `JSON.parse`).
   - `sessionStorage`: Cleared automatically when the tab closes.
   - *(Security Note: Never store auth tokens/secrets in `localStorage` if XSS is a risk!)*
2. **`data-*` Custom Attributes:** Attach clean metadata to HTML elements (`<li data-priority="high">`) and read it in JS via `el.dataset.priority`.
3. **`<template>` Element:** Holds inert HTML markup that the browser doesn't render until JavaScript clones it (`template.content.cloneNode(true)`).
4. **Native Drag & Drop API:** Add `draggable="true"` and listen to `dragstart`, `dragover` (`e.preventDefault()`), and `drop`.
5. **Geolocation API:** `navigator.geolocation.getCurrentPosition(success, error)` (requires HTTPS or `localhost` + user permission).

---

## 2. Common Beginner Mistakes to Avoid

1. **Forgetting `e.preventDefault()` inside `dragover`:** By default, browsers block dropping onto elements—`drop` will never fire unless `dragover` calls `e.preventDefault()`!
2. **Storing objects in `localStorage` without `JSON.stringify`:** `localStorage.setItem("user", obj)` stores `"[object Object]"`.

---

## 3. Hands-On Practice

> **Runnable Lab File:** Open [labs/day-09/index.html](../labs/day-09/index.html) in your browser to inspect and test the working solution.


1. Create `day09.html` for a **Persistent Task List** using `<template>` + `localStorage` + `data-*`:
   ```html
   <input id="taskInput" placeholder="New task..." />
   <button id="addBtn">Add</button>
   <ul id="taskList"></ul>

   <template id="taskTpl">
     <li draggable="true" data-status="open">
       <span class="txt"></span>
     </li>
   </template>
   ```
2. Write a small `<script>` that clones `#taskTpl`, sets `.txt`, saves the array to `localStorage.setItem("tasks", JSON.stringify(tasks))`, and reloads saved tasks on page load.
3. Refresh the page and verify your tasks persist!

---

## 4. Quick Self-Check

1. **What is the difference between `localStorage` and `sessionStorage`?**  
   *Answer:* `localStorage` persists after closing the browser; `sessionStorage` is scoped to a single tab and cleared when the tab closes.
2. **What does `<template>` do before JavaScript clones it?**  
   *Answer:* Its contents are parsed by the browser but stay inert (not rendered, scripts don't run, images don't load) until cloned into the DOM.

---

## 5. Interview Q&A

**Q:** *Compare `localStorage`, `sessionStorage`, and `Cookies` for storing client-side state.*

> **Model Answer:**  
> "`localStorage` (~5–10MB) persists across sessions and is never sent automatically with HTTP requests. `sessionStorage` (~5MB) is isolated per browser tab and cleared on tab close. Cookies (~4KB) are sent automatically with every matching HTTP request and support `HttpOnly` + `Secure` flags, making `HttpOnly` cookies safer for session authentication."
