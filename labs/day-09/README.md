# Lab 9: Transitions, `@keyframes` & 60fps GPU Performance

**Lesson Guide:** [Day 9](../../study-material/day-09.md) · **Lab File:** [`index.html`](./index.html)

## What You Are Learning
- Animating only GPU-composited properties (`transform` and `opacity`) for 60fps smoothness.
- Respecting accessibility with `@media (prefers-reduced-motion: reduce)`.

## What to Test in DevTools
1. Hover the card and watch the smooth `translateY(-6px)` lift.
2. In Chrome DevTools → **Command Palette** (`Ctrl+Shift+P`) → type `prefers-reduced-motion: reduce` to verify the pulse animation stops immediately!
