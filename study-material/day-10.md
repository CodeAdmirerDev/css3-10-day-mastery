# Day 10: Architecting Large CSS — `@layer`, BEM & SaaS Dashboard Capstone

**Level:** Expert · **Estimated Reading & Practice:** 90 mins  
**Prerequisites:** [Days 1–9](./day-01.md) completed

---

## 1. Why Large CSS Codebases Turn Messy (and How `@layer` + BEM Fix It)

In small 1-page sites, any CSS organization works. On a 50-person team—or when importing third-party UI libraries—styles collide and developers start adding `!important` everywhere.

### Two Expert Architecture Tools
1. **Cascade Layers (`@layer`):**  
   You declare explicit priority buckets at the top of your CSS:
   ```css
   @layer reset, base, components, utilities;
   ```
   **Later layers ALWAYS beat earlier layers—regardless of selector specificity!** A simple `.mt-4` in `@layer utilities` cleanly overrides a complex selector inside `@layer components` with **zero `!important`**!
2. **BEM Naming (`.block__element--modifier`):**  
   Names like `.card`, `.card__title`, `.card--featured` keep specificity flat (`0,1,0`) and tell any developer *exactly* which component a class belongs to.

---

## 2. Interactive Check: Predict the Result!

**Puzzle 1:** Given `@layer base, components;`, if `@layer base` has `#header .title { color: red; }` and `@layer components` has `.title { color: blue; }`, which color wins?
<details>
<summary><strong>Click to reveal answer</strong></summary>

**Blue!** In Cascade Layers, **layer order beats selector specificity**—`@layer components` comes after `@layer base`, so `.title` wins cleanly!

</details>

---

## 3. Day 10 Capstone Project

Put all 10 days together (`@layer`, BEM, `border-box`, `sticky` topbar, `auto-fit` Grid, `clamp()`, CSS Variables Dark/Light theme, `:focus-visible`, and `prefers-reduced-motion`) in:  
→ **[Lab 10 (Capstone): CSS3 SaaS Dashboard](../labs/day-10/README.md)** ([Open `index.html`](../labs/day-10/index.html))

---

## 4. Final Interview Q&A

**Q:** *How do `@layer` Cascade Layers help when integrating a third-party CSS library or design system?*  
> **Model Answer:** "You import third-party styles into a lower-priority `@layer vendor;` and place your own `@layer components, utilities;` afterward. Your team's styles always win predictably without specificity escalation or `!important` overrides."
