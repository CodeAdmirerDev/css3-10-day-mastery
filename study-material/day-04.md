# Day 4: `display`, Positioning (`sticky`/`fixed`) & Stacking Context (`z-index`)

**Level:** Intermediate · **Estimated Time:** 60–90 mins

## 1. Concept Guide (From Scratch)
- **`display`:** `block` (full width, stacks vertically), `inline` (flows with text, ignores `width`/`height`/`margin-top`), `inline-block` (flows inline, respects `width`/`height`), `none` (removed from layout).
- **`position`:**
  - `static` (default), `relative` (offset from self, **creates anchor for `absolute` children**), `absolute` (positioned relative to nearest non-`static` ancestor), `fixed` (pinned to viewport), `sticky` (scrolls until `top: 0` threshold, then sticks!).
- **Stacking Context (`z-index`):** `z-index` ONLY works on positioned elements (or flex/grid items). Properties like `transform`, `opacity < 1`, or `position: relative; z-index: 1` create a **new stacking context**—children cannot escape above a parent's stacking context!

## 2. Common Beginner Mistakes
1. **Setting `z-index: 99999` when a dropdown hides behind a sibling:** Usually the parent has `overflow: hidden` or a lower `z-index` stacking context!
2. **Using `position: sticky` inside a parent with `overflow: hidden`:** Breaks sticky behavior (`overflow: clip` or visible is required).

## 3. Hands-On Practice
> **Runnable Lab:** [`labs/day-04/index.html`](../labs/day-04/index.html) ([Lab Guide](../labs/day-04/README.md))
1. Build a `position: sticky` header, a card with an `absolute` `"NEW"` badge anchored to a `relative` card, and inspect `z-index` layering.

## 4. Quick Self-Check
1. **What does `position: absolute` anchor to if no ancestor has `relative`/`absolute`/`fixed`?** *Answer:* The initial containing block (viewport).
2. **Why does `position: sticky` fail if an ancestor has `overflow: hidden`?** *Answer:* `overflow: hidden` creates a scroll container that traps the sticky element.

## 5. Interview Q&A
**Q:** *Why might an element with `z-index: 9999` still appear behind an element with `z-index: 2`?*  
> **Model Answer:** "They belong to different **Stacking Contexts**. If the `9999` element is inside a parent with `z-index: 1` (or `transform`/`opacity < 1`), it can never rise above a sibling context at `z-index: 2`."
