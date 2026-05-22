# 🎨 CSS Complete Guide — Beginner to Advanced

> A clean, structured reference for everything CSS. Bookmark it. Use it daily.

---

## 📑 Table of Contents

1. [What is CSS?](#1-what-is-css)
2. [Ways to Add CSS](#2-ways-to-add-css)
3. [Selectors](#3-selectors)
4. [Colors](#4-colors)
5. [Typography](#5-typography)
6. [Box Model](#6-box-model)
7. [Display & Visibility](#7-display--visibility)
8. [Positioning](#8-positioning)
9. [Flexbox](#9-flexbox)
10. [Grid](#10-grid)
11. [Backgrounds](#11-backgrounds)
12. [Borders & Shadows](#12-borders--shadows)
13. [Transitions & Animations](#13-transitions--animations)
14. [Transforms](#14-transforms)
15. [Pseudo-classes & Pseudo-elements](#15-pseudo-classes--pseudo-elements)
16. [Variables (Custom Properties)](#16-variables-custom-properties)
17. [Responsive Design & Media Queries](#17-responsive-design--media-queries)
18. [Functions](#18-functions)
19. [Specificity & Cascade](#19-specificity--cascade)
20. [Advanced Techniques](#20-advanced-techniques)

---

## 1. What is CSS?

**CSS** (Cascading Style Sheets) controls the **look and feel** of HTML elements — colors, layout, fonts, spacing, and more.

```css
selector {
  property: value;
}
```

**Example:**
```css
h1 {
  color: steelblue;
  font-size: 2rem;
}
```

---

## 2. Ways to Add CSS

### Inline
```html
<p style="color: red; font-size: 16px;">Hello</p>
```

### Internal (inside `<head>`)
```html
<style>
  p { color: red; }
</style>
```

### External (recommended ✅)
```html
<link rel="stylesheet" href="styles.css">
```

> 💡 **Best practice:** Always use external stylesheets for maintainability.

---

## 3. Selectors

### Basic Selectors

| Selector | Example | Targets |
|----------|---------|---------|
| Universal | `* { }` | All elements |
| Element | `p { }` | All `<p>` tags |
| Class | `.card { }` | Elements with `class="card"` |
| ID | `#hero { }` | Element with `id="hero"` |

### Combinators

```css
/* Descendant — any <p> inside .box */
.box p { }

/* Child — direct <p> children of .box */
.box > p { }

/* Adjacent sibling — <p> immediately after <h2> */
h2 + p { }

/* General sibling — all <p> after <h2> */
h2 ~ p { }
```

### Attribute Selectors

```css
a[href]              /* has href */
a[href="url"]        /* exact match */
a[href^="https"]     /* starts with */
a[href$=".pdf"]      /* ends with */
a[href*="docs"]      /* contains */
```

### Grouping

```css
h1, h2, h3 {
  font-family: serif;
}
```

---

## 4. Colors

```css
/* Named */
color: red;

/* Hex */
color: #3498db;
color: #fff;         /* shorthand */

/* RGB */
color: rgb(52, 152, 219);

/* RGBA (with transparency) */
color: rgba(52, 152, 219, 0.5);

/* HSL */
color: hsl(204, 70%, 53%);

/* HSLA */
color: hsla(204, 70%, 53%, 0.8);

/* Modern oklch (CSS Color Level 4) */
color: oklch(60% 0.15 230);
```

---

## 5. Typography

```css
/* Font family */
font-family: 'Georgia', serif;
font-family: 'Helvetica Neue', Arial, sans-serif;

/* Size */
font-size: 16px;
font-size: 1rem;       /* relative to root (html) */
font-size: 1.2em;      /* relative to parent */

/* Weight */
font-weight: normal;   /* 400 */
font-weight: bold;     /* 700 */
font-weight: 300;      /* light */

/* Style */
font-style: italic;
font-style: normal;

/* Line height */
line-height: 1.6;

/* Letter & word spacing */
letter-spacing: 0.05em;
word-spacing: 4px;

/* Text alignment */
text-align: left | center | right | justify;

/* Text decoration */
text-decoration: underline;
text-decoration: none;

/* Text transform */
text-transform: uppercase | lowercase | capitalize;

/* Text overflow */
white-space: nowrap;
overflow: hidden;
text-overflow: ellipsis;

/* Google Font import */
@import url('https://fonts.googleapis.com/css2?family=Inter&display=swap');
```

---

## 6. Box Model

Every element is a rectangular box:

```
┌─────────────────────────┐
│         MARGIN          │
│  ┌───────────────────┐  │
│  │      BORDER       │  │
│  │  ┌─────────────┐  │  │
│  │  │   PADDING   │  │  │
│  │  │  ┌───────┐  │  │  │
│  │  │  │CONTENT│  │  │  │
│  │  │  └───────┘  │  │  │
│  │  └─────────────┘  │  │
│  └───────────────────┘  │
└─────────────────────────┘
```

```css
.box {
  width: 300px;
  height: 200px;

  padding: 20px;                /* all sides */
  padding: 10px 20px;           /* top/bottom  left/right */
  padding: 10px 20px 15px 5px;  /* top right bottom left */

  margin: 20px;
  margin: 0 auto;               /* center horizontally */

  border: 2px solid #333;
  border-radius: 8px;

  /* Include padding/border in width — USE THIS ALWAYS */
  box-sizing: border-box;
}
```

> 💡 Put this at the top of every stylesheet:
> ```css
> *, *::before, *::after {
>   box-sizing: border-box;
> }
> ```

---

## 7. Display & Visibility

```css
/* Common display values */
display: block;          /* full width, new line */
display: inline;         /* flows with text, no width/height */
display: inline-block;   /* inline + supports width/height */
display: flex;           /* flexbox container */
display: grid;           /* grid container */
display: none;           /* removes from layout */

/* Visibility */
visibility: hidden;      /* hides but keeps space */
opacity: 0;              /* invisible but keeps space + events */

/* Overflow */
overflow: visible;       /* default */
overflow: hidden;        /* clips content */
overflow: scroll;        /* always shows scrollbar */
overflow: auto;          /* scrollbar when needed */
```

---

## 8. Positioning

```css
/* Static — default, normal flow */
position: static;

/* Relative — offset from its normal position */
position: relative;
top: 10px;
left: 20px;

/* Absolute — relative to nearest positioned ancestor */
position: absolute;
top: 0;
right: 0;

/* Fixed — relative to viewport, stays on scroll */
position: fixed;
bottom: 20px;
right: 20px;

/* Sticky — scrolls with page, then sticks */
position: sticky;
top: 0;

/* Z-index — stacking order */
z-index: 10;
```

---

## 9. Flexbox

Perfect for **1D layouts** (row or column).

```css
/* Container */
.container {
  display: flex;
  flex-direction: row;          /* row | column | row-reverse | column-reverse */
  justify-content: center;      /* main axis: flex-start | center | flex-end | space-between | space-around | space-evenly */
  align-items: center;          /* cross axis: flex-start | center | flex-end | stretch | baseline */
  align-content: flex-start;    /* multi-line cross axis */
  flex-wrap: wrap;              /* nowrap | wrap | wrap-reverse */
  gap: 16px;                    /* space between items */
}

/* Item */
.item {
  flex: 1;               /* shorthand for flex-grow: 1 */
  flex-grow: 1;          /* how much to grow */
  flex-shrink: 1;        /* how much to shrink */
  flex-basis: 200px;     /* starting size */
  align-self: flex-end;  /* override container align-items */
  order: 2;              /* change visual order */
}
```

### Quick Centering with Flex
```css
.center {
  display: flex;
  justify-content: center;
  align-items: center;
}
```

---

## 10. Grid

Perfect for **2D layouts** (rows AND columns).

```css
/* Container */
.grid {
  display: grid;
  grid-template-columns: 1fr 1fr 1fr;          /* 3 equal columns */
  grid-template-columns: repeat(3, 1fr);        /* same thing */
  grid-template-columns: 200px 1fr 2fr;         /* mixed */
  grid-template-rows: 100px auto;
  gap: 20px;                                    /* row-gap and column-gap */
  grid-template-areas:
    "header header"
    "sidebar main"
    "footer footer";
}

/* Placing items */
.item {
  grid-column: 1 / 3;       /* span from line 1 to 3 */
  grid-column: span 2;       /* span 2 columns */
  grid-row: 1 / 2;
  grid-area: header;         /* use named area */
}

/* Auto-fill responsive grid (no media queries!) */
.auto-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
  gap: 16px;
}
```

---

## 11. Backgrounds

```css
background-color: #f5f5f5;

/* Image */
background-image: url('bg.jpg');
background-size: cover;      /* cover | contain | 100px | 50% */
background-position: center; /* top | bottom | left | right | center */
background-repeat: no-repeat;
background-attachment: fixed; /* parallax effect */

/* Shorthand */
background: url('bg.jpg') center/cover no-repeat #f5f5f5;

/* Gradient */
background: linear-gradient(to right, #667eea, #764ba2);
background: linear-gradient(135deg, #f093fb, #f5576c);
background: radial-gradient(circle, #667eea, #764ba2);

/* Multiple backgrounds */
background:
  url('overlay.png') center/cover,
  linear-gradient(to bottom, #000, #333);
```

---

## 12. Borders & Shadows

```css
/* Borders */
border: 1px solid #ccc;
border-top: 2px dashed red;
border-radius: 8px;
border-radius: 50%;           /* circle */
border-radius: 10px 20px 30px 40px; /* top-left, top-right, bottom-right, bottom-left */

/* Box Shadow */
box-shadow: 0 4px 6px rgba(0,0,0,0.1);
box-shadow: 0 2px 4px rgba(0,0,0,0.1), 0 8px 24px rgba(0,0,0,0.2); /* layered */
box-shadow: inset 0 2px 4px rgba(0,0,0,0.2); /* inner shadow */

/* Text Shadow */
text-shadow: 2px 2px 4px rgba(0,0,0,0.3);
text-shadow: 0 0 10px #00f; /* glow effect */

/* Outline (doesn't affect layout) */
outline: 2px solid blue;
outline-offset: 4px;
```

---

## 13. Transitions & Animations

### Transitions (between two states)

```css
.button {
  background: blue;
  transition: background 0.3s ease;
  /* property | duration | timing-function | delay */
  transition: all 0.3s ease-in-out;
}

.button:hover {
  background: darkblue;
}

/* Timing functions */
transition-timing-function:
  ease          /* slow-fast-slow (default) */
  linear        /* constant speed */
  ease-in       /* slow start */
  ease-out      /* slow end */
  ease-in-out   /* slow start and end */
  cubic-bezier(0.25, 0.1, 0.25, 1); /* custom */
```

### Animations (keyframe-based)

```css
/* Define keyframes */
@keyframes fadeIn {
  from { opacity: 0; transform: translateY(20px); }
  to   { opacity: 1; transform: translateY(0); }
}

@keyframes pulse {
  0%   { transform: scale(1); }
  50%  { transform: scale(1.05); }
  100% { transform: scale(1); }
}

/* Apply animation */
.element {
  animation: fadeIn 0.5s ease forwards;
  /* name | duration | timing | delay | iteration | direction | fill-mode */
  animation: pulse 2s ease-in-out infinite;
}

/* Properties */
animation-name: fadeIn;
animation-duration: 0.5s;
animation-timing-function: ease;
animation-delay: 0.2s;
animation-iteration-count: infinite; /* or a number */
animation-direction: alternate;      /* normal | reverse | alternate */
animation-fill-mode: forwards;       /* none | forwards | backwards | both */
animation-play-state: paused;        /* running | paused */
```

---

## 14. Transforms

```css
/* 2D Transforms */
transform: translateX(20px);
transform: translateY(-10px);
transform: translate(20px, -10px);

transform: scale(1.5);
transform: scaleX(2);

transform: rotate(45deg);
transform: rotate(-90deg);

transform: skewX(15deg);
transform: skewY(10deg);

/* Combine (right to left order) */
transform: translate(-50%, -50%) rotate(45deg) scale(1.2);

/* 3D Transforms */
transform: perspective(500px) rotateX(30deg);
transform: perspective(500px) rotateY(45deg);
transform: translateZ(100px);

/* Transform origin */
transform-origin: center center; /* default */
transform-origin: top left;
transform-origin: 50% 50%;
```

---

## 15. Pseudo-classes & Pseudo-elements

### Pseudo-classes (state-based)

```css
a:hover        { color: blue; }
a:active       { color: red; }
a:visited      { color: purple; }
input:focus    { border-color: blue; }
input:disabled { opacity: 0.5; }
input:checked  { accent-color: green; }

/* Structural */
li:first-child     { font-weight: bold; }
li:last-child      { margin-bottom: 0; }
li:nth-child(2)    { color: red; }
li:nth-child(odd)  { background: #f5f5f5; }
li:nth-child(even) { background: #fff; }
li:nth-child(3n)   { color: blue; }   /* every 3rd */

p:not(.special)    { color: gray; }   /* :not() */
```

### Pseudo-elements (virtual elements)

```css
/* First letter / line */
p::first-letter { font-size: 2em; font-weight: bold; }
p::first-line   { color: gray; }

/* Before / after — requires content property */
.button::before {
  content: "→ ";
}

.card::after {
  content: "";
  display: block;
  height: 2px;
  background: blue;
}

/* Selection */
::selection {
  background: yellow;
  color: black;
}

/* Placeholder */
input::placeholder {
  color: #aaa;
  font-style: italic;
}
```

---

## 16. Variables (Custom Properties)

```css
/* Define on :root (global scope) */
:root {
  --color-primary: #3498db;
  --color-secondary: #2ecc71;
  --color-text: #333;
  --color-bg: #fff;

  --font-body: 'Inter', sans-serif;
  --font-size-base: 1rem;

  --spacing-sm: 8px;
  --spacing-md: 16px;
  --spacing-lg: 32px;

  --radius: 8px;
  --shadow: 0 4px 12px rgba(0,0,0,0.1);
}

/* Use with var() */
.card {
  background: var(--color-bg);
  color: var(--color-text);
  padding: var(--spacing-md);
  border-radius: var(--radius);
  box-shadow: var(--shadow);
}

/* Fallback value */
color: var(--color-primary, #3498db);

/* Override in component scope */
.dark-theme {
  --color-bg: #1a1a2e;
  --color-text: #eee;
}

/* Modify with calc() */
padding: calc(var(--spacing-md) * 2);
```

---

## 17. Responsive Design & Media Queries

### Viewport Units

```css
width: 100vw;       /* 100% of viewport width */
height: 100vh;      /* 100% of viewport height */
font-size: 5vw;     /* fluid typography */

/* Modern: svh/dvh/lvh for mobile browsers */
height: 100dvh;     /* dynamic viewport height */
```

### Media Queries

```css
/* Mobile-first approach (recommended ✅) */
.container {
  padding: 16px;          /* mobile default */
}

@media (min-width: 768px) {
  .container {
    padding: 32px;        /* tablet */
  }
}

@media (min-width: 1024px) {
  .container {
    max-width: 1200px;
    margin: 0 auto;       /* desktop */
  }
}

/* Common breakpoints */
/* xs:   < 480px  */
/* sm:   ≥ 480px  */
/* md:   ≥ 768px  */
/* lg:   ≥ 1024px */
/* xl:   ≥ 1280px */

/* Other query types */
@media (max-width: 767px) { }           /* max-width (desktop-first) */
@media (orientation: landscape) { }     /* landscape */
@media (prefers-color-scheme: dark) { } /* dark mode */
@media (prefers-reduced-motion: reduce) {
  * { animation: none !important; }
}
@media print { }                        /* print styles */

/* Range syntax (modern) */
@media (768px <= width <= 1024px) { }
```

### Fluid Typography with clamp()

```css
/* clamp(min, preferred, max) */
font-size: clamp(1rem, 2.5vw, 2rem);
```

---

## 18. Functions

```css
/* calc() — math with mixed units */
width: calc(100% - 64px);
font-size: calc(1rem + 1vw);
margin: calc(var(--spacing) * 2);

/* clamp() — fluid values */
font-size: clamp(1rem, 4vw, 3rem);
width: clamp(200px, 50%, 800px);

/* min() and max() */
width: min(100%, 600px);
width: max(300px, 50%);

/* var() — CSS variables */
color: var(--primary, blue);

/* rgb() / hsl() / oklch() */
color: rgb(255 128 0 / 0.5);           /* modern syntax */
color: hsl(200deg 80% 50% / 0.8);

/* Gradient functions */
background: linear-gradient(45deg, red, blue);
background: radial-gradient(circle at top, red, blue);
background: conic-gradient(from 90deg, red, blue);

/* url() */
background-image: url('image.jpg');
cursor: url('cursor.png'), auto;

/* env() — environment variables */
padding: env(safe-area-inset-top);    /* for notched phones */

/* counter() — CSS counters */
content: counter(section);
```

---

## 19. Specificity & Cascade

### Specificity Score

```
!important        → overrides everything (avoid overusing)
Inline styles     → 1,0,0,0
ID (#id)          → 0,1,0,0
Class (.class),   → 0,0,1,0
  pseudo-class,
  attribute
Element (p, div), → 0,0,0,1
  pseudo-element
```

```css
/* Specificity examples */
p              { }  /* 0,0,0,1 */
.card          { }  /* 0,0,1,0 */
#hero          { }  /* 0,1,0,0 */
.card p        { }  /* 0,0,1,1 */
#hero .title   { }  /* 0,1,1,0 */
```

### Cascade Order (last wins when equal specificity)
1. User agent styles (browser defaults)
2. Author styles (your CSS)
3. `!important` author styles
4. `!important` user styles

### `@layer` (modern cascade control)

```css
@layer base, components, utilities;

@layer base {
  h1 { font-size: 2rem; }
}

@layer utilities {
  .text-center { text-align: center; }
}
/* utilities layer wins over base, regardless of specificity */
```

### Inheritance

```css
/* These properties inherit by default */
/* color, font-*, line-height, text-*, list-*, cursor, visibility */

/* Force inheritance */
.child { color: inherit; }

/* Reset to initial value */
.element { all: initial; }

/* Revert to browser default */
.element { all: revert; }
```

---

## 20. Advanced Techniques

### CSS Nesting (native, modern browsers)

```css
.card {
  padding: 1rem;

  & h2 {
    font-size: 1.5rem;
  }

  &:hover {
    box-shadow: 0 8px 24px rgba(0,0,0,0.2);
  }

  & .button {
    background: blue;
  }
}
```

### Container Queries

```css
.sidebar {
  container-type: inline-size;
  container-name: sidebar;
}

@container sidebar (min-width: 400px) {
  .card { flex-direction: row; }
}
```

### Scroll Snap

```css
.scroll-container {
  overflow-x: scroll;
  scroll-snap-type: x mandatory;
}

.slide {
  scroll-snap-align: start;
  min-width: 100%;
}
```

### Custom Scrollbar

```css
::-webkit-scrollbar { width: 8px; }
::-webkit-scrollbar-track { background: #f1f1f1; }
::-webkit-scrollbar-thumb { background: #888; border-radius: 4px; }
::-webkit-scrollbar-thumb:hover { background: #555; }
```

### Aspect Ratio

```css
.video-wrapper {
  aspect-ratio: 16 / 9;
  width: 100%;
}

.avatar {
  aspect-ratio: 1;   /* square */
  width: 80px;
}
```

### CSS Shapes & Clip Path

```css
clip-path: circle(50%);
clip-path: polygon(0 0, 100% 0, 100% 80%, 0 100%);
clip-path: inset(10px 20px round 8px);
```

### Filters & Blend Modes

```css
/* Filters */
filter: blur(4px);
filter: brightness(1.2);
filter: contrast(1.5);
filter: grayscale(100%);
filter: sepia(50%);
filter: drop-shadow(2px 4px 8px rgba(0,0,0,0.3));
filter: blur(4px) brightness(0.8);  /* combine */

/* Blend modes */
mix-blend-mode: multiply;
mix-blend-mode: screen;
mix-blend-mode: overlay;
background-blend-mode: overlay;
```

### Logical Properties (RTL-friendly)

```css
/* Instead of top/right/bottom/left */
margin-block: 1rem;        /* top & bottom */
margin-inline: auto;       /* left & right */
padding-block-start: 2rem; /* top */
padding-inline-end: 1rem;  /* right (in LTR) */
border-inline-start: 2px solid blue; /* left border in LTR */
```

### Dark Mode

```css
:root {
  --bg: #fff;
  --text: #333;
}

@media (prefers-color-scheme: dark) {
  :root {
    --bg: #1a1a2e;
    --text: #eee;
  }
}

/* Or toggle with a class */
.dark {
  --bg: #1a1a2e;
  --text: #eee;
}
```

### Performance Tips

```css
/* Use will-change for GPU acceleration (sparingly) */
.animated { will-change: transform, opacity; }

/* Prefer transform/opacity for animations (no layout reflow) */
/* ✅ Good */ transform: translateX(100px);
/* ❌ Avoid */ left: 100px;

/* contain — limit layout recalculations */
.widget { contain: layout style; }

/* content-visibility — skip off-screen rendering */
.section { content-visibility: auto; }
```

---

## 🧰 Quick Reference Cheat Sheet

```css
/* RESET */
*, *::before, *::after { box-sizing: border-box; }
body { margin: 0; }

/* CENTERING */
display: flex; justify-content: center; align-items: center; /* flex */
display: grid; place-items: center;                           /* grid */
margin: 0 auto;                                               /* block */
position: absolute; top: 50%; left: 50%; transform: translate(-50%, -50%);

/* TRUNCATE TEXT */
white-space: nowrap; overflow: hidden; text-overflow: ellipsis;

/* RESPONSIVE IMAGE */
img { max-width: 100%; height: auto; display: block; }

/* HIDE VISUALLY (accessible) */
position: absolute; width: 1px; height: 1px; overflow: hidden; clip: rect(0,0,0,0);

/* SMOOTH SCROLL */
html { scroll-behavior: smooth; }
```

---

## 📚 Resources

- [MDN Web Docs — CSS](https://developer.mozilla.org/en-US/docs/Web/CSS)
- [CSS-Tricks](https://css-tricks.com)
- [Can I Use](https://caniuse.com) — Browser compatibility
- [Flexbox Froggy](https://flexboxfroggy.com) — Learn Flexbox
- [Grid Garden](https://cssgridgarden.com) — Learn Grid
- [CSS Specificity Calculator](https://specificity.keegan.st)

---

<div align="center">

Made with ❤️ — Happy Styling!

</div>
