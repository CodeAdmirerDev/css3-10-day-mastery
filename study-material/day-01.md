# Day 1: What is CSS & How the Browser Decides Which Styles Win

**Level:** Beginner · **Estimated Reading & Practice:** 60–90 mins

---

## 1. What is CSS? (Before Any Syntax)

If **HTML5** is the walls and rooms of a house, **CSS (Cascading Style Sheets)** is the **paint, spacing, fonts, colors, and layout**. Without CSS, every website would look like a plain black-and-white 1993 Word document.

### Why Do Styles Sometimes "Not Work"?
Every beginner hits this moment: *"I wrote `color: blue;`, why is the text still black?!"*  
When multiple CSS rules point at the same HTML element, the browser acts like a referee using **3 strict tie-breakers**:

1. **Specificity (Who is more specific?):**
   - **Element** (`p`): Weakest (`0,0,1`) — *"All paragraphs"*
   - **Class** (`.highlight`): Medium (`0,1,0`) — *"Elements tagged `.highlight`"*
   - **ID** (`#winner`): Strong (`1,0,0`) — *"The one element with `#winner`"*
   - **Inline `style=""`:** Overrides external CSS (`1,0,0,0`)
2. **Source Order (The Cascade):** If two rules have the *exact same* specificity, whichever rule appears **later** in the CSS file wins.
3. **Inheritance:** Text styles (`color`, `font-family`, `line-height`) flow down from parent (`<body>`) to children (`<p>`). Box styles (`border`, `padding`, `margin`) do **not** inherit.

### Syntax Example
```css
body { font-family: system-ui, sans-serif; color: #334155; } /* Inherited by <p> */

p { color: gray; }              /* (0,0,1) */
.highlight { color: #0284c7; }  /* (0,1,0) — beats p! */
#winner { color: #16a34a; }     /* (1,0,0) — beats .highlight! */
```

---

## 2. Interactive Check: Predict the Result!

**Puzzle 1:** A `<p id="intro" class="lead">` has both rules below. What color is it?
```css
#intro { color: green; }
.lead.lead.lead { color: blue; }
```
<details>
<summary><strong>Click to reveal answer</strong></summary>

**Green!** One ID (`1,0,0`) beats *any* number of classes (`0,3,0`). That's why pros style with classes (`.card`, `.btn`) and avoid `#ids` in CSS so they never get trapped in `!important` wars.

</details>

---

## 3. Next Step: Hands-On Lab

Inspect overridden styles in Chrome/Edge DevTools in:  
→ **[Lab 1: Cascade & Specificity](../labs/day-01/README.md)** ([Open `index.html`](../labs/day-01/index.html))

---

## 4. Interview Q&A

**Q:** *How does CSS Specificity work, and why should you avoid `#id` selectors and `!important` in stylesheets?*  
> **Model Answer:** "Specificity scores selectors as `(ID, Class/Attr/Pseudo-class, Element)`. One ID (`1,0,0`) beats any number of classes, forcing developers to escalate with `!important` to override styles later. Keeping specificity flat with single-class selectors makes CSS predictable and maintainable."
