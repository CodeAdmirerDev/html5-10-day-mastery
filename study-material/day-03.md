# Day 3: Images, Video & Embedded Pages (`img`, `picture`, `video`, `iframe`)

**Level:** Basic · **Estimated Reading & Practice:** 60–90 mins  
**Prerequisites:** [Day 2](./day-02.md)

---

## 1. Why Media Attributes Matter (Speed, Accessibility & Stability)

Putting `<img src="photo.jpg">` on a page works—until a blind user hears *"photo.jpg"*, a mobile user downloads a 5MB desktop image, or the page jumps downward when the image finally loads!

Modern HTML5 solves all three:
1. **`alt="..."`:** Describes the image for screen readers and displays if the image fails to load. *(Use `alt=""` ONLY for purely decorative icons so screen readers skip them.)*
2. **`width` & `height`:** Reserves the exact aspect-ratio box before downloading, preventing **Cumulative Layout Shift (CLS)**!
3. **`loading="lazy"`:** Waits to download off-screen images until the user scrolls near them.
4. **`<picture>`:** Serves smaller/cropped images on mobile (`<source media="(max-width: 600px)" ...>`) or modern formats like WebP/AVIF.
5. **Sandboxed `<iframe>`:** When embedding third-party pages, always add `title="..."` (for screen readers) and `sandbox="..."` (to block untrusted popups/scripts).

### Syntax Example
```html
<figure>
  <picture>
    <source media="(max-width: 600px)" srcset="hero-mobile.jpg" />
    <img src="hero-desktop.jpg" alt="Developer desk" width="800" height="450" loading="lazy" />
  </picture>
  <figcaption>Responsive workspace</figcaption>
</figure>
```

---

## 2. Interactive Check: Predict the Result!

**Puzzle 1:** If an icon is purely decorative (next to text that already says `"Save"`), should you write `alt="floppy disk icon"` or `alt=""`?
<details>
<summary><strong>Click to reveal answer</strong></summary>

Write **`alt=""`**! Otherwise, a screen reader announces *"floppy disk icon Save"*, adding noisy clutter.

</details>

---

## 3. Next Step: Hands-On Lab

Test `<picture>` mobile switching, `<video>`, and sandboxed `<iframe>` in:  
→ **[Lab 3: Responsive Media & Embeds](../labs/day-03/README.md)** ([Open `index.html`](../labs/day-03/index.html))

---

## 4. Interview Q&A

**Q:** *How do `srcset` and `<picture>` differ when implementing responsive images?*  
> **Model Answer:** "`srcset` + `sizes` lets the browser pick the best resolution of the same image based on screen width and pixel density. `<picture>` gives explicit developer control for art direction (different crops on mobile vs. desktop) or modern format fallbacks (AVIF/WebP → JPEG)."
