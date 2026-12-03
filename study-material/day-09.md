# Day 9: Transitions, `@keyframes`, `transform` & 60fps Performance

**Level:** Expert · **Estimated Time:** 60–90 mins

## 1. Concept Guide (From Scratch)
- **Transitions:** Smoothly animate state changes (`transition: transform 0.2s ease, opacity 0.2s ease;`).
- **`@keyframes`:** Multi-step continuous animations (`animation: pulse 1.5s infinite alternate;`).
- **60fps GPU Performance Rule:**
  - **Animate ONLY `transform` and `opacity`** (handled by the browser's **Compositor/GPU** with zero layout recalculation!).
  - **Avoid animating `width`, `height`, `top`, `left`, `margin`** (triggers expensive **Layout + Paint** on every frame, causing jank!).
- **Accessibility (`prefers-reduced-motion`):** Always respect users who get motion sickness:
```css
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after { animation-duration: 0.01ms !important; transition-duration: 0.01ms !important; }
}
```

## 2. Common Beginner Mistakes
1. **Using `transition: all 0.3s`:** Animates unintended layout properties. List explicit properties (`transform, opacity`).
2. **Leaving `will-change: transform` on 500 elements:** Wastes GPU memory; apply sparingly only to actively animating elements.

## 3. Hands-On Practice
> **Runnable Lab:** [`labs/day-09/index.html`](../labs/day-09/index.html) ([Lab Guide](../labs/day-09/README.md))
1. Build a GPU-accelerated hover card (`transform: translateY(-4px)`), a `@keyframes` loading badge, and a `prefers-reduced-motion` rule.

## 4. Quick Self-Check
1. **Which two CSS properties can animate on the GPU compositor without triggering Layout/Paint?** *Answer:* `transform` and `opacity`.
2. **Why add `@media (prefers-reduced-motion: reduce)`?** *Answer:* To disable/minimize motion for users with vestibular disorders.

## 5. Interview Q&A
**Q:** *Why is `transform: translateX(100px)` much faster than animating `left: 100px`?*  
> **Model Answer:** "Animating `left` triggers Layout and Paint recalculations on the CPU every frame. `transform` runs on the GPU compositor layer, skipping Layout and Paint entirely for smooth 60fps animation."
