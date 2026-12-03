# Day 9: Smooth 60fps Motion — Transitions, `@keyframes` & GPU Performance

**Level:** Expert · **Estimated Reading & Practice:** 60–90 mins  
**Prerequisites:** [Day 8](./day-08.md)

---

## 1. How Browsers Draw Frames (and Why Some Animations Stutter)

To feel buttery-smooth, browsers must draw **60 frames per second** (~16ms per frame). Every frame goes through 3 steps:  
**Layout** (calculate positions) → **Paint** (draw pixels) → **Composite** (layer onto GPU screen).

- **Slow / Janky:** Animating `width`, `height`, `top`, `left`, or `margin` forces the CPU to rerun **Layout + Paint** on every single frame!
- **Fast / 60fps:** Animating **`transform`** (`translate`, `scale`, `rotate`) and **`opacity`** skips Layout and Paint completely—running directly on the **GPU Compositor**!

### Always Respect `prefers-reduced-motion`
Some users experience motion sickness from parallax or pulsing animations. Always include:
```css
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after { animation: none !important; transition: none !important; }
}
```

---

## 2. Interactive Check: Predict the Result!

**Puzzle 1:** You want a slide-in drawer to animate smoothly at 60fps. Should you animate `left: -300px → 0px` or `transform: translateX(-100%) → translateX(0)`?
<details>
<summary><strong>Click to reveal answer</strong></summary>

**`transform: translateX(...)`!** Animating `left` triggers expensive Layout recalculations every frame, while `transform` runs on the GPU compositor.

</details>

---

## 3. Next Step: Hands-On Lab

Test GPU `transform` hover lifts and `prefers-reduced-motion` in DevTools in:  
→ **[Lab 9: Transitions, `@keyframes` & 60fps Performance](../labs/day-09/README.md)** ([Open `index.html`](../labs/day-09/index.html))

---

## 4. Interview Q&A

**Q:** *Why is animating `transform: translateX(100px)` much faster than animating `left: 100px`?*  
> **Model Answer:** "Animating `left` mutates geometry, forcing the browser to recalculate Layout and Paint on the CPU every frame. `transform` and `opacity` are handled on the GPU compositor layer, bypassing Layout and Paint for smooth 60fps motion."
