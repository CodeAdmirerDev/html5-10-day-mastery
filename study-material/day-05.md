# Day 5: Ending `<div>`-Soup — Semantic Landmarks, `<details>` & `<dialog>`

**Level:** Intermediate · **Estimated Reading & Practice:** 60–90 mins  
**Prerequisites:** [Day 4](./day-04.md)

---

## 1. Why Semantic HTML5 Exists

A `<div>` is an empty, meaningless box. If a whole page is built out of `<div class="top">`, `<div class="menu">`, and `<div class="bottom">`, screen readers and search engines have no idea which part is navigation vs. main content.

**Semantic HTML5 tags** give every region a clear job (**ARIA Landmarks**):
- **`<header>`:** Top banner of the page or an article.
- **`<nav>`:** Primary navigation links.
- **`<main>`:** The unique central content (**only ONE visible `<main>` per page!**).
- **`<article>`:** Self-contained content that makes sense on its own (blog post, news card).
- **`<section>`:** A thematic group of content (usually with a heading).
- **`<aside>`:** Sidebar / related content.
- **`<footer>`:** Copyright, author, and footer links.

### Zero-JS Accordions & Native Modals
- **`<details>` + `<summary>`:** Built-in expandable FAQ accordion—works with **zero JavaScript**!
- **`<dialog>`:** Built-in accessible modal popup (`.showModal()` dims the background with `::backdrop` and automatically closes on **`Esc`**!).

---

## 2. Interactive Check: Predict the Result!

**Puzzle 1:** How many visible `<main>` elements should a single HTML page contain?
<details>
<summary><strong>Click to reveal answer</strong></summary>

**Exactly ONE!** Having multiple visible `<main>` landmarks confuses screen reader *"Jump to main content"* shortcuts.

</details>

---

## 3. Next Step: Hands-On Lab

Test semantic landmarks, `<details>` accordions, and `<dialog>` `Esc` dismissal in:  
→ **[Lab 5: Semantic Landmarks & Native Dialog](../labs/day-05/README.md)** ([Open `index.html`](../labs/day-05/index.html))

---

## 4. Interview Q&A

**Q:** *Why does semantic HTML5 matter for SEO, accessibility, and maintainability compared to using `<div>` everywhere?*  
> **Model Answer:** "Semantic landmarks (`<header>`, `<nav>`, `<main>`, `<article>`) let screen reader users jump directly between page regions, help search engines understand content hierarchy, and make code self-documenting."
