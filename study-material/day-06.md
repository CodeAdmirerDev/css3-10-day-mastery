# Day 6: CSS Grid Mastery (`fr`, `minmax()`, `grid-template-areas`)

**Level:** Intermediate · **Estimated Time:** 60–90 mins

## 1. Concept Guide (From Scratch)
**CSS Grid** is a **2-dimensional** layout system controlling **rows and columns simultaneously**.
- **`fr` unit:** Fraction of remaining free space (`grid-template-columns: 240px 1fr;`).
- **Zero-Media-Query Responsive Grid:**
```css
.grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
  gap: 1rem;
}
```
- **`grid-template-areas`:** Visual ASCII-map page layouts (`"header header" "sidebar main" "footer footer"`).

## 2. Common Beginner Mistakes
1. **Using `100vw` or fixed `px` columns inside Grid:** Causes horizontal overflow; use `fr` and `minmax(min, 1fr)`.
2. **Confusing `auto-fit` vs. `auto-fill`:** `auto-fit` collapses empty tracks so cards stretch to fill the row; `auto-fill` keeps empty track slots reserved.

## 3. Hands-On Practice
> **Runnable Lab:** [`labs/day-06/index.html`](../labs/day-06/index.html) ([Lab Guide](../labs/day-06/README.md))
1. Build a `grid-template-areas` page shell + an `auto-fit` `minmax(200px, 1fr)` card grid and inspect the **Grid Overlay** in DevTools.

## 4. Quick Self-Check
1. **What is the difference between `auto-fit` and `auto-fill`?** *Answer:* `auto-fit` collapses empty columns so items stretch; `auto-fill` preserves empty column tracks.
2. **What does `1fr` represent?** *Answer:* One fraction of the remaining available space in the grid container.

## 5. Interview Q&A
**Q:** *How do you build a responsive card grid in CSS Grid without writing any `@media` queries?*  
> **Model Answer:** "Use `display: grid; grid-template-columns: repeat(auto-fit, minmax(min(250px, 100%), 1fr)); gap: 1rem;`. Cards automatically wrap and resize fluidly across all screen widths."
