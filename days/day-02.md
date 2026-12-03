# Day 2: Text Semantics, Lists (`ul`/`ol`/`dl`) & Hyperlinks

**Level:** Basic  
**Estimated Time:** 60–90 mins  
**Prerequisites:** Day 1 completed

---

## 1. Concept Guide (From Scratch)

### Semantic Text Formatting (Meaning Over Looks)
- **`<strong>` vs. `<b>`:** `<strong>` signals **high importance** (screen readers emphasize it); `<b>` is purely visual bold.
- **`<em>` vs. `<i>`:** `<em>` signals **verbal stress/emphasis**; `<i>` is for technical terms or foreign phrases.
- **`<code>`, `<pre>`, `<mark>`, `<time datetime="2026-12-03">`:** Give machines and assistive tech exact context.

### The 3 HTML List Types
- **Unordered (`<ul>` + `<li>`):** Bullet points where order doesn't matter (navigation menus, feature lists).
- **Ordered (`<ol>` + `<li>`):** Numbered steps where sequence matters (recipes, setup steps).
- **Description (`<dl>`, `<dt>`, `<dd>`):** Key-value pairs, glossaries, or FAQ metadata.

### Hyperlinks (`<a>`)
```html
<!-- External link (secure new tab) -->
<a href="https://developer.mozilla.org" target="_blank" rel="noopener noreferrer">
  MDN Web Docs
</a>

<!-- Internal anchor jump -->
<a href="#contact">Jump to Contact</a>

<!-- Email / Phone -->
<a href="mailto:hello@example.com">Email Me</a>
```

---

## 2. Common Beginner Mistakes to Avoid

1. **Using `target="_blank"` without `rel="noopener noreferrer"`:** Older browsers exposed `window.opener` to the external tab (tabnabbing security risk). Always pair `target="_blank"` with `rel="noopener noreferrer"`.
2. **Writing `<a href="#">Click here</a>`:** Screen reader users often navigate by a list of links—`"Click here"` has zero context. Use descriptive link text like `"Read the HTML5 Guide"`.

---

## 3. Hands-On Practice

> **Runnable Lab File:** Open [labs/day-02/index.html](../labs/day-02/index.html) in your browser to inspect and test the working solution.


1. Create `day02.html` with a top navigation `<ul>` linking to 3 internal sections (`#skills`, `#roadmap`, `#resources`) via `id` attributes.
2. Under `#skills`, use a `<dl>` (`<dt>` Skill, `<dd>` Experience) and highlight one key skill with `<strong>` and `<em>`.
3. Under `#roadmap`, use an `<ol>` for your 3-step learning plan.
4. Under `#resources`, add 2 external links opening in a new tab safely with `target="_blank" rel="noopener noreferrer"`.

---

## 4. Quick Self-Check

1. **When should you use `<ol>` instead of `<ul>`?**  
   *Answer:* When the order of items matters (steps, rankings).
2. **What is the difference between `<strong>` and `<b>`?**  
   *Answer:* `<strong>` conveys semantic importance to assistive tech and search engines; `<b>` is purely stylistic.

---

## 5. Interview Q&A

**Q:** *Why should `rel="noopener noreferrer"` be added when using `target="_blank"` on external links?*

> **Model Answer:**  
> "Without `noopener`, the newly opened page can access `window.opener` and potentially redirect the original tab (reverse tabnabbing) or share the same process. Adding `noopener noreferrer` isolates the new tab's `window.opener` reference and omits the `Referer` header for privacy."
