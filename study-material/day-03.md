# Day 3: Media & Embeds (`img`, `picture`, `audio`, `video`, `iframe`)

**Level:** Basic  
**Estimated Time:** 60–90 mins  
**Prerequisites:** Day 2 completed

---

## 1. Concept Guide (From Scratch)

### Images & Responsive Media
```html
<figure>
  <img
    src="hero-800.jpg"
    srcset="hero-400.jpg 400w, hero-800.jpg 800w"
    sizes="(max-width: 600px) 100vw, 800px"
    alt="Developer workspace with laptop and code editor"
    width="800"
    height="450"
    loading="lazy"
  />
  <figcaption>Modern front-end setup</figcaption>
</figure>
```
- **`alt`:** Mandatory! Describes the image for screen readers and displays if the image fails to load. (Use `alt=""` *only* for purely decorative images.)
- **`width` & `height`:** Prevent **Cumulative Layout Shift (CLS)** by reserving space before the image downloads.
- **`loading="lazy"`:** Defers off-screen images until the user scrolls near them.
- **`<picture>`:** Serves different image formats (e.g., `.webp`/`.avif` with `.jpg` fallback) or art-directed crops.

### Native Audio, Video & Sandboxed `<iframe>`
```html
<video controls width="640" preload="metadata" poster="thumb.jpg">
  <source src="intro.mp4" type="video/mp4" />
  <track src="captions.vtt" kind="captions" srclang="en" label="English" />
  Your browser does not support HTML5 video.
</video>

<iframe
  src="https://example.com/embed"
  title="Interactive Map"
  sandbox="allow-scripts allow-same-origin"
  loading="lazy"
></iframe>
```

---

## 2. Common Beginner Mistakes to Avoid

1. **Omitting `alt` or writing `alt="image.jpg"`:** Always write meaningful descriptions.
2. **Embedding third-party `<iframe>` without `title` or `sandbox`:** Screen readers need `title` to announce what the frame is, and `sandbox` restricts untrusted scripts/popups.

---

## 3. Hands-On Practice

> **Runnable Lab File:** Open [labs/day-03/index.html](../labs/day-03/index.html) in your browser to inspect and test the working solution.


1. Create `day03.html` with a `<figure>` containing an `<img>` (use a local image or `https://picsum.photos/800/450`), explicit `width`/`height`, `alt`, and `<figcaption>`.
2. Add a `<picture>` element with `<source media="(max-width: 600px)" srcset="...">` and a fallback `<img>`.
3. Add a `<video controls preload="metadata">` block (and a `<track>` caption tag) plus a `title`-labeled `<iframe>`.

---

## 4. Quick Self-Check

1. **Why should you include `width` and `height` attributes on `<img>` even if CSS resizes it?**  
   *Answer:* So the browser knows the aspect ratio upfront and avoids Layout Shift (CLS) while loading.
2. **What does `alt=""` tell a screen reader?**  
   *Answer:* That the image is purely decorative and should be skipped.

---

## 5. Interview Q&A

**Q:** *How do `srcset` and `<picture>` differ when implementing responsive images in HTML5?*

> **Model Answer:**  
> "`srcset` + `sizes` lets the browser pick the best resolution of the same image based on viewport width and DPR. `<picture>` gives the developer explicit control—allowing art direction (different crops for mobile vs. desktop) or serving modern formats like AVIF/WebP with a JPEG fallback."
