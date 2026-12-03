# Day 2: Meaning in Text, Lists (`ul`/`ol`/`dl`) & Safe Links

**Level:** Basic · **Estimated Reading & Practice:** 60–90 mins  
**Prerequisites:** [Day 1](./day-01.md)

---

## 1. Visual Looks vs. True Meaning

HTML isn't just about how text *looks*—it tells screen readers and search engines *what the text means*:
- **`<strong>` vs. `<b>`:** Both look bold, **but** `<strong>` tells assistive tech *"This is important!"* whereas `<b>` is purely decorative.
- **`<em>` vs. `<i>`:** Both look italic, **but** `<em>` adds spoken stress/emphasis.

### Choosing the Right List
1. **Unordered (`<ul>` + `<li>`):** Bullet list where order doesn't matter (navigation menus, feature bullets).
2. **Ordered (`<ol>` + `<li>`):** Numbered list where sequence matters (step-by-step instructions).
3. **Description (`<dl>`, `<dt>`, `<dd>`):** Term + Definition pairs (glossaries, FAQ metadata).

### Safe External Links (`target="_blank"`)
When opening an external website in a new tab with `target="_blank"`, older browsers let the new tab access your original page via `window.opener` (a security risk called **tabnabbing**). Always pair it with **`rel="noopener noreferrer"`**!

```html
<a href="https://developer.mozilla.org" target="_blank" rel="noopener noreferrer">
  MDN Web Docs
</a>
```

---

## 2. Interactive Check: Predict the Result!

**Puzzle 1:** Why is `<a href="/guide">Click here</a>` considered bad for accessibility?
<details>
<summary><strong>Click to reveal answer</strong></summary>

Screen reader users often pull up a list of all links on a page out of context. A list saying *"Click here, Click here, Click here"* gives zero clue where each link goes—write **`<a href="/guide">Read the HTML5 Guide</a>`** instead!

</details>

---

## 3. Next Step: Hands-On Lab

Practice `<ul>`, `<ol>`, `<dl>`, anchor jumps, and safe external links in:  
→ **[Lab 2: Lists & Safe Hyperlinks](../labs/day-02/README.md)** ([Open `index.html`](../labs/day-02/index.html))

---

## 4. Interview Q&A

**Q:** *Why should `rel="noopener noreferrer"` be added when using `target="_blank"`?*  
> **Model Answer:** "It prevents the newly opened tab from accessing `window.opener` (blocking reverse tabnabbing attacks) and omits the `Referer` header for user privacy."
