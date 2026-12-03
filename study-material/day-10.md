# Day 10: CSS Architecture (`@layer`, BEM), a11y & SaaS Dashboard Capstone

**Level:** Expert · **Estimated Time:** 90 mins

## 1. Concept Guide (From Scratch)
At scale, CSS breaks when team styles collide. Experts organize CSS using:
1. **Cascade Layers (`@layer`):** Explicitly control priority order regardless of selector specificity!
   ```css
   @layer reset, base, components, utilities;
   ```
   A utility in `@layer utilities` cleanly beats a component in `@layer components` without `!important`!
2. **BEM Naming (`.block__element--modifier`):** e.g., `.card`, `.card__title`, `.card--featured`—keeps specificity flat (`0,1,0`) and self-documenting.
3. **Accessibility Polish:** `:focus-visible`, `@media (prefers-color-scheme: dark)`, and `prefers-reduced-motion`.

## 2. Day 10 Capstone: Responsive, Themeable CSS3 SaaS Dashboard
> **Runnable Lab:** [`labs/day-10/index.html`](../labs/day-10/index.html) ([Lab Guide](../labs/day-10/README.md))

Combines all 10 days: `@layer` architecture, `border-box`, CSS Variables Dark/Light theme, `sticky` topbar, Grid shell + `auto-fit` KPI cards, Flexbox rows, `@container` query card, `:has()` validation, and 60fps `transform` hover transitions!

## 3. Quick Self-Check
1. **How does `@layer` solve specificity conflicts?** *Answer:* Later layers always override earlier layers regardless of selector specificity (unless `!important` is used).
2. **What does BEM stand for?** *Answer:* Block, Element, Modifier (`.block__element--modifier`).

## 4. Final Interview Q&A
**Q:** *How do `@layer` Cascade Layers help when integrating a third-party CSS library or design system?*  
> **Model Answer:** "You can import third-party styles into a low-priority `@layer vendor;` and place your `@layer components, utilities;` afterward—guaranteeing your overrides win cleanly without specificity escalation or `!important`."
