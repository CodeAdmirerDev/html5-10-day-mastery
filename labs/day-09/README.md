# Lab 9: Browser APIs (`localStorage`, `<template>` & `data-*`)

**Lesson Guide:** [Day 9 — Browser APIs & Storage](../../study-material/day-09.md)  
**Lab File:** [`index.html`](./index.html)

## What You Are Learning
- Persisting structured client-side arrays in `localStorage` using `JSON.stringify` and `JSON.parse`.
- Cloning inert HTML fragments cleanly with `<template>` and `template.content.cloneNode(true)`.
- Safely rendering user-entered text via `.textContent` (preventing XSS) instead of `.innerHTML`.

## How to Run & What to Test
1. Open `index.html` in your browser and add 2–3 study tasks.
2. **Refresh the page (`F5`)**—confirm your tasks persist from `localStorage`.
3. Open DevTools (`F12`) → **Application → Local Storage** to inspect the `html5_day9_tasks` JSON key.
4. Try typing `<script>alert(1)</script>` as a task—confirm it renders harmlessly as plain text thanks to `.textContent`!
