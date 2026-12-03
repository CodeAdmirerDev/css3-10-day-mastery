# Day 3: Visual Depth — Colors (`hsl`/`oklch`), Gradients & Shadows

**Level:** Beginner · **Estimated Reading & Practice:** 60–90 mins  
**Prerequisites:** [Day 2](./day-02.md)

---

## 1. Thinking About Color Like a Designer (`hsl` vs. Hex)

Hex codes like `#0284c7` are hard for humans to read—can you tell what `#0369a1` looks like without a color picker?
- **`hsl(Hue, Saturation%, Lightness%)`:** Much more intuitive!
  - `Hue` (`0–360`): Color wheel angle (`199` = blue).
  - `Saturation` (`0–100%`): Color richness.
  - `Lightness` (`0–100%`): `50%` = pure color, `30%` = darker hover state, `90%` = soft tint!
- **`oklch()`:** Modern CSS color space where equal lightness numbers actually *look* equally bright to the human eye across all hues.

### Making Cards Pop Without Harsh Black Borders
Real-world objects don't cast 1 solid black shadow—they cast a soft **ambient shadow** + a tight **contact shadow**. Layering two subtle translucent shadows (`rgb(15 23 42 / 0.12)`) makes UI cards look crisp and modern:
```css
.hero {
  border-radius: 16px;
  background: linear-gradient(135deg, hsl(199 98% 39%), hsl(245 75% 58%));
  box-shadow: 0 2px 6px rgb(0 0 0 / 0.08), 0 14px 30px rgb(15 23 42 / 0.18);
}
```

---

## 2. Interactive Check: Predict the Result!

**Puzzle 1:** You want a semi-transparent dark card background (`50%` see-through) while keeping the white text inside **100% crisp and opaque**. Should you use `opacity: 0.5` or `background: rgb(0 0 0 / 0.5)`?
<details>
<summary><strong>Click to reveal answer</strong></summary>

Use **`background: rgb(0 0 0 / 0.5)`**! `opacity: 0.5` makes the entire card *and all its child text/buttons* 50% faded.

</details>

---

## 3. Next Step: Hands-On Lab

Experiment with HSL hues and layered shadows in:  
→ **[Lab 3: Colors, Gradients & Shadows](../labs/day-03/README.md)** ([Open `index.html`](../labs/day-03/index.html))

---

## 4. Interview Q&A

**Q:** *How do `opacity: 0.5` and `background-color: rgb(0 0 0 / 0.5)` differ?*  
> **Model Answer:** "`opacity: 0.5` applies transparency to the entire element and all of its descendants (text, icons, borders), whereas `rgb(0 0 0 / 0.5)` applies alpha transparency only to the background color while keeping child text 100% opaque."
