# Day 2: Box Model (`border-box`), Units (`rem`, `clamp()`) & Typography

**Level:** Beginner · **Estimated Time:** 60–90 mins

## 1. Concept Guide (From Scratch)
Every HTML element is a rectangular box with 4 layers: **Content → Padding → Border → Margin**.
- **`box-sizing: content-box` (Default trap!):** `width: 300px` + `padding: 20px` + `border: 2px` = **`344px` total**!
- **`box-sizing: border-box` (Universal Reset):** `width: 300px` **stays `300px`** (padding and border fit inside).
```css
*, *::before, *::after { box-sizing: border-box; }
```
### Modern CSS Units
- **`rem`:** Relative to root `<html>` font size (default `16px`, so `1.5rem = 24px`). Scales cleanly with user accessibility zoom!
- **`em`:** Relative to the element's own/parent font size.
- **`vw` / `vh` / `dvh`:** Viewport width/height (`dvh` avoids mobile address-bar jump).
- **`clamp(min, preferred, max)`:** Fluid typography without media queries (`font-size: clamp(1.25rem, 2.5vw, 2.25rem);`).

## 2. Common Beginner Mistakes
1. **Forgetting `*, *::before, *::after { box-sizing: border-box; }`:** Causes unexpected horizontal scrollbars.
2. **Setting `font-size: 14px` everywhere:** Breaks user browser font-size preferences; use `rem`.

## 3. Hands-On Practice
> **Runnable Lab:** [`labs/day-02/index.html`](../labs/day-02/index.html) ([Lab Guide](../labs/day-02/README.md))
1. Compare `content-box` vs. `border-box` side-by-side and test `clamp()` fluid headings by resizing your browser.

## 4. Quick Self-Check
1. **With `border-box`, what is the total rendered width of a `200px` box with `20px` padding?** *Answer:* `200px`.
2. **Why prefer `rem` over `px` for `font-size`?** *Answer:* Respects user browser accessibility zoom settings.

## 5. Interview Q&A
**Q:** *Explain the difference between `content-box` and `border-box`, and what margin collapse is.*  
> **Model Answer:** "`content-box` adds padding and border outside the declared `width/height`, whereas `border-box` includes them inside. Margin collapse occurs when two adjacent vertical margins (`margin-bottom` and `margin-top`) merge into the larger of the two instead of adding together."
