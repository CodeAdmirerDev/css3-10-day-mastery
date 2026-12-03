# Day 6: 2D Layouts — CSS Grid Mastery (`fr`, `minmax()`, `grid-template-areas`)

**Level:** Intermediate · **Estimated Reading & Practice:** 60–90 mins  
**Prerequisites:** [Day 5](./day-05.md)

---

## 1. Why CSS Grid Exists (2D Control)

Flexbox is awesome for 1D rows, **but** when you want an entire page shell (Header across top, Sidebar on left, Main on right, Footer across bottom) OR a strict card matrix where columns line up cleanly across every row, **CSS Grid (`display: grid`)** is purpose-built for **2D layouts (rows AND columns together)**.

### 3 Grid Superpowers
1. **`fr` (Fraction Unit):** Automatically divides remaining free space (`grid-template-columns: 200px 1fr;` gives sidebar `200px` and main `100%` of what's left—no `calc(100% - 200px)` math!).
2. **`grid-template-areas`:** Draw your layout like an ASCII map right in CSS!
3. **Zero-Media-Query Responsive Grid (`auto-fit` + `minmax`):** Automatically adds or drops columns as the screen resizes!

### Syntax Example
```css
.shell {
  display: grid;
  grid-template-areas: "header header" "side main" "footer footer";
  grid-template-columns: 200px 1fr;
  gap: 1rem;
}

.cards {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
  gap: 1rem;
}
```

---

## 2. Interactive Check: Predict the Result!

**Puzzle 1:** You have 2 cards inside a wide 1200px container using `minmax(220px, 1fr)`. What is the difference between `auto-fit` and `auto-fill`?
<details>
<summary><strong>Click to reveal answer</strong></summary>

With **`auto-fit`**, empty tracks collapse to `0`, so your 2 cards stretch to fill the entire 1200px row (`600px` each). With **`auto-fill`**, the browser reserves empty invisible column tracks, keeping your 2 cards narrower on the left.

</details>

---

## 3. Next Step: Hands-On Lab

Inspect named Grid areas and responsive tracks in DevTools in:  
→ **[Lab 6: CSS Grid Mastery](../labs/day-06/README.md)** ([Open `index.html`](../labs/day-06/index.html))

---

## 4. Interview Q&A

**Q:** *How do you build a responsive card grid in CSS Grid without writing any `@media` queries?*  
> **Model Answer:** "Use `display: grid; grid-template-columns: repeat(auto-fit, minmax(min(240px, 100%), 1fr)); gap: 1rem;`. Tracks wrap and resize fluidly across all viewport widths."
