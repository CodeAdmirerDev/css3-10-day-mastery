# Day 7: Responsive Design, Media Queries & `@container` Queries

**Level:** Advanced · **Estimated Time:** 60–90 mins

## 1. Concept Guide (From Scratch)
- **Mobile-First `@media` Queries:** Write base styles for mobile, then enhance upward with `min-width` (`@media (min-width: 768px)`).
- **Modern `@container` Queries (Component-Level Responsiveness):** Media queries look at the *entire browser window*. Container queries let a card adapt to **its own parent container's width** (sidebar vs. main grid)!
```css
.card-wrap { container-type: inline-size; }
@container (min-width: 420px) {
  .card { flex-direction: row; }
}
```

## 2. Common Beginner Mistakes
1. **Writing Desktop-First CSS and overriding everything with `max-width`:** Leads to bloated override rules. Start Mobile-First (`min-width`).
2. **Forgetting `container-type: inline-size` on the parent wrapper:** `@container` rules won't match without it.

## 3. Hands-On Practice
> **Runnable Lab:** [`labs/day-07/index.html`](../labs/day-07/index.html) ([Lab Guide](../labs/day-07/README.md))
1. Render the exact same `.card` component inside a narrow sidebar and a wide main area—watch `@container` switch its layout automatically!

## 4. Quick Self-Check
1. **What is the difference between `@media` and `@container` queries?** *Answer:* `@media` queries the viewport; `@container` queries the element's parent container.
2. **Which `container-type` value is used for width-based container queries?** *Answer:* `inline-size`.

## 5. Interview Q&A
**Q:** *Why are CSS Container Queries a major improvement for reusable design-system components?*  
> **Model Answer:** "Components placed in a narrow sidebar vs. a wide main column can adapt to their actual available space rather than assuming layout from the global viewport width."
