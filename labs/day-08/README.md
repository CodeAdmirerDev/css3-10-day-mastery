# Lab 8: CSS Variables, Dark/Light Theming & `:has()`

**Lesson Guide:** [Day 8](../../study-material/day-08.md) · **Lab File:** [`index.html`](./index.html)

## What You Are Learning
- Switching an entire theme at runtime using `:root` + `[data-theme="dark"]` CSS Custom Properties.
- Styling a parent `.panel` dynamically based on child input state using `:has(input:invalid)` and `:has(input:valid)` with zero JS!

## What to Test in DevTools
1. Click **Toggle Dark / Light Theme** and watch `data-theme` update on `<html>`.
2. Change `invalid-email` to `alice@company.com` and watch the parent `.panel` border turn from red to green automatically!
