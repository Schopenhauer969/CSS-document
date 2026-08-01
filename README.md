# 🎨 CSS — Complete Guide (Beginner to Advanced)

> A complete, hands-on guide to CSS — from your first styled page to Flexbox, Grid, responsive design, animations, and modern best practices used in real production sites.

---

## 📚 Table of Contents

1. [Introduction](#1-introduction)
2. [Prerequisites & Setup](#2-prerequisites--setup)
3. [Selectors](#3-selectors)
4. [Colors & Units](#4-colors--units)
5. [The Box Model](#5-the-box-model)
6. [Typography](#6-typography)
7. [Backgrounds & Borders](#7-backgrounds--borders)
8. [Display & Positioning](#8-display--positioning)
9. [Flexbox](#9-flexbox)
10. [CSS Grid](#10-css-grid)
11. [Responsive Design (Media Queries)](#11-responsive-design-media-queries)
12. [Pseudo-classes & Pseudo-elements](#12-pseudo-classes--pseudo-elements)
13. [Transitions & Animations](#13-transitions--animations)
14. [Transforms](#14-transforms)
15. [CSS Variables (Custom Properties)](#15-css-variables-custom-properties)
16. [Specificity & the Cascade](#16-specificity--the-cascade)
17. [Best Practices](#17-best-practices)
18. [Full Example Page](#18-full-example-page)
19. [Resources](#19-resources)

---

## 1. Introduction

CSS (**Cascading Style Sheets**) is the language used to style and lay out HTML — colors, fonts, spacing, positioning, animations, and responsive behavior across screen sizes.

**Key facts:**
- CSS works together with HTML (structure) and JavaScript (behavior)
- "Cascading" means rules can override each other based on specificity and order
- Current standard: **CSS3** (a continuously evolving set of modules — Flexbox, Grid, Animations, etc.)

---

## 2. Prerequisites & Setup

- Basic HTML knowledge
- A code editor: **VS Code**
- A web browser with dev tools

**Three ways to add CSS to HTML:**

```html
<!-- 1. Inline style (avoid — hard to maintain) -->
<p style="color: red;">This text is red.</p>

<!-- 2. Internal stylesheet -->
<head>
    <style>
        p { color: blue; }
    </style>
</head>

<!-- 3. External stylesheet (recommended) -->
<head>
    <link rel="stylesheet" href="styles.css">
</head>
```

```css
/* styles.css */
p {
    color: blue;
}
```

**Basic CSS rule syntax:**

```css
selector {
    property: value;
    property: value;
}
```

---

## 3. Selectors

```css
/* Universal selector — targets everything */
* {
    box-sizing: border-box;
}

/* Type/element selector */
p {
    color: #333;
}

/* Class selector (reusable, most common) */
.card {
    padding: 16px;
}

/* ID selector (use sparingly — high specificity) */
#main-header {
    font-size: 32px;
}

/* Grouping selectors */
h1, h2, h3 {
    font-family: sans-serif;
}

/* Descendant selector (any nested level) */
.card p {
    line-height: 1.5;
}

/* Direct child selector (only immediate children) */
.card > p {
    margin: 0;
}

/* Adjacent sibling selector */
h2 + p {
    margin-top: 0;
}

/* General sibling selector */
h2 ~ p {
    color: gray;
}

/* Attribute selectors */
input[type="text"] {
    border: 1px solid #ccc;
}

a[href^="https"] {   /* starts with */
    color: green;
}

a[href$=".pdf"] {    /* ends with */
    color: red;
}

a[href*="example"] { /* contains */
    text-decoration: underline;
}

/* Multiple classes combined */
.btn.btn-primary {
    background: blue;
}
```

---

## 4. Colors & Units

```css
.color-examples {
    /* Color formats */
    color: red;                      /* Named color */
    color: #ff0000;                  /* Hex */
    color: #f00;                     /* Short hex */
    color: rgb(255, 0, 0);           /* RGB */
    color: rgba(255, 0, 0, 0.5);     /* RGB with transparency */
    color: hsl(0, 100%, 50%);        /* Hue, Saturation, Lightness */
    color: hsla(0, 100%, 50%, 0.5);  /* HSL with transparency */
}

.units-examples {
    /* Absolute unit */
    width: 300px;

    /* Relative to parent font-size */
    font-size: 1.2em;

    /* Relative to root (html) font-size — preferred for consistency */
    font-size: 1.5rem;

    /* Percentage of parent container */
    width: 50%;

    /* Viewport units */
    width: 100vw;   /* 100% of viewport width */
    height: 100vh;  /* 100% of viewport height */

    /* Modern viewport units (better mobile support) */
    height: 100dvh; /* Dynamic viewport height */
}
```

**Tip:** Use `rem` for font sizes and spacing — it scales consistently based on the root element, unlike `em` which compounds based on nested parents.

---

## 5. The Box Model

Every HTML element is a rectangular box made of four layers: **content**, **padding**, **border**, and **margin**.

```css
.box {
    width: 300px;
    height: 150px;
    padding: 20px;        /* Space INSIDE the border, around content */
    border: 2px solid #333; /* The border itself */
    margin: 10px;           /* Space OUTSIDE the border, between elements */

    /* box-sizing controls how width/height are calculated */
    box-sizing: border-box; /* width includes padding + border (recommended) */
    /* box-sizing: content-box; is the default — width excludes padding/border */
}

/* Best practice: apply border-box globally */
*, *::before, *::after {
    box-sizing: border-box;
}
```

**Shorthand for padding/margin (clockwise from top):**

```css
.spacing {
    margin: 10px;                  /* All sides */
    margin: 10px 20px;             /* Vertical | Horizontal */
    margin: 10px 20px 30px;        /* Top | Horizontal | Bottom */
    margin: 10px 20px 30px 40px;   /* Top | Right | Bottom | Left */

    padding: 10px 20px; /* Same pattern applies to padding */
}

/* Centering a block element horizontally */
.centered {
    width: 600px;
    margin: 0 auto;
}
```

---

## 6. Typography

```css
body {
    font-family: "Helvetica Neue", Arial, sans-serif; /* Fallback fonts */
    font-size: 16px;
    line-height: 1.6;       /* Unitless value = multiplier of font-size */
    font-weight: 400;       /* 100 (thin) to 900 (black); 400 = normal, 700 = bold */
    color: #222;
}

h1 {
    font-size: 2.5rem;
    font-weight: 700;
    letter-spacing: -0.02em; /* Tighten spacing between letters */
}

.subtitle {
    font-style: italic;
    text-transform: uppercase;  /* uppercase | lowercase | capitalize */
    text-decoration: underline; /* underline | line-through | none */
    text-align: center;         /* left | right | center | justify */
    white-space: nowrap;        /* Prevent text from wrapping */
    text-overflow: ellipsis;    /* Show "..." when text is clipped */
    overflow: hidden;
}

/* Importing a Google Font */
@import url('https://fonts.googleapis.com/css2?family=Roboto:wght@400;700&display=swap');

.custom-font {
    font-family: 'Roboto', sans-serif;
}

/* Multi-line text truncation */
.truncate-3-lines {
    display: -webkit-box;
    -webkit-line-clamp: 3;
    -webkit-box-orient: vertical;
    overflow: hidden;
}
```

---

## 7. Backgrounds & Borders

```css
.background-examples {
    background-color: #f0f0f0;
    background-image: url("hero.jpg");
    background-size: cover;        /* cover | contain | 100px 200px */
    background-position: center;
    background-repeat: no-repeat;

    /* Shorthand */
    background: #f0f0f0 url("hero.jpg") no-repeat center / cover;

    /* Gradient backgrounds */
    background: linear-gradient(to right, #ff7e5f, #feb47b);
    background: radial-gradient(circle, #ffffff, #cccccc);
}

.border-examples {
    border: 2px solid #333;
    border-radius: 8px;             /* Rounded corners */
    border-radius: 50%;             /* Perfect circle (on a square element) */
    border-top: 4px solid red;      /* Style a single side */

    box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);          /* x-offset y-offset blur color */
    box-shadow: 0 2px 4px rgba(0,0,0,0.1), 0 8px 16px rgba(0,0,0,0.1); /* Multiple shadows */
}
```

---

## 8. Display & Positioning

```css
.display-examples {
    display: block;         /* Takes full width, starts on a new line (div, p) */
    display: inline;        /* Only takes needed width, no line break (span, a) */
    display: inline-block;  /* Inline flow, but respects width/height/margin */
    display: none;          /* Removed from layout entirely */
    visibility: hidden;     /* Hidden but still takes up space */
}

.position-examples {
    position: static;    /* Default — normal document flow */

    position: relative;  /* Positioned relative to its normal position */
    top: 10px;
    left: 20px;

    position: absolute;  /* Positioned relative to nearest positioned ancestor */
    top: 0;
    right: 0;

    position: fixed;     /* Positioned relative to the viewport, stays on scroll */
    bottom: 20px;
    right: 20px;

    position: sticky;    /* Toggles between relative and fixed based on scroll */
    top: 0;
}

/* Practical example: a sticky header */
.site-header {
    position: sticky;
    top: 0;
    z-index: 100; /* Controls stacking order — higher values sit on top */
    background: white;
}

/* Practical example: a modal overlay */
.modal-overlay {
    position: fixed;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    background: rgba(0, 0, 0, 0.5);
    display: flex;
    align-items: center;
    justify-content: center;
}
```

---

## 9. Flexbox

Flexbox is a one-dimensional layout system — ideal for arranging items in a row or column.

```css
.flex-container {
    display: flex;

    flex-direction: row;         /* row | row-reverse | column | column-reverse */
    flex-wrap: wrap;             /* nowrap | wrap | wrap-reverse */

    justify-content: center;     /* Main-axis alignment:
                                     flex-start | flex-end | center |
                                     space-between | space-around | space-evenly */

    align-items: center;         /* Cross-axis alignment:
                                     stretch | flex-start | flex-end | center | baseline */

    gap: 16px;                   /* Space between flex items (modern, cleaner than margins) */
}

.flex-item {
    flex-grow: 1;    /* How much this item grows relative to others */
    flex-shrink: 1;  /* How much this item shrinks if space is tight */
    flex-basis: 200px; /* Starting size before growing/shrinking */

    /* Shorthand */
    flex: 1 1 200px; /* grow shrink basis */

    align-self: flex-end; /* Override align-items for this one item */
}
```

**Practical example — a responsive navbar:**

```css
.navbar {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 16px 24px;
}

.navbar-links {
    display: flex;
    gap: 24px;
    list-style: none;
}
```

**Practical example — centering anything perfectly:**

```css
.center-everything {
    display: flex;
    justify-content: center;
    align-items: center;
    height: 100vh;
}
```

---

## 10. CSS Grid

Grid is a two-dimensional layout system — ideal for arranging items in rows AND columns simultaneously.

```css
.grid-container {
    display: grid;

    /* Define 3 equal-width columns */
    grid-template-columns: 1fr 1fr 1fr;

    /* Or with repeat() */
    grid-template-columns: repeat(3, 1fr);

    /* Mixed column sizes */
    grid-template-columns: 200px 1fr 2fr;

    /* Define rows */
    grid-template-rows: 100px auto 50px;

    gap: 16px;              /* Space between grid cells (row and column) */
    row-gap: 16px;
    column-gap: 24px;
}

.grid-item {
    /* Span multiple columns/rows */
    grid-column: span 2;     /* Occupies 2 columns */
    grid-row: 1 / 3;          /* From row line 1 to row line 3 */
}

/* Named grid areas — very readable for page layouts */
.page-layout {
    display: grid;
    grid-template-columns: 200px 1fr;
    grid-template-rows: auto 1fr auto;
    grid-template-areas:
        "header header"
        "sidebar content"
        "footer footer";
    min-height: 100vh;
    gap: 16px;
}

.header  { grid-area: header; }
.sidebar { grid-area: sidebar; }
.content { grid-area: content; }
.footer  { grid-area: footer; }
```

**Responsive grid without media queries:**

```css
.auto-grid {
    display: grid;
    /* Automatically fits as many 200px+ columns as will fit, growing to fill space */
    grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
    gap: 16px;
}
```

---

## 11. Responsive Design (Media Queries)

```css
/* Mobile-first approach: base styles are for the smallest screens */
.container {
    width: 100%;
    padding: 16px;
}

/* Tablet and up */
@media (min-width: 768px) {
    .container {
        max-width: 720px;
        margin: 0 auto;
        padding: 24px;
    }
}

/* Desktop and up */
@media (min-width: 1024px) {
    .container {
        max-width: 960px;
    }
}

/* Large desktop */
@media (min-width: 1280px) {
    .container {
        max-width: 1200px;
    }
}

/* Targeting a specific range */
@media (min-width: 768px) and (max-width: 1023px) {
    .container {
        background: lightyellow; /* Example: tablet-only style */
    }
}

/* Orientation */
@media (orientation: landscape) {
    .hero {
        height: 60vh;
    }
}

/* Respecting user's reduced-motion preference (accessibility) */
@media (prefers-reduced-motion: reduce) {
    * {
        animation: none !important;
        transition: none !important;
    }
}

/* Dark mode support */
@media (prefers-color-scheme: dark) {
    body {
        background: #121212;
        color: #f0f0f0;
    }
}
```

**Common breakpoints reference:**

| Device | Typical breakpoint |
|---|---|
| Mobile | < 768px (default/base styles) |
| Tablet | ≥ 768px |
| Laptop | ≥ 1024px |
| Desktop | ≥ 1280px |

---

## 12. Pseudo-classes & Pseudo-elements

```css
/* Pseudo-classes — style based on state */
a:hover {
    color: darkblue;
}

button:active {
    transform: scale(0.98);
}

input:focus {
    outline: 2px solid dodgerblue;
}

input:disabled {
    opacity: 0.5;
    cursor: not-allowed;
}

input:checked + label {
    font-weight: bold;
}

li:first-child {
    font-weight: bold;
}

li:last-child {
    border-bottom: none;
}

li:nth-child(odd) {
    background: #f9f9f9;
}

li:nth-child(2n) {   /* Every 2nd element */
    background: #eeeeee;
}

p:not(.highlight) {
    color: gray;
}

/* Pseudo-elements — style a part of an element */
p::first-line {
    font-weight: bold;
}

p::first-letter {
    font-size: 2em;
    float: left;
}

.tooltip::before {
    content: "ℹ️ ";
}

.required::after {
    content: " *";
    color: red;
}

/* Custom selection color */
::selection {
    background: dodgerblue;
    color: white;
}

/* Custom scrollbar (WebKit browsers) */
::-webkit-scrollbar {
    width: 8px;
}
::-webkit-scrollbar-thumb {
    background: #ccc;
    border-radius: 4px;
}
```

---

## 13. Transitions & Animations

```css
/* Transitions — smoothly animate between two states */
.button {
    background: dodgerblue;
    color: white;
    padding: 12px 24px;
    border-radius: 6px;
    transition: background-color 0.3s ease, transform 0.2s ease;
}

.button:hover {
    background: darkblue;
    transform: translateY(-2px);
}

/* Shorthand: property duration timing-function delay */
.card {
    transition: all 0.3s ease-in-out 0s;
}

/* @keyframes — define multi-step animations */
@keyframes fadeIn {
    from {
        opacity: 0;
        transform: translateY(10px);
    }
    to {
        opacity: 1;
        transform: translateY(0);
    }
}

.fade-in-element {
    animation: fadeIn 0.6s ease-out forwards;
}

@keyframes spin {
    from { transform: rotate(0deg); }
    to   { transform: rotate(360deg); }
}

.loading-spinner {
    width: 32px;
    height: 32px;
    border: 4px solid #eee;
    border-top-color: dodgerblue;
    border-radius: 50%;
    animation: spin 1s linear infinite;
}

/* Multi-step keyframes with percentages */
@keyframes pulse {
    0%   { transform: scale(1); }
    50%  { transform: scale(1.05); }
    100% { transform: scale(1); }
}

.pulse-on-hover:hover {
    animation: pulse 0.6s ease-in-out;
}
```

---

## 14. Transforms

```css
.transform-examples {
    transform: translateX(20px);        /* Move horizontally */
    transform: translateY(-10px);       /* Move vertically */
    transform: translate(20px, -10px);  /* Move both axes */

    transform: scale(1.2);              /* Grow to 120% */
    transform: scaleX(1.5);             /* Stretch horizontally only */

    transform: rotate(45deg);           /* Rotate clockwise */

    transform: skew(10deg, 5deg);       /* Skew/slant the element */

    /* Combine multiple transforms (applied left to right) */
    transform: translateX(10px) rotate(5deg) scale(1.1);

    transform-origin: center; /* Pivot point: top left | center | bottom right, etc. */
}

/* Practical example: a card that lifts on hover */
.card {
    transition: transform 0.25s ease, box-shadow 0.25s ease;
}

.card:hover {
    transform: translateY(-6px);
    box-shadow: 0 12px 24px rgba(0, 0, 0, 0.15);
}
```

---

## 15. CSS Variables (Custom Properties)

```css
/* Define variables at the root level (globally available) */
:root {
    --primary-color: #3b82f6;
    --secondary-color: #64748b;
    --font-main: 'Helvetica Neue', sans-serif;
    --spacing-unit: 8px;
    --border-radius: 6px;
}

/* Using variables */
.button {
    background: var(--primary-color);
    font-family: var(--font-main);
    padding: calc(var(--spacing-unit) * 2);
    border-radius: var(--border-radius);
}

/* Variables with a fallback value */
.element {
    color: var(--text-color, black); /* Uses "black" if --text-color isn't defined */
}

/* Overriding variables in a specific scope (e.g. dark mode) */
.dark-theme {
    --primary-color: #60a5fa;
    --secondary-color: #94a3b8;
}

/* Responsive variable values */
:root {
    --container-padding: 16px;
}

@media (min-width: 768px) {
    :root {
        --container-padding: 32px;
    }
}

.container {
    padding: var(--container-padding);
}
```

**Why use CSS variables:** Centralize your design tokens (colors, spacing, fonts) so changing a brand color or spacing scale means editing one line instead of hunting through the whole stylesheet.

---

## 16. Specificity & the Cascade

**English:** When multiple rules target the same element, CSS decides which one wins using **specificity** — a point system based on the selector type.

```css
/* Specificity ranking (low to high): */

p { color: black; }                 /* 0-0-1 — element selector */
.text { color: blue; }               /* 0-1-0 — class selector (wins over element) */
#main { color: green; }              /* 1-0-0 — ID selector (wins over class) */
p.text#main { color: purple; }       /* 1-1-1 — combined, highest of these */
p { color: red !important; }         /* Overrides EVERYTHING (avoid unless truly necessary) */
```

**Specificity calculation:**

| Selector type | Points |
|---|---|
| Inline style (`style="..."`) | 1000 |
| ID (`#id`) | 100 |
| Class, attribute, pseudo-class (`.class`, `[type]`, `:hover`) | 10 |
| Element, pseudo-element (`div`, `::before`) | 1 |

**Cascade order (when specificity is equal):** the rule that appears **later** in the stylesheet wins.

```css
.button { color: blue; }
.button { color: red; } /* This wins — declared later, same specificity */
```

**Best practice:** Prefer classes over IDs for styling, and avoid `!important` — it breaks the natural cascade and makes debugging much harder.

---

## 17. Best Practices

- ✅ Use `box-sizing: border-box` globally for predictable sizing
- ✅ Prefer classes over IDs for styling (IDs are for JS hooks/unique anchors)
- ✅ Follow a naming convention like **BEM** (`.block__element--modifier`) for clarity
- ✅ Use CSS variables for colors, spacing, and fonts (design tokens)
- ✅ Write mobile-first media queries (`min-width`, not `max-width`)
- ✅ Avoid `!important` — fix specificity issues instead
- ✅ Use `rem`/`em` for scalable, accessible typography instead of fixed `px`
- ✅ Use Flexbox for 1D layouts, Grid for 2D layouts
- ✅ Minimize deeply nested selectors (`.a .b .c .d` is fragile and hard to override)
- ✅ Respect `prefers-reduced-motion` and `prefers-color-scheme` for accessibility

**BEM naming example:**

```css
/* Block */
.card { }

/* Element (part of the block) */
.card__title { }
.card__image { }

/* Modifier (variation of the block/element) */
.card--featured { }
.card__title--large { }
```

---

## 18. Full Example Page

A complete, realistic page combining everything above:

```css
/* styles.css */
:root {
    --primary-color: #3b82f6;
    --text-color: #1e293b;
    --bg-color: #ffffff;
    --spacing: 16px;
    --radius: 8px;
}

* , *::before, *::after {
    box-sizing: border-box;
    margin: 0;
    padding: 0;
}

body {
    font-family: 'Helvetica Neue', Arial, sans-serif;
    color: var(--text-color);
    background: var(--bg-color);
    line-height: 1.6;
}

.navbar {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: var(--spacing) 24px;
    position: sticky;
    top: 0;
    background: white;
    box-shadow: 0 1px 4px rgba(0,0,0,0.08);
    z-index: 10;
}

.navbar__links {
    display: flex;
    gap: 24px;
    list-style: none;
}

.navbar__links a {
    text-decoration: none;
    color: var(--text-color);
    transition: color 0.2s ease;
}

.navbar__links a:hover {
    color: var(--primary-color);
}

.hero {
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    text-align: center;
    min-height: 60vh;
    padding: 48px 16px;
    background: linear-gradient(135deg, #eff6ff, #dbeafe);
}

.hero h1 {
    font-size: 2.5rem;
    margin-bottom: var(--spacing);
}

.btn {
    display: inline-block;
    background: var(--primary-color);
    color: white;
    padding: 12px 28px;
    border-radius: var(--radius);
    text-decoration: none;
    transition: transform 0.2s ease, box-shadow 0.2s ease;
}

.btn:hover {
    transform: translateY(-2px);
    box-shadow: 0 8px 16px rgba(59, 130, 246, 0.3);
}

.cards {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
    gap: var(--spacing);
    padding: 48px 24px;
}

.card {
    padding: 24px;
    border-radius: var(--radius);
    border: 1px solid #e2e8f0;
    transition: transform 0.25s ease, box-shadow 0.25s ease;
}

.card:hover {
    transform: translateY(-6px);
    box-shadow: 0 12px 24px rgba(0,0,0,0.1);
}

/* Responsive adjustments */
@media (max-width: 767px) {
    .navbar__links {
        display: none; /* Would typically be replaced with a mobile menu */
    }

    .hero h1 {
        font-size: 1.8rem;
    }
}
```

```html
<!-- Paired index.html -->
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>My Site</title>
    <link rel="stylesheet" href="styles.css">
</head>
<body>
    <nav class="navbar">
        <strong>Brand</strong>
        <ul class="navbar__links">
            <li><a href="#">Home</a></li>
            <li><a href="#">About</a></li>
            <li><a href="#">Contact</a></li>
        </ul>
    </nav>

    <section class="hero">
        <h1>Welcome to My Site</h1>
        <p>A clean, responsive layout built with modern CSS.</p>
        <a href="#" class="btn">Get Started</a>
    </section>

    <section class="cards">
        <div class="card"><h3>Feature One</h3><p>Description here.</p></div>
        <div class="card"><h3>Feature Two</h3><p>Description here.</p></div>
        <div class="card"><h3>Feature Three</h3><p>Description here.</p></div>
    </section>
</body>
</html>
```

---

## 19. Resources

- Official reference: `https://developer.mozilla.org/en-US/docs/Web/CSS`
- Flexbox visual guide: `https://css-tricks.com/snippets/css/a-guide-to-flexbox/`
- Grid visual guide: `https://css-tricks.com/snippets/css/complete-guide-grid/`

---

<p align="center">
  Made with ❤️ for developers learning CSS.
</p>
