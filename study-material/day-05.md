# Day 5: Modern Flexbox Layouts (`gap`, Alignment, `flex: 1`)

**Level:** Intermediate · **Estimated Time:** 60–90 mins

## 1. Concept Guide (From Scratch)
**Flexbox** is a **1-dimensional** layout system (either a **row** OR a **column**).
- **Container properties:**
  - `display: flex;`
  - `flex-direction: row | column;`
  - `justify-content:` aligns along the **Main Axis** (`flex-start`, `center`, `space-between`).
  - `align-items:` aligns along the **Cross Axis** (`stretch`, `center`).
  - `flex-wrap: wrap;` allows items to wrap onto new lines.
  - `gap: 1rem;` adds clean spacing *between* items (no more `:last-child { margin-right: 0 }` hacks!).
- **Item properties:** `flex: 1` (`flex-grow: 1; flex-shrink: 1; flex-basis: 0%`) makes items share available space equally.

## 2. Common Beginner Mistakes
1. **Using `margin-right` on flex items instead of `gap`:** `gap` handles wrapping cleanly with zero trailing margin.
2. **Forgetting `min-width: 0` on a flex child with long text/code:** Flex items default to `min-width: auto`, which can cause overflow instead of ellipsis truncation.

## 3. Hands-On Practice
> **Runnable Lab:** [`labs/day-05/index.html`](../labs/day-05/index.html) ([Lab Guide](../labs/day-05/README.md))
1. Build a responsive navbar (`justify-content: space-between; align-items: center`) and a wrapping 3-card row using `gap` and `flex: 1 1 240px`.

## 4. Quick Self-Check
1. **Which property aligns flex items along the Cross Axis?** *Answer:* `align-items`.
2. **What does `flex: 1` expand to?** *Answer:* `flex-grow: 1; flex-shrink: 1; flex-basis: 0%`.

## 5. Interview Q&A
**Q:** *When should you choose Flexbox over CSS Grid?*  
> **Model Answer:** "Use **Flexbox** for 1-dimensional content-driven layouts (navbars, button groups, centering) where items flow along a single axis. Use **CSS Grid** for 2-dimensional layouts (page shells, card matrices) where rows and columns align simultaneously."
