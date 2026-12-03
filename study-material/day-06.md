# Day 6: Forms, Input Types & Native HTML5 Validation

**Level:** Intermediate  
**Estimated Time:** 60–90 mins  
**Prerequisites:** Day 5 completed

---

## 1. Concept Guide (From Scratch)

### Accessible Form Structure
Every `<input>` must have a matching `<label>` linked via `for="id"` (so clicking the label focuses the input, and screen readers announce it!). Group related controls (like radio buttons) inside `<fieldset>` + `<legend>`.

```html
<form action="/submit" method="post">
  <fieldset>
    <legend>Developer Registration</legend>

    <label for="email">Work Email:</label>
    <input id="email" name="email" type="email" required autocomplete="email" />

    <label for="role">Track:</label>
    <input id="role" name="role" list="tracks" required />
    <datalist id="tracks">
      <option value="Frontend Engineer" />
      <option value="Full-Stack Developer" />
      <option value="Solution Architect" />
    </datalist>

    <label for="code">Employee ID (EMP-1234):</label>
    <input id="code" name="code" type="text" pattern="EMP-\d{4}" title="Format: EMP-1234" required />

    <button type="submit">Register</button>
  </fieldset>
</form>
```

### Modern HTML5 Input Types & Validation Attributes
- **Types:** `email`, `url`, `tel`, `number`, `date`, `range`, `color`, `search`, `file` (with `accept=".pdf,.png"`).
- **Validation Attributes (Zero JS!):** `required`, `minlength` / `maxlength`, `min` / `max`, `step`, `pattern="regex"`.
- **Important:** Client-side HTML5 validation improves UX, **never** security—always validate on the server too!

---

## 2. Common Beginner Mistakes to Avoid

1. **Using `placeholder` instead of `<label>`:** Placeholders disappear as soon as the user starts typing and fail accessibility audits. Always use `<label>`.
2. **Omitting the `name` attribute on inputs:** Without `name`, the browser will not include that field in the submitted form payload!

---

## 3. Hands-On Practice

> **Runnable Lab File:** Open [labs/day-06/index.html](../labs/day-06/index.html) in your browser to inspect and test the working solution.


1. Create `day06.html` with a `<form>` inside `<fieldset>` + `<legend>`.
2. Include `type="email"`, `type="date"`, `type="range"` (`min="1" max="10"`), a `<datalist>` autocomplete input, and a `pattern="EMP-\d{4}"` text field.
3. Try submitting empty or invalid values in the browser to see native HTML5 validation bubbles in action.

---

## 4. Quick Self-Check

1. **Why is `<label for="email">` better than using only `placeholder="Email"`?**  
   *Answer:* Labels stay visible while typing, expand the clickable hit area, and are announced reliably by screen readers.
2. **Does HTML5 `required` / `pattern` validation replace server-side validation?**  
   *Answer:* No—users can bypass browser validation via DevTools or `curl`.

---

## 5. Interview Q&A

**Q:** *What is the difference between `<select>` and `<datalist>` in HTML5?*

> **Model Answer:**  
> "`<select>` restricts the user to choosing strictly from a predefined dropdown list. `<datalist>` attaches autocomplete suggestions to an `<input>`, allowing the user to either pick a suggestion or type a custom value."
