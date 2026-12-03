# Day 1: What is HTML5 & How Browsers Read a Web Page

**Level:** Basic · **Estimated Reading & Practice:** 60–90 mins

---

## 1. What is HTML5? (Before Any Tags)

Imagine you are building a house:
- **HTML5 (HyperText Markup Language)** is the **blueprint and structure** (walls, doors, rooms, headings, paragraphs).
- **CSS3** is the **paint and interior design**.
- **JavaScript** is the **electricity and smart switches**.

When you open a `.html` file, your browser reads the **HTML tags** (like `<h1>` for main title or `<p>` for paragraph) and turns them into a live **Document Object Model (DOM)** tree on screen.

### Why Every HTML5 File Needs the `<head>` Skeleton
Before any visible content appears in `<body>`, the `<head>` gives the browser invisible instructions:
- `<!DOCTYPE html>`: Tells the browser *"Use modern HTML5 Standards Mode, not 1990s Quirks Mode!"*
- `<html lang="en">`: Tells screen readers and Google what language the page is in.
- `<meta charset="UTF-8" />`: Prevents broken `` symbols when displaying accents or emojis.
- `<meta name="viewport" content="width=device-width, initial-scale=1.0" />`: Stops mobile phones from zooming out to a tiny desktop view.

### Syntax Example
```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <meta name="description" content="My first valid HTML5 page" />
  <title>Day 1 — HTML5 Basics</title>
</head>
<body>
  <h1>Welcome to HTML5</h1>
  <p>This is my first structured web page.</p>
</body>
</html>
```

---

## 2. Interactive Check: Predict the Result!

**Puzzle 1:** A beginner skips `<h2>` and jumps from `<h1>` straight to `<h4>` because they want smaller text. Why is that a mistake?
<details>
<summary><strong>Click to reveal answer</strong></summary>

Headings (`<h1>`–`<h6>`) define **document outline hierarchy** for screen readers and SEO—not visual size! Screen reader users jump between `<h1> → <h2> → <h3>` like a table of contents. Always use CSS `font-size` to change text size.

</details>

---

## 3. Next Step: Hands-On Lab

Open and inspect a valid HTML5 skeleton in DevTools:  
→ **[Lab 1: Valid HTML5 Skeleton](../labs/day-01/README.md)** ([Open `index.html`](../labs/day-01/index.html))

---

## 4. Interview Q&A

**Q:** *What is the purpose of `<!DOCTYPE html>` in HTML5, and why is it shorter than older HTML4 doctypes?*  
> **Model Answer:** "`<!DOCTYPE html>` instructs the browser to render in Standards Mode rather than Quirks Mode. Because HTML5 is not SGML-based, it no longer requires a DTD URL, making the declaration short and simple."
