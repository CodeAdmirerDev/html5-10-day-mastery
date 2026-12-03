# Day 8: Drawing in the Browser — Inline `<svg>` vs. HTML5 `<canvas>`

**Level:** Advanced · **Estimated Reading & Practice:** 60–90 mins  
**Prerequisites:** [Day 7](./day-07.md)

---

## 1. Vector Shapes vs. Pixel Painting (Plain-English Intuition)

HTML5 gives you two completely different drawing engines:
1. **Inline `<svg>` (Scalable Vector Graphics) — "Math-Based DOM Shapes":**  
   Think of `<svg>` like **blueprint instructions** (*"Draw a circle of radius 50 at center 60,60"*). Every `<circle>` or `<path>` is a real DOM node—so it stays **razor-sharp at 500% zoom**, can be styled with CSS, and supports `:hover` / `click`!
2. **`<canvas>` — "A Digital Etch-A-Sketch / Paint Canvas":**  
   Think of `<canvas>` like a **grid of pixels**. JavaScript paints shapes onto it (`ctx.fillRect(...)`), and once painted, the browser forgets they were separate shapes—no DOM nodes! That makes `<canvas>` blazingly fast for **60fps games, image filters, or 50,000-point scatter plots**.

### Syntax Example
```html
<!-- Vector SVG -->
<svg width="120" height="120" viewBox="0 0 120 120" role="img" aria-label="Progress Ring">
  <circle cx="60" cy="60" r="50" fill="none" stroke="#0284c7" stroke-width="10" />
</svg>

<!-- Pixel Canvas -->
<canvas id="board" width="300" height="150" aria-label="2D Canvas"></canvas>
```

---

## 2. Interactive Check: Predict the Result!

**Puzzle 1:** You need crisp company logos and 20 interactive map icons that change color on CSS `:hover`. Should you use `<svg>` or `<canvas>`?
<details>
<summary><strong>Click to reveal answer</strong></summary>

**`<svg>`!** Icons and logos need infinite vector sharpness and individual DOM elements for CSS `:hover` and accessibility.

</details>

---

## 3. Next Step: Hands-On Lab

Zoom to 300% and compare `<svg>` sharpness vs. `<canvas>` pixels in:  
→ **[Lab 8: Inline `<svg>` vs. `<canvas>`](../labs/day-08/README.md)** ([Open `index.html`](../labs/day-08/index.html))

---

## 4. Interview Q&A

**Q:** *Compare SVG and HTML5 Canvas—how do you decide which one to use?*  
> **Model Answer:** "SVG is retained-mode vector graphics in the DOM: infinitely scalable, CSS-styleable, and accessible—best for icons, logos, and standard charts. Canvas is immediate-mode pixel rendering via JS: best for 60fps games, video/image manipulation, or massive datasets (>10k points) where thousands of SVG DOM nodes would slow down the browser."
