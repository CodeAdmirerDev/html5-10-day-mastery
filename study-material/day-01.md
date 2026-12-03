# Day 1: HTML5 Skeleton, `<head>` Metadata, Headings & Paragraphs

**Level:** Basic  
**Estimated Time:** 60–90 mins

---

## 1. Concept Guide (From Scratch)

**HTML5 (HyperText Markup Language 5)** is the structural backbone of every web page. HTML tells the browser *what* content is (a heading, a paragraph, a button), while CSS handles *visual style* and JavaScript handles *behavior*.

### The Anatomy of a Valid HTML5 Document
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

- `<!DOCTYPE html>`: Tells the browser to render in **Standards Mode** (not legacy Quirks Mode).
- `<html lang="en">`: Declares the document language for screen readers and search engines.
- `<meta charset="UTF-8" />`: Supports all international characters and emojis cleanly.
- `<meta name="viewport" ...>`: Makes the page scale properly on mobile screens.
- `<h1>` to `<h6>`: Six heading levels defining document hierarchy (**never** pick `<h3>` just for smaller text—use CSS for size!).

---

## 2. Common Beginner Mistakes to Avoid

1. **Omitting `<!DOCTYPE html>`:** Causes browsers to fall back to Quirks Mode, breaking layouts.
2. **Using multiple `<h1>` tags randomly or skipping levels (`<h1>` → `<h4>`):** Keep one primary `<h1>` per page and nest `<h2>`, `<h3>` in logical order.
3. **Using `<br><br>` for spacing:** `<br>` is for line breaks (like addresses or poems), not paragraph margins.

---

## 3. Hands-On Practice

> **Runnable Lab File:** Open [labs/day-01/index.html](../labs/day-01/index.html) in your browser to inspect and test the working solution.


1. Create a folder `html5-practice` and a file `day01.html`.
2. Type out the full HTML5 skeleton above (in VS Code, you can also type `!` + `Tab` to see Emmet generate it!).
3. Add an `<h1>` (your name), two `<h2>` sections (*About Me*, *My Goals*), and `<p>` paragraphs under each, plus an HTML comment `<!-- Personal profile section -->`.
4. Open `day01.html` in Chrome/Edge, right-click → **Inspect**, and inspect the live DOM tree.

---

## 4. Quick Self-Check

1. **What happens if you omit `<meta name="viewport" content="width=device-width, initial-scale=1.0" />`?**  
   *Answer:* Mobile browsers zoom out and render the page as a tiny desktop viewport.
2. **Why is `lang="en"` on `<html>` important?**  
   *Answer:* Screen readers use it to select the correct pronunciation engine, and search engines use it for language targeting.

---

## 5. Interview Q&A

**Q:** *What is the purpose of `<!DOCTYPE html>` in HTML5, and why is it shorter than older HTML4 doctypes?*

> **Model Answer:**  
> "`<!DOCTYPE html>` is an instruction (not an HTML tag) that tells the browser to render the page in Standards Mode rather than Quirks Mode. HTML5 is not SGML-based, so it no longer needs a DTD URL—making the doctype a single, simple declaration."
