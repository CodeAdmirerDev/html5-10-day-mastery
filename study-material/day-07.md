# Day 7: Building for Everyone — Web Accessibility (WCAG, Keyboard & ARIA)

**Level:** Intermediate · **Estimated Reading & Practice:** 60–90 mins  
**Prerequisites:** [Day 6](./day-06.md)

---

## 1. What is Web Accessibility (a11y) & Why Does It Matter?

Accessibility ensures people navigating with **only a keyboard (`Tab`, `Enter`, `Esc`)** or a **screen reader (NVDA, VoiceOver)** can use your app just as easily as mouse users. It follows the 4 **WCAG POUR** principles:
- **P**erceivable (`alt` text, contrast, captions)
- **O**perable (100% keyboard reachable, visible focus ring)
- **U**nderstandable (clear `<label>`s and error messages)
- **R**obust (valid semantic HTML + ARIA)

### The First Rule of ARIA
> **No ARIA is better than bad ARIA.**  
If a native HTML `<button>` already exists, use `<button>`—never build `<div onclick="...">Save</div>` and try to patch it with `role="button"`!

### 3 Essential ARIA Attributes When Native HTML Isn't Enough
1. **`aria-label="Save progress"`:** Gives an icon-only button (`<button>💾</button>`) a spoken name.
2. **`aria-expanded="false"`:** Tells screen readers whether a custom accordion/menu is open or closed.
3. **`aria-live="polite"`:** Announces dynamic status updates (`"Saved!"`) to screen readers without stealing keyboard focus.

---

## 2. Interactive Check: Predict the Result!

**Puzzle 1:** A developer puts `outline: none;` on `button:focus` because they dislike the blue focus ring. Who gets hurt?
<details>
<summary><strong>Click to reveal answer</strong></summary>

**Every keyboard-only user!** Without a visible focus indicator, pressing `Tab` leaves them completely blind to where they are on the page. Always use **`:focus-visible`** in CSS so keyboard users see a crisp focus ring while mouse clicks stay clean.

</details>

---

## 3. Next Step: Hands-On Lab

Put your mouse aside and test `Tab` navigation, skip links, and `aria-live` in:  
→ **[Lab 7: Keyboard Nav & ARIA Live Regions](../labs/day-07/README.md)** ([Open `index.html`](../labs/day-07/index.html))

---

## 4. Interview Q&A

**Q:** *What is the "First Rule of ARIA" and why does it matter?*  
> **Model Answer:** "Use native semantic HTML elements (`<button>`, `<nav>`, `<input>`) whenever possible instead of repurposing `<div>`s with ARIA roles. Native elements provide keyboard support and accessibility tree semantics automatically, whereas custom ARIA requires manual keyboard event wiring."
