# Day 3: Colors (`hsl`/`oklch`), Gradients, Borders & Shadows

**Level:** Beginner · **Estimated Time:** 60–90 mins

## 1. Concept Guide (From Scratch)
- **Color Formats:** Hex (`#0284c7`), `rgb(2 132 199 / 0.8)`, **`hsl(199 98% 39%)`** (Hue, Saturation, Lightness—easy to make darker/lighter shades!), and modern **`oklch()`** (perceptually uniform lightness).
- **Gradients:** `background: linear-gradient(135deg, #0284c7, #6366f1);`
- **Soft Layered Shadows:** Combine a subtle ambient shadow + tight contact shadow:
```css
.card {
  border-radius: 12px;
  box-shadow: 0 1px 3px rgb(0 0 0 / 0.08), 0 10px 24px rgb(15 23 42 / 0.12);
}
```

## 2. Common Beginner Mistakes
1. **Using harsh pure-black shadows (`0 10px 20px #000`):** Use low-opacity `rgb(15 23 42 / 0.12)` for realistic depth.
2. **Low text contrast:** Keep normal text at **≥ 4.5:1** WCAG AA contrast ratio.

## 3. Hands-On Practice
> **Runnable Lab:** [`labs/day-03/index.html`](../labs/day-03/index.html) ([Lab Guide](../labs/day-03/README.md))
1. Build a gradient hero banner and elevated cards using `hsl()`, `linear-gradient()`, `border-radius`, and layered `box-shadow`.

## 4. Quick Self-Check
1. **Why is `hsl()` easier for theming than Hex `#0284c7`?** *Answer:* You can adjust Lightness (`L%`) directly to create hover/disabled states of the same Hue.
2. **What is the minimum WCAG AA contrast ratio for normal body text?** *Answer:* `4.5:1`.

## 5. Interview Q&A
**Q:** *How do `opacity: 0.5` and `background-color: rgb(0 0 0 / 0.5)` differ?*  
> **Model Answer:** "`opacity: 0.5` makes the entire element AND all its children (text, icons) 50% transparent, whereas `rgb(... / 0.5)` only makes the background translucent while keeping child text 100% opaque."
