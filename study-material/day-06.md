# Day 6: Collecting User Input — Forms, `<label>`, `<datalist>` & Native Validation

**Level:** Intermediate · **Estimated Reading & Practice:** 60–90 mins  
**Prerequisites:** [Day 5](./day-05.md)

---

## 1. Why Accessible Forms & Native Validation Save Hours

Forms are how users sign up, search, and submit orders. Yet beginners often make two mistakes:
1. **Replacing `<label>` with `placeholder`:** As soon as the user types 1 letter, `placeholder` disappears—and screen readers often skip it! Always pair every `<input>` with **`<label for="id">`** (clicking the label even focuses the input!).
2. **Writing 50 lines of JavaScript for basic email/regex checks:** HTML5 validates `type="email"`, `required`, `minlength`, `min`/`max`, and `pattern="EMP-\d{4}"` natively before submit! *(Remember: always validate on the server too for security.)*

### `<select>` vs. `<datalist>`
- **`<select>`:** Strict dropdown—user *must* pick one of your options.
- **`<datalist>`:** Smart autocomplete suggestions attached to an `<input>`—user can pick a suggestion **or** type a custom value!

### Syntax Example
```html
<form>
  <fieldset>
    <legend>Profile</legend>
    <label for="email">Work Email</label>
    <input id="email" name="email" type="email" required autocomplete="email" />

    <label for="empId">Employee ID</label>
    <input id="empId" name="empId" type="text" pattern="EMP-\d{4}" title="Format: EMP-1234" required />
  </fieldset>
</form>
```

---

## 2. Interactive Check: Predict the Result!

**Puzzle 1:** You add `<input id="city" type="text" required />` inside a `<form>`, but forget `name="city"`. What happens when the form submits to a server?
<details>
<summary><strong>Click to reveal answer</strong></summary>

The browser **omits that input completely** from the submitted form payload! `id` is for `<label>` and CSS/JS, while **`name`** is the key sent in form submissions.

</details>

---

## 3. Next Step: Hands-On Lab

Test `pattern="EMP-\d{4}"`, `<datalist>`, and native validation tooltips in:  
→ **[Lab 6: HTML5 Forms & Validation](../labs/day-06/README.md)** ([Open `index.html`](../labs/day-06/index.html))

---

## 4. Interview Q&A

**Q:** *What is the difference between `<select>` and `<datalist>` in HTML5?*  
> **Model Answer:** "`<select>` restricts the user to choosing strictly from predefined options, whereas `<datalist>` provides autocomplete suggestions on a standard `<input>` while still allowing custom free-text entry."
