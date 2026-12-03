# Day 7: Web Accessibility (WCAG, Keyboard Nav, Landmarks & ARIA)

**Level:** Intermediate  
**Estimated Time:** 60–90 mins  
**Prerequisites:** Day 6 completed

---

## 1. Concept Guide (From Scratch)

### What is Web Accessibility (a11y)?
Accessibility ensures people using **keyboards only**, **screen readers (NVDA/VoiceOver)**, or **high-contrast modes** can use your site equally. It follows **WCAG POUR** principles:
- **P**erceivable (`alt` text, captions, contrast)
- **O**perable (100% keyboard navigable via `Tab`, `Enter`, `Space`, `Esc`)
- **U**nderstandable (clear labels, error messages)
- **R**obust (valid semantic HTML + ARIA)

### The First Rule of ARIA
> **No ARIA is better than bad ARIA.** Always use native HTML elements (`<button>`, `<a href>`, `<nav>`) before reaching for `role="button"` + `tabindex="0"`.

### Essential ARIA Attributes When Native HTML Isn't Enough
- `aria-label="Close modal"`: Gives an icon-only `<button>✕</button>` an accessible name.
- `aria-expanded="false"`: Tells screen readers whether a custom dropdown/accordion is open or closed.
- `aria-live="polite"`: Announces dynamic status updates (like `"Saved!"` or `"3 results found"`) without moving keyboard focus.
- `tabindex="0"` vs. `tabindex="-1"`: `0` puts an element in natural Tab order; `-1` allows programmatic `.focus()` via JS; **avoid positive `tabindex="1"`+**.

---

## 2. Common Beginner Mistakes to Avoid

1. **Using `<div onclick="...">Submit</div>` instead of `<button type="button">`:** A `<div>` is not focusable via `Tab` and ignores `Enter`/`Space` keys.
2. **Hiding focus outlines (`outline: none`) without a replacement:** Keyboard users lose track of where they are on the page! Use `:focus-visible` in CSS instead.

---

## 3. Hands-On Practice

> **Runnable Lab File:** Open [labs/day-07/index.html](../labs/day-07/index.html) in your browser to inspect and test the working solution.


1. Create `day07.html` with a **"Skip to main content"** link (`<a href="#main" class="skip-link">Skip to main content</a>`) at the top of `<body>`.
2. Add a `<header>`, `<nav aria-label="Primary">`, `<main id="main">`, and `<footer>`.
3. Add an icon-only button `<button type="button" aria-label="Save note">💾</button>` and a `<div role="status" aria-live="polite" id="status"></div>` that updates text when clicked.
4. **Keyboard Audit:** Put your mouse aside and navigate the entire page using only `Tab`, `Shift+Tab`, and `Enter`/`Space`.

---

## 4. Quick Self-Check

1. **Why should you use `<button>` instead of `<div onclick="...">`?**  
   *Answer:* `<button>` gives built-in keyboard focus (`Tab`), `Enter`/`Space` activation, and screen reader button semantics for free.
2. **What does `aria-live="polite"` do?**  
   *Answer:* Instructs screen readers to announce dynamic text updates when the user is idle, without interrupting current speech.

---

## 5. Interview Q&A

**Q:** *What is the "First Rule of ARIA" and why does it matter?*

> **Model Answer:**  
> "The First Rule of ARIA is: if you can use a native semantic HTML element (`<button>`, `<nav>`, `<input>`) with the built-in behavior you need, do so instead of repurposing a `<div>` with ARIA roles. Native elements provide keyboard handling and accessibility tree semantics automatically, whereas custom ARIA requires manual keyboard event wiring."
