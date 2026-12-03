# Day 5: Semantic HTML5 & Layout (`header`, `nav`, `main`, `article`, `dialog`)

**Level:** Intermediate  
**Estimated Time:** 60–90 mins  
**Prerequisites:** Day 4 completed

---

## 1. Concept Guide (From Scratch)

### Ending "`<div>`-Soup" with Semantic Landmarks
A `<div>` has zero meaning. Semantic HTML5 tags describe the **role** of each region to browsers, search engines, and screen readers:

- **`<header>`:** Top banner or introductory header of a page or article.
- **`<nav>`:** Primary navigation links.
- **`<main>`:** The unique, central content of the page (only **one** visible `<main>` per page!).
- **`<article>`:** Self-contained, syndicatable content (a blog post, product card, forum comment).
- **`<section>`:** A thematic grouping of content (usually with its own `<h2>`/`<h3>`).
- **`<aside>`:** Tangentially related sidebar content (related links, glossary).
- **`<footer>`:** Copyright, author info, or footer links.

### Built-In Interactive HTML5 Elements (Zero JS Needed for `<details>`!)
```html
<details>
  <summary>Click to view HTML5 Semantic Checklist</summary>
  <p>Always use one &lt;main&gt; landmark and descriptive headings.</p>
</details>

<dialog id="welcomeModal">
  <h2>Welcome!</h2>
  <p>This is a native HTML5 &lt;dialog&gt; modal.</p>
  <button onclick="document.getElementById('welcomeModal').close()">Close</button>
</dialog>
<button onclick="document.getElementById('welcomeModal').showModal()">Open Modal</button>
```

---

## 2. Common Beginner Mistakes to Avoid

1. **Wrapping every single element in `<section>` instead of `<div>`:** Use `<section>` only when the block is a meaningful thematic section (typically with a heading). Use `<div>` for pure CSS layout wrappers.
2. **Putting `<nav>` inside `<footer>` for tiny copyright links:** Reserve `<nav>` for major navigation blocks.

---

## 3. Hands-On Practice

> **Runnable Lab File:** Open [labs/day-05/index.html](../labs/day-05/index.html) in your browser to inspect and test the working solution.


1. Create `day05.html` using a full semantic skeleton: `<header>` (with `<nav>`), `<main>` (containing 2 `<article>` posts and an `<aside>`), and `<footer>`.
2. Add an interactive FAQ accordion using 3 `<details>` + `<summary>` blocks (zero JavaScript!).
3. Add a native `<dialog>` modal triggered by a `<button>` calling `.showModal()` and closed with `.close()`.

---

## 4. Quick Self-Check

1. **How many visible `<main>` elements should a page have?**  
   *Answer:* Exactly **one**.
2. **What is the difference between `<article>` and `<section>`?**  
   *Answer:* `<article>` is self-contained and makes sense on its own (e.g., a blog post or news card); `<section>` groups related content within a page/article.

---

## 5. Interview Q&A

**Q:** *Why does semantic HTML5 matter for SEO, accessibility, and maintainability compared to using `<div>` everywhere?*

> **Model Answer:**  
> "Semantic elements (`<header>`, `<nav>`, `<main>`, `<article>`) create automatic **ARIA landmarks** so screen reader users can jump straight to main content or navigation. Search engines better understand content hierarchy, and developers can read the document structure at a glance without hunting through dozens of nested `<div class="...">` tags."
