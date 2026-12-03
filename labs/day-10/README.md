# Lab 10 (Capstone): Complete Semantic, Accessible, Interactive HTML5 Hub

**Lesson Guide:** [Day 10 — Performance, SEO, Security & Capstone](../../study-material/day-10.md)  
**Lab File:** [`index.html`](./index.html)

## What You Are Learning
- Combining all 10 days into one production-style HTML5 page:
  - SEO & Open Graph `<meta>` tags
  - Skip link + `<header>`, `<nav>`, `<main>`, `<article>`, `<section>`, `<footer>` landmarks
  - Accessible `<table>` with `<caption>` and `<th scope>`
  - Inline `<svg>` logo
  - Persistent `localStorage` + `<template>` Quick Notes widget (`textContent` XSS-safe)
  - Native validated `<form>` triggering a `<dialog>` confirmation modal

## How to Run & What to Test
1. Open `index.html` in your browser.
2. Test keyboard navigation (`Tab` from top to bottom), add a Quick Note and refresh (`F5`), and submit the Contact Form to trigger the `<dialog>` modal.
3. Run **Lighthouse** in Chrome DevTools (`F12 → Lighthouse → Accessibility & SEO`) to see how clean semantic HTML5 scores!
