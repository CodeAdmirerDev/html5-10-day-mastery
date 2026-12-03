# Lab 7: Web Accessibility (Keyboard Navigation & ARIA Live Regions)

**Lesson Guide:** [Day 7 — Web Accessibility (WCAG & ARIA)](../../study-material/day-07.md)  
**Lab File:** [`index.html`](./index.html)

## What You Are Learning
- Adding a **"Skip to main content"** link that becomes visible on keyboard `Tab` focus.
- Using `:focus-visible` so keyboard users always see where focus is without cluttering mouse clicks.
- Using `aria-label` on icon buttons, `aria-live="polite"` for dynamic status announcements, and `aria-expanded` + `aria-controls` on custom accordions.

## How to Run & What to Test
1. Open `index.html` in your browser and **do not use your mouse**.
2. Press **`Tab`** once—confirm the **"Skip to main content"** link appears at the top. Press **`Enter`** to jump into `<main>`.
3. `Tab` to **Save Progress** and press **`Enter`** or **`Space`**—watch the live status timestamp appear.
4. `Tab` to **Toggle Keyboard Shortcuts**, press **`Enter`**, and inspect `aria-expanded` toggling between `"false"` and `"true"` in DevTools.
