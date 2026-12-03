# Day 7: Adaptive Components — Media Queries & `@container` Queries

**Level:** Advanced · **Estimated Reading & Practice:** 60–90 mins  
**Prerequisites:** [Day 6](./day-06.md)

---

## 1. Viewport Queries vs. Component Queries

For 15 years, responsive design used **`@media (min-width: 768px)`**—which asks: *"How wide is the ENTIRE browser window?"*

**The Problem:** Suppose you build a `.profile-card` component. On a desktop (`1400px` window), you drop one copy into a **narrow 240px sidebar** and another copy into the **wide 900px main area**. A `@media` query thinks both are on a huge desktop!

**The Modern Solution (`@container` Queries):**  
Ask *"How wide is my **parent container**?"* instead of the whole window!
1. Mark the parent wrapper with `container-type: inline-size;`.
2. Write `@container (min-width: 380px) { ... }`—now the *exact same component* stacks vertically in the sidebar and switches to a horizontal row in the main area!

### Syntax Example
```css
.card-wrapper { container-type: inline-size; }

.profile-card { display: flex; flex-direction: column; gap: 0.75rem; }

@container (min-width: 380px) {
  .profile-card { flex-direction: row; align-items: center; }
}
```

---

## 2. Interactive Check: Predict the Result!

**Puzzle 1:** You write `@container (min-width: 380px)` for `.profile-card`, but it never triggers even in a 900px main column. What did you forget?
<details>
<summary><strong>Click to reveal answer</strong></summary>

You forgot **`container-type: inline-size;`** on the parent wrapper! Without it, CSS doesn't know which ancestor is the size container.

</details>

---

## 3. Next Step: Hands-On Lab

See the exact same `.profile-card` adapt to a narrow sidebar vs. wide main column in:  
→ **[Lab 7: Container Queries](../labs/day-07/README.md)** ([Open `index.html`](../labs/day-07/index.html))

---

## 4. Interview Q&A

**Q:** *Why are CSS Container Queries a major breakthrough for reusable design-system components?*  
> **Model Answer:** "They decouple component responsiveness from the global viewport. A card or widget can live in a narrow sidebar, a modal, or a full-width grid and automatically adapt to its own container's available width."
