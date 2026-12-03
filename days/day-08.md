# Day 8: Graphics — Inline `<svg>` vs. HTML5 `<canvas>`

**Level:** Advanced  
**Estimated Time:** 60–90 mins  
**Prerequisites:** Day 7 completed

---

## 1. Concept Guide (From Scratch)

HTML5 gives you two completely different ways to draw graphics in the browser:

| Feature | `<svg>` (Scalable Vector Graphics) | `<canvas>` (2D / WebGL Bitmap) |
|---|---|---|
| **How It Works** | Vector XML nodes inside the **DOM** | Pixel-based drawing surface controlled by **JavaScript** |
| **Scaling** | Infinitely sharp at any zoom/Retina screen | Pixelates if scaled up without DPR adjustment |
| **Interactivity** | Each `<circle>` / `<path>` can have CSS `:hover` and JS `click` listeners | No DOM nodes—you must track `(x, y)` hit-testing in JS |
| **Best Used For** | Icons, logos, simple charts, diagrams | Games, real-time particle/video effects, >10,000-point data plots |

### Inline `<svg>` Example
```html
<svg width="120" height="120" viewBox="0 0 120 120" role="img" aria-label="Progress Ring">
  <circle cx="60" cy="60" r="50" fill="none" stroke="#e2e8f0" stroke-width="10" />
  <circle cx="60" cy="60" r="50" fill="none" stroke="#0284c7" stroke-width="10"
          stroke-dasharray="314" stroke-dashoffset="78" />
</svg>
```

### `<canvas>` 2D Context Example
```html
<canvas id="board" width="300" height="150" aria-label="Simple 2D Canvas">
  Your browser does not support HTML5 Canvas.
</canvas>
<script>
  const ctx = document.getElementById("board").getContext("2d");
  ctx.fillStyle = "#0284c7";
  ctx.fillRect(20, 20, 120, 60);
  ctx.fillStyle = "#ffffff";
  ctx.font = "16px sans-serif";
  ctx.fillText("HTML5 Canvas", 30, 55);
</script>
```

---

## 2. Common Beginner Mistakes to Avoid

1. **Using `<canvas>` for UI icons or logos:** Use `<svg>` so icons stay crisp on 4K/Retina screens and can be styled with CSS `currentColor`.
2. **Resizing `<canvas>` with CSS `width`/`height` instead of HTML attributes:** Resizing `<canvas>` via CSS stretches pixels like a blurry JPEG; set `width` and `height` attributes directly.

---

## 3. Hands-On Practice

> **Runnable Lab File:** Open [labs/day-08/index.html](../labs/day-08/index.html) in your browser to inspect and test the working solution.


1. Create `day08.html` containing:
   - An inline `<svg>` badge/progress ring (`viewBox="0 0 120 120"`, `role="img"`, `aria-label`).
   - A `<canvas width="400" height="200">` drawing a rectangle, a circle (`ctx.arc`), and text using JavaScript.
2. Zoom the browser to `200%` (`Ctrl + +`) and compare the crispness of `<svg>` vs. `<canvas>`!

---

## 4. Quick Self-Check

1. **Which graphics element puts shapes directly into the DOM so CSS `:hover` works on individual shapes?**  
   *Answer:* `<svg>`.
2. **When should you choose `<canvas>` over `<svg>`?**  
   *Answer:* High-frame-rate games, pixel manipulation, or rendering tens of thousands of data points where thousands of SVG DOM nodes would slow down the browser.

---

## 5. Interview Q&A

**Q:** *Compare SVG and HTML5 Canvas—how do you decide which one to use in a production dashboard?*

> **Model Answer:**  
> "SVG is retained-mode vector graphics in the DOM: it scales infinitely, supports CSS styling, and makes accessibility and per-element click/hover handlers easy—ideal for icons, org charts, and standard business charts. Canvas is immediate-mode pixel rendering via JS: better for 60fps games, image filters, or massive scatter plots (>10k points) where DOM overhead would cause jank."
