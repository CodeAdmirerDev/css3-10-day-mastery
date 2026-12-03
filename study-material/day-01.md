# Day 1: Selectors, Cascade, Specificity & Inheritance

**Level:** Beginner · **Estimated Time:** 60–90 mins

## 1. Concept Guide (From Scratch)
CSS (**Cascading Style Sheets**) decides which styles win when multiple rules target the same element using three rules:
1. **Specificity (0,0,0):** Inline `style=""` > **ID** (`#header` = `1,0,0`) > **Class / Pseudo-class / Attribute** (`.btn`, `:hover`, `[type="email"]` = `0,1,0`) > **Element / Pseudo-element** (`p`, `::before` = `0,0,1`).
2. **Source Order (The Cascade):** If two rules have equal specificity, the **last** rule in the CSS file wins.
3. **Inheritance:** Typography properties (`color`, `font-family`, `line-height`) inherit from parent to child; box properties (`border`, `padding`, `margin`) do **not**.

```css
p { color: gray; }              /* (0,0,1) */
.highlight { color: #0284c7; }  /* (0,1,0) — wins over p */
#hero-text { color: #16a34a; }  /* (1,0,0) — wins over .highlight */
```

## 2. Common Beginner Mistakes
1. **Using `!important` to win specificity fights:** Makes future overrides painful. Keep specificity flat by styling with **classes** (`.card`, `.btn-primary`), not `#ids`.
2. **Styling with deep chains (`.nav ul li a span`):** Fragile and over-specific.

## 3. Hands-On Practice
> **Runnable Lab:** [`labs/day-01/index.html`](../labs/day-01/index.html) ([Lab Guide](../labs/day-01/README.md))
1. Open the lab in Chrome/Edge and inspect the `<p>` elements in DevTools to see crossed-out overridden rules.

## 4. Quick Self-Check
1. **Which wins: `#nav .link` or `.header .nav .link.active`?** *Answer:* `#nav .link` (`1,1,0` beats `0,4,0`).
2. **Does `border` inherit from `<body>` to `<p>`?** *Answer:* No—only text/font properties inherit by default.

## 5. Interview Q&A
**Q:** *How does CSS Specificity work, and why should you avoid IDs and `!important` in stylesheets?*  
> **Model Answer:** "Specificity weights selectors as `(ID, Class/Attr/Pseudo-class, Element)`. One ID (`1,0,0`) beats any number of classes (`0,9,0`), forcing developers into `!important` wars. Using single-class selectors keeps specificity low and maintainable."
