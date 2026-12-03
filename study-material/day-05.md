# Day 5: 1D Layouts Made Easy — Modern Flexbox

**Level:** Intermediate · **Estimated Reading & Practice:** 60–90 mins  
**Prerequisites:** [Day 4](./day-04.md)

---

## 1. What Problem Does Flexbox Solve?

Before Flexbox, centering a button vertically or putting a logo on the left and links on the right required brittle `float: left` and `clearfix` hacks.

**Flexbox (`display: flex`)** is a **1-dimensional** layout system: it arranges items cleanly along **one axis at a time** (either a horizontal **row** or a vertical **column**):
- **Main Axis (`justify-content`):** Controls spacing along the direction items flow (`flex-start`, `center`, `space-between`).
- **Cross Axis (`align-items`):** Controls alignment perpendicular to the flow (`center`, `stretch`).
- **`gap: 1rem;`:** Adds clean spacing *between* items—no trailing margin hacks!
- **`flex-wrap: wrap;` + `flex: 1 1 220px;`:** Lets cards share space equally and wrap automatically when the screen shrinks.

### Syntax Example
```css
.navbar {
  display: flex;
  justify-content: space-between;
  align-items: center;
}
.cards {
  display: flex;
  flex-wrap: wrap;
  gap: 1rem;
}
.card { flex: 1 1 220px; }
```

---

## 2. Interactive Check: Predict the Result!

**Puzzle 1:** A flex container has `flex-direction: column;`. Which property centers items **horizontally** now?
<details>
<summary><strong>Click to reveal answer</strong></summary>

**`align-items: center;`**! When `flex-direction` switches to `column`, the **Main Axis** becomes vertical (`justify-content`) and the **Cross Axis** becomes horizontal (`align-items`).

</details>

---

## 3. Next Step: Hands-On Lab

Build a Flexbox navbar and wrapping card row in:  
→ **[Lab 5: Modern Flexbox Layouts](../labs/day-05/README.md)** ([Open `index.html`](../labs/day-05/index.html))

---

## 4. Interview Q&A

**Q:** *When should you choose Flexbox over CSS Grid?*  
> **Model Answer:** "Use **Flexbox** for 1-dimensional, content-driven layouts (navbars, button toolbars, centering) where items flow along a single row or column. Use **CSS Grid** for 2-dimensional layouts (page shells, card matrices) where both rows and columns must align."
