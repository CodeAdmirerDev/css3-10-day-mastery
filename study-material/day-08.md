# Day 8: Live Design Tokens — CSS Variables, Theming & `:has()`/`:where()`

**Level:** Advanced · **Estimated Reading & Practice:** 60–90 mins  
**Prerequisites:** [Day 7](./day-07.md)

---

## 1. Why CSS Variables (`--var`) Replaced Sass Variables for Theming

Sass `$primary` variables disappear at build time—once compiled to CSS, the browser can't change them. **CSS Custom Properties (`--bg`, `--text`)** live inside the browser at runtime! That means toggling **one** attribute (`data-theme="dark"` on `<html>`) updates every color across 100 components instantly!

### Modern Selectors (`:is()`, `:where()`, `:has()`)
- **`:is(.card, .panel) h2`:** Groups selectors cleanly without repeating `h2`.
- **`:where(.card, .panel) h2`:** Same grouping, **zero specificity (`0,0,0`)**—so any class can override it effortlessly!
- **`:has()` ("The Parent Selector"):** Style a **parent** based on what's inside it! For example, turn a form panel's border red automatically whenever its `<input>` is `:invalid`—**zero JavaScript needed!**

### Syntax Example
```css
:root { --bg: #f8fafc; --text: #0f172a; }
[data-theme="dark"] { --bg: #0b1120; --text: #e2e8f0; }

.panel:has(input:invalid) { border-color: #ef4444; }
.panel:has(input:valid)   { border-color: #22c55e; }
```

---

## 2. Interactive Check: Predict the Result!

**Puzzle 1:** What is the specificity of `:where(#hero, .card) p`?
<details>
<summary><strong>Click to reveal answer</strong></summary>

**`0,0,1`** (just the `p`)! Everything inside `:where(...)` always has **0 specificity**, even `#hero`! (By contrast, `:is(#hero, .card) p` takes the highest specificity inside it: `1,0,1`.)

</details>

---

## 3. Next Step: Hands-On Lab

Test Dark/Light theme switching + `:has(input:invalid)` in:  
→ **[Lab 8: CSS Variables & `:has()`](../labs/day-08/README.md)** ([Open `index.html`](../labs/day-08/index.html))

---

## 4. Interview Q&A

**Q:** *Why do CSS Custom Properties (`--color`) beat preprocessor variables (`$color`) for Dark/Light theming?*  
> **Model Answer:** "Preprocessor variables are static at compile time. CSS Custom Properties live in the DOM, inherit through the cascade, and can be swapped dynamically at runtime by toggling a single `[data-theme='dark']` attribute or `@media (prefers-color-scheme: dark)`."
