# Day 4: Positioning & Layering — `display`, `sticky`/`absolute` & `z-index`

**Level:** Intermediate · **Estimated Reading & Practice:** 60–90 mins  
**Prerequisites:** [Day 3](./day-03.md)

---

## 1. How Elements Flow (and Break Out of Flow)

By default, HTML flows top-to-bottom (`block` elements like `<div>`, `<p>`) and left-to-right (`inline` elements like `<span>`, `<a>`). Note: **`inline` elements ignore `width`, `height`, and top/bottom `margin`** (`inline-block` respects them!).

When you need a header to stay pinned or a `"NEW"` badge to float in the corner of a card, you use **`position`**:
- **`relative`:** Stays in normal flow, and—crucially—**becomes the anchor box** for `position: absolute` children inside it!
- **`absolute`:** Lifts out of normal flow and positions itself relative to its **nearest non-`static` ancestor** (or the whole viewport if none exists!).
- **`fixed`:** Pinned to the browser viewport even when scrolling.
- **`sticky`:** Scrolls normally until it hits `top: 0`, then sticks! *(Requires ancestors NOT to have `overflow: hidden`.)*

### Why `z-index: 9999` Sometimes Fails (Stacking Contexts!)
Think of a **Stacking Context** like a sealed folder on your desk: if Folder A has `z-index: 1` and Folder B has `z-index: 2`, **a paper inside Folder A with `z-index: 9999` can NEVER sit above Folder B!** Properties like `position + z-index`, `transform`, and `opacity < 1` create new stacking contexts.

### Syntax Example
```css
header { position: sticky; top: 0; z-index: 10; }
.card  { position: relative; }
.badge { position: absolute; top: -10px; right: 12px; }
```

---

## 2. Interactive Check: Predict the Result!

**Puzzle 1:** You put `position: absolute; top: 0; right: 0;` on `.badge` inside `.card`. Why might `.badge` jump to the top-right corner of the entire browser window instead of `.card`?
<details>
<summary><strong>Click to reveal answer</strong></summary>

Because you forgot **`position: relative;`** on `.card`! Without a positioned ancestor, `position: absolute` anchors to the viewport.

</details>

---

## 3. Next Step: Hands-On Lab

Test `sticky` headers and `relative`/`absolute` badges in:  
→ **[Lab 4: Positioning & `z-index`](../labs/day-04/README.md)** ([Open `index.html`](../labs/day-04/index.html))

---

## 4. Interview Q&A

**Q:** *Why might an element with `z-index: 9999` still render behind an element with `z-index: 2`?*  
> **Model Answer:** "They belong to separate **Stacking Contexts**. If the `9999` element is nested inside a parent that created a stacking context at `z-index: 1` (via `z-index`, `transform`, or `opacity < 1`), it is trapped within that parent's layer and cannot paint above a sibling stacking context at `z-index: 2`."
