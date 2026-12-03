# Day 8: CSS Variables, Dark/Light Theming & `:has()`/`:where()`

**Level:** Advanced · **Estimated Time:** 60–90 mins

## 1. Concept Guide (From Scratch)
- **CSS Custom Properties (`--var`):** Live at runtime in the browser (unlike Sass `$vars`), inherit down the DOM, and can be switched with one attribute (`[data-theme="dark"]`)!
```css
:root { --bg: #f8fafc; --text: #0f172a; --accent: #0284c7; }
[data-theme="dark"] { --bg: #0b1120; --text: #e2e8f0; --accent: #38bdf8; }
body { background: var(--bg); color: var(--text); }
```
- **Modern Pseudo-Classes:**
  - **`:is(.card, .panel) h2`:** Groups selectors cleanly (specificity = highest argument).
  - **`:where(.card, .panel) h2`:** Same grouping, **0 specificity** (amazing for base resets!).
  - **`:has()` (The "Parent Selector"!):** Style a parent if it contains a specific child (`.form-group:has(input:invalid) { border-color: red; }`).

## 2. Common Beginner Mistakes
1. **Declaring CSS variables inside `.box` when `<body>` needs them:** Put global design tokens in `:root`.

## 3. Hands-On Practice
> **Runnable Lab:** [`labs/day-08/index.html`](../labs/day-08/index.html) ([Lab Guide](../labs/day-08/README.md))
1. Build a live Dark/Light theme toggle using `[data-theme]` + CSS Variables, plus a `.field:has(input:invalid)` parent highlight with zero JS!

## 4. Quick Self-Check
1. **What is the specificity of `:where(#id, .cls)`?** *Answer:* `0,0,0` (always zero!).
2. **What makes `:has()` unique in CSS?** *Answer:* It allows styling a parent element based on its children's state or presence.

## 5. Interview Q&A
**Q:** *Why do CSS Custom Properties (`--color`) beat preprocessor variables (`$color`) for theming?*  
> **Model Answer:** "Preprocessor variables compile away to static values at build time. CSS Custom Properties exist in the live DOM, respect the cascade, and let you switch entire Dark/Light themes at runtime by toggling a single `data-theme` attribute."
