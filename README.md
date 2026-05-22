# 🎨 CSS Complete Guide — Beginner to Advanced

> A clean, structured reference for everything CSS — with plain-English explanations so anyone can understand it.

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
21. [Quick Reference Cheat Sheet](#-quick-reference-cheat-sheet)

---

## 1. What is CSS?

**CSS** stands for **Cascading Style Sheets**. It is the language used to style HTML pages — controlling things like colors, fonts, sizes, spacing, and layout.

Think of it like this:
- **HTML** is the skeleton (structure)
- **CSS** is the skin and clothes (appearance)
- **JavaScript** is the muscles (behavior)

### Basic Syntax

Every CSS rule has two parts: a **selector** (what to style) and **declarations** (how to style it).

```css
selector {
  property: value;
}
```

- **Selector** — targets the HTML element(s) you want to style
- **Property** — what you want to change (e.g. `color`, `font-size`)
- **Value** — what to set it to (e.g. `red`, `16px`)
- Each declaration ends with a **semicolon** `;`

**Example:**
```css
/* This makes all h1 headings blue and large */
h1 {
  color: steelblue;
  font-size: 2rem;
}
```

---

## 2. Ways to Add CSS

There are 3 ways to write CSS. Each has a different use case.

### ① Inline — written directly on the element
Use for quick one-off overrides. **Not recommended** for large projects.
```html
<p style="color: red; font-size: 16px;">Hello</p>
```

### ② Internal — written inside a `<style>` tag in your HTML file
Useful for single-page projects or quick tests.
```html
<head>
  <style>
    p { color: red; }
  </style>
</head>
```

### ③ External — a separate `.css` file linked to your HTML ✅ Best Practice
This is the standard approach. Keeps your HTML clean and lets you reuse styles across many pages.
```html
<head>
  <link rel="stylesheet" href="styles.css">
</head>
```

> 💡 **Rule of thumb:** Always use external stylesheets. It keeps your code organized and maintainable.

---

## 3. Selectors

Selectors are how you **target** HTML elements. Think of them as a search query — "find these elements and apply these styles."

### Basic Selectors

| Selector | Example | What it targets |
|----------|---------|-----------------|
| Universal | `* { }` | Every single element on the page |
| Element | `p { }` | All `<p>` paragraph tags |
| Class | `.card { }` | Any element with `class="card"` |
| ID | `#hero { }` | The one element with `id="hero"` |

```css
/* Target every element */
* { margin: 0; }

/* Target all paragraphs */
p { color: gray; }

/* Target elements with class="card" */
.card { background: white; }

/* Target the element with id="hero" */
#hero { font-size: 3rem; }
```

> 💡 **Classes** (`.`) can be used on many elements. **IDs** (`#`) should be unique — only one per page.

### Combinators — Selecting Based on Relationship

These let you target elements based on where they sit in the HTML structure.

```css
/* Descendant — targets ANY <p> inside .box, no matter how deep */
.box p { color: blue; }

/* Child — targets ONLY direct <p> children of .box */
.box > p { color: red; }

/* Adjacent sibling — targets the <p> that comes IMMEDIATELY after an <h2> */
h2 + p { font-weight: bold; }

/* General sibling — targets ALL <p> elements that come after an <h2> */
h2 ~ p { color: gray; }
```

### Attribute Selectors — Selecting by HTML Attribute

```css
a[href]              /* any <a> that has an href attribute */
a[href="https://example.com"] /* exact URL match */
a[href^="https"]     /* href starts with "https" (secure links) */
a[href$=".pdf"]      /* href ends with ".pdf" (PDF links) */
a[href*="docs"]      /* href contains the word "docs" */
```

### Grouping — Apply Same Style to Multiple Selectors

```css
/* Instead of writing 3 separate rules, combine with a comma */
h1, h2, h3 {
  font-family: serif;
  color: #222;
}
```

---

## 4. Colors

CSS gives you many ways to define colors. They all work — choose the one you find most readable.

```css
/* Named colors — easy to read, limited options (~140 names) */
color: red;
color: tomato;
color: steelblue;

/* Hex — most common. 6 digits: #RRGGBB (red, green, blue) */
color: #3498db;    /* a nice blue */
color: #ffffff;    /* white */
color: #000;       /* black (shorthand for #000000) */
color: #fff;       /* white shorthand */

/* RGB — specify red, green, blue from 0 to 255 */
color: rgb(52, 152, 219);   /* same blue as above */

/* RGBA — same as RGB but with Alpha (transparency: 0=invisible, 1=solid) */
color: rgba(52, 152, 219, 0.5);   /* 50% transparent blue */
color: rgba(0, 0, 0, 0.3);        /* semi-transparent black overlay */

/* HSL — Hue (color wheel 0-360°), Saturation (%), Lightness (%) */
/* Great for making color variations! */
color: hsl(204, 70%, 53%);    /* blue */
color: hsl(204, 70%, 30%);    /* darker blue (lower lightness) */
color: hsl(204, 70%, 80%);    /* lighter blue (higher lightness) */

/* HSLA — HSL with transparency */
color: hsla(204, 70%, 53%, 0.8);

/* Modern oklch — best for accessible color palettes (CSS Color Level 4) */
color: oklch(60% 0.15 230);
```

> 💡 **When to use which?**
> - `#hex` — quick, copy-paste from design tools
> - `rgba()` — when you need transparency
> - `hsl()` — when you want to create color variations easily

---

## 5. Typography

Typography controls how your text looks. Good typography makes your site readable and professional.

```css
/* FONT FAMILY — which typeface to use */
/* Always list fallback fonts in case the first isn't available */
font-family: 'Georgia', serif;
font-family: 'Helvetica Neue', Arial, sans-serif;
font-family: 'Courier New', monospace;

/* FONT SIZE — how big the text is */
font-size: 16px;       /* fixed pixels */
font-size: 1rem;       /* relative to root font size (html element, usually 16px) */
font-size: 1.2em;      /* relative to the PARENT element's font size */
/* rem is usually safer than em because it doesn't compound */

/* FONT WEIGHT — how thick/bold the text is */
font-weight: normal;   /* same as 400 */
font-weight: bold;     /* same as 700 */
font-weight: 300;      /* light */
font-weight: 600;      /* semi-bold */
font-weight: 900;      /* black / extra bold */

/* FONT STYLE */
font-style: italic;
font-style: normal;    /* removes italic */

/* LINE HEIGHT — vertical space between lines (affects readability a lot!) */
line-height: 1;        /* tight — text lines touch */
line-height: 1.6;      /* comfortable reading (recommended) */
line-height: 2;        /* very spacious / airy */

/* LETTER SPACING — space between characters */
letter-spacing: 0.05em;   /* slightly spread out */
letter-spacing: -0.02em;  /* tight, good for large headings */

/* WORD SPACING — space between words */
word-spacing: 4px;

/* TEXT ALIGNMENT */
text-align: left;      /* default for most languages */
text-align: center;    /* centered */
text-align: right;
text-align: justify;   /* spreads text to fill full width */

/* TEXT DECORATION — underlines, strikethroughs etc. */
text-decoration: underline;
text-decoration: line-through;   /* strikethrough */
text-decoration: none;           /* removes underline from links! */

/* TEXT TRANSFORM — change capitalization with CSS */
text-transform: uppercase;    /* ALL CAPS */
text-transform: lowercase;    /* all lowercase */
text-transform: capitalize;   /* First Letter Of Each Word */

/* TEXT OVERFLOW — what to do when text is too long for its container */
white-space: nowrap;         /* prevent wrapping */
overflow: hidden;            /* hide overflowing text */
text-overflow: ellipsis;     /* show "..." at the end */
/* These 3 are always used together for the ellipsis effect */

/* IMPORT GOOGLE FONTS — put at top of your CSS file */
@import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;700&display=swap');
```

---

## 6. Box Model

**This is one of the most important concepts in CSS.** Every HTML element is a rectangular box made of 4 layers:

```
┌──────────────────────────────────┐
│             MARGIN               │  ← Space OUTSIDE the element (pushes other elements away)
│   ┌──────────────────────────┐   │
│   │          BORDER          │   │  ← The visible edge/outline
│   │   ┌──────────────────┐   │   │
│   │   │     PADDING      │   │   │  ← Space INSIDE the element (between content and border)
│   │   │  ┌────────────┐  │   │   │
│   │   │  │  CONTENT   │  │   │   │  ← Your actual text, image, etc.
│   │   │  └────────────┘  │   │   │
│   │   └──────────────────┘   │   │
│   └──────────────────────────┘   │
└──────────────────────────────────┘
```

- **Content** — the actual stuff (text, image)
- **Padding** — breathing room *inside* the box (between content and border)
- **Border** — the visible line around the box
- **Margin** — space *outside* the box (between this element and others)

```css
.box {
  width: 300px;
  height: 200px;

  /* PADDING — space inside */
  padding: 20px;                /* all 4 sides = 20px */
  padding: 10px 20px;           /* top & bottom = 10px, left & right = 20px */
  padding: 10px 20px 15px 5px;  /* top, right, bottom, left (clockwise) */

  /* MARGIN — space outside */
  margin: 20px;
  margin: 0 auto;               /* top/bottom = 0, left/right = auto → centers the box! */

  /* BORDER */
  border: 2px solid #333;       /* thickness, style, color */
  border-top: 1px dashed red;   /* target one side */
  border-radius: 8px;           /* rounded corners */
  border-radius: 50%;           /* circle! (works on equal width/height) */

  /* BOX SIZING — very important! */
  box-sizing: border-box;
  /* By default, width/height only counts the content.
     border-box makes width/height INCLUDE padding and border.
     This makes sizing much more predictable. Always use it! */
}
```

> 💡 **Always put this at the top of your stylesheet:**
> ```css
> *, *::before, *::after {
>   box-sizing: border-box;
> }
> ```
> This makes all elements use `border-box` sizing, which is much easier to work with.

---

## 7. Display & Visibility

The `display` property controls **how an element behaves in the layout flow**.

```css
/* BLOCK — takes up the full width of its container, starts on a new line */
/* Examples: <div>, <p>, <h1>, <section> are block by default */
display: block;

/* INLINE — only takes up as much width as its content, flows with text */
/* You CANNOT set width or height on inline elements */
/* Examples: <span>, <a>, <strong> are inline by default */
display: inline;

/* INLINE-BLOCK — flows with text BUT supports width and height */
/* Great for buttons or icons in a line of text */
display: inline-block;

/* FLEX — activates Flexbox layout (see Section 9) */
display: flex;

/* GRID — activates Grid layout (see Section 10) */
display: grid;

/* NONE — completely removes the element from the page (no space reserved) */
display: none;
/* Use this to show/hide elements with JavaScript */
```

### Hiding Elements — 3 Different Ways

| Method | Visible? | Takes Space? | Clickable? |
|--------|----------|--------------|------------|
| `display: none` | ❌ No | ❌ No | ❌ No |
| `visibility: hidden` | ❌ No | ✅ Yes | ❌ No |
| `opacity: 0` | ❌ No | ✅ Yes | ✅ Yes |

```css
display: none;        /* Gone from layout completely */
visibility: hidden;   /* Invisible, but the space it occupied remains */
opacity: 0;           /* Invisible, space remains, and it can still receive clicks! */
```

### Overflow — What Happens When Content is Too Big

```css
overflow: visible;    /* Content spills out of the box (default) */
overflow: hidden;     /* Extra content is cut off / clipped */
overflow: scroll;     /* Always shows scrollbars */
overflow: auto;       /* Shows scrollbar only when content overflows (best choice) */

overflow-x: hidden;   /* Control horizontal overflow separately */
overflow-y: auto;     /* Control vertical overflow separately */
```

---

## 8. Positioning

Positioning lets you **move elements out of the normal document flow** and place them exactly where you want.

```css
/* STATIC — the default. Elements stack normally, top/left/right/bottom have no effect */
position: static;

/* RELATIVE — moves the element RELATIVE to where it would normally be */
/* Other elements don't move — the original space is preserved */
position: relative;
top: 10px;     /* move down 10px from its normal position */
left: 20px;    /* move right 20px from its normal position */

/* ABSOLUTE — removes the element from normal flow and positions it relative to
   its NEAREST ANCESTOR that has position: relative (or absolute/fixed) */
/* If no ancestor has positioning, it's relative to the page */
position: absolute;
top: 0;
right: 0;      /* stick to top-right corner of its container */

/* FIXED — positioned relative to the BROWSER WINDOW */
/* Stays in place even when the user scrolls */
/* Great for: sticky navbars, floating chat buttons, cookie banners */
position: fixed;
bottom: 20px;
right: 20px;

/* STICKY — acts like relative UNTIL the user scrolls past a point, then becomes fixed */
/* Perfect for sticky table headers or section titles */
position: sticky;
top: 0;         /* sticks to the top of the viewport when scrolled to */

/* Z-INDEX — controls stacking order (which element appears on top) */
/* Higher number = in front. Only works on positioned elements (not static) */
z-index: 10;
z-index: 999;   /* common for modals, dropdowns, tooltips */
z-index: -1;    /* behind other elements */
```

> 💡 **Common pattern:** Set `position: relative` on a parent, then `position: absolute` on a child to place the child anywhere *inside* the parent.

---

## 9. Flexbox

Flexbox is a **layout system for arranging items in a single row or column**. It makes alignment and spacing incredibly easy.

Think of it like a rubber band — items stretch and align within a container.

```
FLEX CONTAINER
┌────────────────────────────────────────┐
│  ┌──────┐  ┌──────┐  ┌──────┐         │
│  │Item 1│  │Item 2│  │Item 3│         │
│  └──────┘  └──────┘  └──────┘         │
└────────────────────────────────────────┘
       → main axis (row direction)
```

### Container Properties (on the parent)

```css
.container {
  display: flex;  /* Activates flexbox! Children become "flex items" */

  /* DIRECTION — which way do items flow? */
  flex-direction: row;            /* → left to right (default) */
  flex-direction: row-reverse;    /* ← right to left */
  flex-direction: column;         /* ↓ top to bottom */
  flex-direction: column-reverse; /* ↑ bottom to top */

  /* JUSTIFY-CONTENT — alignment along the MAIN axis (horizontal in row) */
  justify-content: flex-start;    /* pack items to the start */
  justify-content: flex-end;      /* pack items to the end */
  justify-content: center;        /* center all items */
  justify-content: space-between; /* first and last at edges, space in between */
  justify-content: space-around;  /* equal space around each item */
  justify-content: space-evenly;  /* perfectly equal space between all */

  /* ALIGN-ITEMS — alignment along the CROSS axis (vertical in row) */
  align-items: stretch;           /* items stretch to fill container height (default) */
  align-items: flex-start;        /* align to top */
  align-items: flex-end;          /* align to bottom */
  align-items: center;            /* vertically center */
  align-items: baseline;          /* align by text baseline */

  /* WRAP — what happens when items don't fit? */
  flex-wrap: nowrap;   /* all on one line, may overflow (default) */
  flex-wrap: wrap;     /* items wrap to next line */

  /* GAP — space between items (modern, preferred over margin hacks) */
  gap: 16px;           /* same gap in all directions */
  gap: 10px 20px;      /* row-gap, column-gap */
}
```

### Item Properties (on the children)

```css
.item {
  /* FLEX — shorthand for grow, shrink, basis */
  flex: 1;              /* item grows to fill available space equally */
  flex: 0 0 200px;      /* don't grow, don't shrink, stay 200px wide */

  flex-grow: 1;         /* how much the item GROWS relative to siblings (0 = no grow) */
  flex-shrink: 1;       /* how much the item SHRINKS when space is tight (0 = no shrink) */
  flex-basis: 200px;    /* starting size before growing/shrinking */

  /* ALIGN-SELF — override the container's align-items for this one item */
  align-self: flex-start;
  align-self: center;

  /* ORDER — change the visual order without changing HTML */
  order: 1;   /* default is 0. Lower numbers appear first */
}
```

### Most Common Flexbox Patterns

```css
/* ✅ Center anything — the most useful CSS snippet */
.center {
  display: flex;
  justify-content: center;
  align-items: center;
}

/* ✅ Navigation bar — logo left, links right */
nav {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

/* ✅ Card row that wraps on small screens */
.cards {
  display: flex;
  flex-wrap: wrap;
  gap: 16px;
}
.card {
  flex: 1 1 250px; /* grow, shrink, minimum 250px */
}
```

---

## 10. Grid

CSS Grid is a **layout system for arranging items in rows AND columns** at the same time. It's the most powerful layout tool in CSS.

Think of it like a spreadsheet — you define rows and columns, then place items in cells.

```
GRID LAYOUT
┌──────────┬──────────┬──────────┐
│  Col 1   │  Col 2   │  Col 3   │  Row 1
├──────────┼──────────┼──────────┤
│  Col 1   │  Col 2   │  Col 3   │  Row 2
└──────────┴──────────┴──────────┘
```

### Container Properties

```css
.grid {
  display: grid; /* Activates grid! */

  /* DEFINE COLUMNS */
  grid-template-columns: 200px 200px 200px;    /* 3 fixed columns */
  grid-template-columns: 1fr 1fr 1fr;          /* 3 equal flexible columns (fr = fraction) */
  grid-template-columns: repeat(3, 1fr);       /* same — repeat shorthand */
  grid-template-columns: 200px 1fr 2fr;        /* fixed + 2 flexible */
  /* 1fr means "1 part of the available space"
     So 1fr 2fr = first column gets 1/3, second gets 2/3 */

  /* DEFINE ROWS */
  grid-template-rows: 100px auto 50px;  /* header, flexible middle, footer */

  /* GAP — space between rows and columns */
  gap: 20px;            /* same in all directions */
  row-gap: 10px;        /* space between rows only */
  column-gap: 20px;     /* space between columns only */

  /* NAMED AREAS — give grid areas human-readable names */
  grid-template-areas:
    "header  header"    /* row 1: header spans both columns */
    "sidebar main"      /* row 2: sidebar left, main right */
    "footer  footer";   /* row 3: footer spans both columns */
}
```

### Item Properties

```css
/* Placing items by grid lines */
.item {
  grid-column: 1 / 3;     /* span from column line 1 to line 3 (= 2 columns wide) */
  grid-column: span 2;    /* span 2 columns (simpler syntax) */
  grid-row: 1 / 2;        /* span from row line 1 to line 2 */
}

/* Placing items by named area */
.header  { grid-area: header; }
.sidebar { grid-area: sidebar; }
.main    { grid-area: main; }
.footer  { grid-area: footer; }
```

### Most Useful Grid Pattern — Auto-Responsive

```css
/* This creates a responsive grid with NO media queries!
   Items are at least 250px wide and fill available space equally */
.auto-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
  gap: 16px;
}
/* auto-fill: create as many columns as fit
   minmax(250px, 1fr): each column is at least 250px, at most 1 fraction */
```

> 💡 **Flexbox vs Grid:**
> - Use **Flexbox** for 1D layouts (a row of buttons, a nav bar, a list)
> - Use **Grid** for 2D layouts (a full page layout, a photo gallery, a dashboard)

---

## 11. Backgrounds

```css
/* SOLID COLOR */
background-color: #f5f5f5;
background-color: rgba(0, 0, 0, 0.5); /* semi-transparent overlay */

/* BACKGROUND IMAGE */
background-image: url('photo.jpg');

/* How the image fits the element */
background-size: auto;     /* original size (default) */
background-size: cover;    /* scale up to cover the whole area (may crop) */
background-size: contain;  /* fit inside without cropping (may leave gaps) */
background-size: 100% 100%; /* stretch to fill (may distort) */

/* Where to position the image */
background-position: center;        /* center of the box */
background-position: top left;
background-position: 50% 30%;       /* x% from left, y% from top */

/* Should it tile/repeat? */
background-repeat: repeat;      /* tile in both directions (default) */
background-repeat: no-repeat;   /* show once, no tiling */
background-repeat: repeat-x;    /* tile only horizontally */

/* Does it scroll with the page or stay fixed? */
background-attachment: scroll;  /* moves with the page (default) */
background-attachment: fixed;   /* stays in place = parallax effect! */

/* SHORTHAND — write all in one line */
background: url('photo.jpg') center/cover no-repeat #f5f5f5;
/*          image            position/size repeat    fallback-color */

/* GRADIENTS — smooth color transitions, no image file needed! */

/* Linear gradient — color changes in a straight line */
background: linear-gradient(to right, #667eea, #764ba2); /* left→right */
background: linear-gradient(to bottom, white, gray);     /* top→bottom */
background: linear-gradient(135deg, #f093fb, #f5576c);   /* diagonal */
background: linear-gradient(to right, red, yellow, green); /* 3 colors */

/* Radial gradient — color radiates from a center point */
background: radial-gradient(circle, #667eea, #764ba2);
background: radial-gradient(ellipse at top, #eee, #333);

/* MULTIPLE BACKGROUNDS — layer them (first one is on top) */
background:
  url('overlay.png') center/cover,
  linear-gradient(to bottom, #000, #333);
```

---

## 12. Borders & Shadows

### Borders

```css
/* BORDER SHORTHAND: thickness | style | color */
border: 1px solid #ccc;
border: 3px dashed red;
border: 2px dotted blue;

/* Target individual sides */
border-top: 2px solid black;
border-right: none;
border-bottom: 1px solid #eee;
border-left: 4px solid blue;  /* left accent border — popular design pattern */

/* BORDER RADIUS — rounded corners */
border-radius: 4px;     /* slightly rounded */
border-radius: 12px;    /* noticeably rounded */
border-radius: 50%;     /* circle (only works if width === height) */
border-radius: 999px;   /* pill shape (for buttons) */

/* Each corner separately: top-left, top-right, bottom-right, bottom-left */
border-radius: 10px 20px 30px 40px;
```

### Shadows

```css
/* BOX SHADOW — adds a shadow around the element */
/* syntax: x-offset  y-offset  blur  spread  color */
box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
/* x=0 (no horizontal shift), y=4px (shadow is below), blur=6px, 10% black */

/* Multiple layers — creates depth */
box-shadow:
  0 1px 3px rgba(0,0,0,0.1),
  0 8px 24px rgba(0,0,0,0.15);

/* Inset shadow — shadow appears INSIDE the element */
box-shadow: inset 0 2px 4px rgba(0,0,0,0.2);

/* Colored glow effect */
box-shadow: 0 0 20px rgba(100, 200, 255, 0.6);

/* TEXT SHADOW — shadow on text */
/* syntax: x-offset  y-offset  blur  color */
text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.3);
text-shadow: 0 0 10px #00aaff;  /* glowing text effect */

/* OUTLINE — like a border but outside the box, doesn't affect layout */
/* Used mainly for accessibility focus indicators */
outline: 2px solid blue;
outline-offset: 4px;   /* gap between element and outline */
outline: none;          /* removes default browser focus outline — add a custom one! */
```

---

## 13. Transitions & Animations

### Transitions — Smooth Change Between Two States

A transition smoothly animates a property when it changes (e.g. on hover).

```css
.button {
  background: royalblue;
  padding: 12px 24px;

  /* Add transition on the element, NOT on :hover */
  transition: background 0.3s ease;
  /* property | duration | timing-function */

  /* Transition multiple properties */
  transition: background 0.3s ease, transform 0.2s ease;

  /* Transition ALL changing properties */
  transition: all 0.3s ease-in-out;
}

.button:hover {
  background: darkblue;
  transform: translateY(-2px); /* lifts up on hover */
}
```

### Timing Functions — How Fast/Slow the Animation Goes

```css
transition-timing-function: ease;          /* slow → fast → slow (default, natural) */
transition-timing-function: linear;        /* constant speed */
transition-timing-function: ease-in;       /* starts slow, ends fast */
transition-timing-function: ease-out;      /* starts fast, ends slow (feels responsive) */
transition-timing-function: ease-in-out;   /* slow start and slow end */
transition-timing-function: cubic-bezier(0.25, 0.1, 0.25, 1); /* custom curve */
```

### Animations — Multi-Step, Repeatable Motion

Animations use `@keyframes` to define multiple steps, and can loop, reverse, and more.

```css
/* STEP 1: Define the animation with @keyframes */
@keyframes fadeIn {
  from {
    opacity: 0;
    transform: translateY(20px);  /* start 20px below */
  }
  to {
    opacity: 1;
    transform: translateY(0);     /* end at normal position */
  }
}

/* You can use percentages for more control */
@keyframes bounce {
  0%   { transform: translateY(0); }
  50%  { transform: translateY(-20px); }  /* up */
  100% { transform: translateY(0); }
}

@keyframes pulse {
  0%, 100% { transform: scale(1); }
  50%       { transform: scale(1.05); }
}

/* STEP 2: Apply the animation to an element */
.element {
  animation: fadeIn 0.5s ease forwards;
  /* name | duration | timing | fill-mode */
}

/* Full animation shorthand */
animation: bounce 1s ease-in-out infinite;
/* name | duration | timing | iteration-count */

/* All animation properties */
animation-name: fadeIn;
animation-duration: 0.5s;
animation-timing-function: ease;
animation-delay: 0.2s;           /* wait before starting */
animation-iteration-count: 3;    /* play 3 times */
animation-iteration-count: infinite; /* loop forever */
animation-direction: normal;     /* normal | reverse | alternate | alternate-reverse */
animation-fill-mode: forwards;   /* keep the final state after animation ends */
animation-play-state: paused;    /* pause with JavaScript */
```

> 💡 **`animation-fill-mode: forwards`** — without this, the element snaps back to its original state when the animation ends. Use `forwards` to keep the final frame.

---

## 14. Transforms

Transforms let you **move, rotate, scale, and skew** elements visually without affecting layout. Other elements don't move.

```css
/* TRANSLATE — move an element */
transform: translateX(50px);          /* move right 50px */
transform: translateX(-50px);         /* move left 50px */
transform: translateY(20px);          /* move down 20px */
transform: translate(50px, -20px);    /* move right 50px AND up 20px */
transform: translate(-50%, -50%);     /* move left & up by 50% of its OWN size (centering trick!) */

/* SCALE — resize an element */
transform: scale(1.5);     /* 150% size */
transform: scale(0.8);     /* 80% size */
transform: scaleX(2);      /* double width only */
transform: scaleY(0.5);    /* half height only */

/* ROTATE — spin an element */
transform: rotate(45deg);    /* 45° clockwise */
transform: rotate(-90deg);   /* 90° counter-clockwise */
transform: rotate(0.5turn);  /* half turn = 180° */

/* SKEW — tilt/slant an element */
transform: skewX(15deg);   /* tilt horizontally */
transform: skewY(10deg);   /* tilt vertically */

/* COMBINE TRANSFORMS — apply multiple at once (order matters!) */
transform: translateY(-5px) scale(1.1) rotate(5deg);

/* 3D TRANSFORMS */
transform: perspective(500px) rotateY(45deg);  /* 3D flip */
transform: perspective(500px) rotateX(30deg);

/* TRANSFORM ORIGIN — the point the transform happens around */
transform-origin: center center;   /* default — rotates around center */
transform-origin: top left;        /* rotates around top-left corner */
transform-origin: 0% 100%;        /* bottom-left corner */
```

---

## 15. Pseudo-classes & Pseudo-elements

### Pseudo-classes — Style Based on State or Position

Pseudo-classes start with a single colon `:` and target elements in a specific **state** or **position**.

```css
/* USER INTERACTION STATES */
a:hover    { color: blue; }      /* mouse is hovering over it */
a:active   { color: red; }       /* being clicked right now */
a:visited  { color: purple; }    /* link has been visited before */
button:focus { outline: 2px solid blue; } /* keyboard or click focus */
input:focus  { border-color: blue; }

/* FORM STATES */
input:disabled  { opacity: 0.5; cursor: not-allowed; }
input:checked   { accent-color: green; }   /* for checkboxes/radios */
input:required  { border-color: orange; }
input:valid     { border-color: green; }
input:invalid   { border-color: red; }

/* STRUCTURAL — position in the DOM */
li:first-child  { font-weight: bold; }     /* first item in a list */
li:last-child   { margin-bottom: 0; }      /* last item in a list */

li:nth-child(2)    { color: red; }         /* exactly the 2nd item */
li:nth-child(odd)  { background: #f5f5f5; } /* 1st, 3rd, 5th... */
li:nth-child(even) { background: white; }   /* 2nd, 4th, 6th... */
li:nth-child(3n)   { color: blue; }         /* every 3rd item */
li:nth-child(3n+1) { color: green; }        /* 1st, 4th, 7th... */

p:first-of-type { font-size: 1.2em; }     /* first <p> among siblings */
p:last-of-type  { margin-bottom: 0; }

/* NEGATION — target everything EXCEPT */
p:not(.special)        { color: gray; }   /* all p except .special */
li:not(:last-child)    { border-bottom: 1px solid #eee; } /* dividers between items */
```

### Pseudo-elements — Create Virtual Elements with CSS

Pseudo-elements start with double colon `::` and let you style **parts of an element** or **inject content** without touching the HTML.

```css
/* FIRST LETTER & FIRST LINE */
p::first-letter {
  font-size: 3em;
  float: left;
  font-weight: bold;
  /* Creates a drop-cap effect! */
}
p::first-line {
  font-weight: bold;
  color: #333;
}

/* BEFORE & AFTER — inject content before/after an element */
/* MUST have the content property (can be empty string) */
.button::before {
  content: "→ ";    /* add an arrow before button text */
}

.card::after {
  content: "";        /* empty — used for decorative shapes */
  display: block;
  height: 3px;
  background: linear-gradient(to right, blue, purple);
  /* adds a colored line after the card */
}

/* Counter example */
li::before {
  content: counter(list-counter) ". ";  /* custom numbering */
}

/* SELECTION — style highlighted/selected text */
::selection {
  background: yellow;
  color: black;
}

/* PLACEHOLDER — style input placeholder text */
input::placeholder {
  color: #aaa;
  font-style: italic;
}

/* SCROLLBAR (Webkit/Chrome browsers) */
::-webkit-scrollbar       { width: 8px; }
::-webkit-scrollbar-thumb { background: #888; border-radius: 4px; }
```

---

## 16. Variables (Custom Properties)

CSS Variables (officially called **Custom Properties**) let you store values and reuse them everywhere. Change it in one place, it updates everywhere.

```css
/* DEFINE VARIABLES on :root so they're available globally */
:root {
  /* Colors */
  --color-primary:    #3498db;
  --color-secondary:  #2ecc71;
  --color-danger:     #e74c3c;
  --color-text:       #333333;
  --color-text-muted: #888888;
  --color-bg:         #ffffff;
  --color-surface:    #f8f9fa;

  /* Typography */
  --font-body:    'Inter', sans-serif;
  --font-heading: 'Georgia', serif;
  --font-size-sm: 0.875rem;   /* 14px */
  --font-size-md: 1rem;       /* 16px */
  --font-size-lg: 1.25rem;    /* 20px */
  --font-size-xl: 2rem;       /* 32px */

  /* Spacing */
  --space-xs:  4px;
  --space-sm:  8px;
  --space-md: 16px;
  --space-lg: 32px;
  --space-xl: 64px;

  /* Misc */
  --radius:    8px;
  --radius-lg: 16px;
  --shadow-sm: 0 1px 3px rgba(0,0,0,0.1);
  --shadow-md: 0 4px 12px rgba(0,0,0,0.15);
  --shadow-lg: 0 8px 24px rgba(0,0,0,0.2);

  --transition: 0.3s ease;
}

/* USE variables with var() */
.card {
  background: var(--color-bg);
  color: var(--color-text);
  padding: var(--space-md);
  border-radius: var(--radius);
  box-shadow: var(--shadow-md);
  font-family: var(--font-body);
  transition: box-shadow var(--transition);
}

.card:hover {
  box-shadow: var(--shadow-lg);
}

/* FALLBACK VALUE — second argument is used if variable doesn't exist */
color: var(--color-accent, royalblue);

/* OVERRIDE variables in a local scope */
.dark-theme {
  --color-bg:   #1a1a2e;
  --color-text: #eeeeee;
  /* Now any element inside .dark-theme gets dark colors! */
}

/* COMBINE with calc() */
padding: calc(var(--space-md) * 2);   /* 32px */
font-size: calc(var(--font-size-md) * 1.5); /* 24px */
```

> 💡 **Why use variables?**
> - Change your whole color scheme by editing one line
> - Consistent spacing and sizing everywhere
> - Easy dark mode with variable overrides
> - Better than repeating `#3498db` in 50 places

---

## 17. Responsive Design & Media Queries

Responsive design means your site **looks good on all screen sizes** — phone, tablet, and desktop.

### Viewport Units — Sizes Relative to the Screen

```css
/* vw = viewport width, vh = viewport height */
width: 100vw;        /* full screen width */
height: 100vh;       /* full screen height */
font-size: 5vw;      /* font scales with screen width */
padding: 5vmin;      /* relative to the smaller dimension */

/* Modern units for mobile browsers (handle address bar correctly) */
height: 100dvh;      /* dynamic viewport height — use this for full-height mobile layouts */
```

### Media Queries — Apply Styles Based on Screen Size

Media queries are like `if statements` for your CSS — "if the screen is this wide, apply these styles."

```css
/* MOBILE-FIRST APPROACH ✅ (recommended) */
/* Write styles for mobile by default, then add styles for larger screens */

.container {
  padding: 16px;        /* mobile: small padding */
  font-size: 1rem;
}

/* Tablet and up (768px wide or more) */
@media (min-width: 768px) {
  .container {
    padding: 32px;      /* more room on tablet */
    font-size: 1.1rem;
  }
}

/* Desktop and up (1024px wide or more) */
@media (min-width: 1024px) {
  .container {
    max-width: 1200px;
    margin: 0 auto;     /* center the container */
    font-size: 1.2rem;
  }
}

/* Wide desktop (1280px and up) */
@media (min-width: 1280px) {
  .container {
    max-width: 1400px;
  }
}
```

### Common Breakpoints

```
Mobile:  < 768px   (default / no media query needed in mobile-first)
Tablet:  ≥ 768px
Desktop: ≥ 1024px
Wide:    ≥ 1280px
```

### Other Media Query Types

```css
/* ORIENTATION */
@media (orientation: landscape) {
  /* styles when phone is turned sideways */
}

/* DARK MODE — automatically detect OS dark mode preference */
@media (prefers-color-scheme: dark) {
  :root {
    --color-bg: #1a1a2e;
    --color-text: #eeeeee;
  }
}

/* REDUCED MOTION — accessibility: don't animate for users who prefer less motion */
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: 0.01ms !important;
    transition-duration: 0.01ms !important;
  }
}

/* PRINT — styles only applied when printing the page */
@media print {
  nav, footer, .ads { display: none; }
  body { color: black; background: white; }
}

/* RANGE SYNTAX (modern, cleaner) */
@media (768px <= width <= 1024px) { /* tablet only */ }
```

### Fluid Typography with clamp()

```css
/* clamp(minimum, preferred, maximum) */
/* Font size scales smoothly between 1rem and 3rem */
font-size: clamp(1rem, 2.5vw + 0.5rem, 3rem);
/*                min   fluid preferred  max */
```

---

## 18. Functions

CSS has built-in functions that do math, handle values, and more.

```css
/* calc() — do math with CSS values, including MIXED units! */
width: calc(100% - 64px);          /* full width minus 64px sidebar */
font-size: calc(1rem + 1vw);       /* base size plus viewport scaling */
margin: calc(var(--space-md) * 2); /* double a variable */
height: calc(100vh - 80px);        /* full screen minus 80px header */

/* clamp(min, preferred, max) — value stays between a min and max */
font-size: clamp(1rem, 4vw, 3rem);    /* fluid: min 1rem, max 3rem */
width: clamp(200px, 50%, 800px);      /* min 200px, max 800px */
padding: clamp(1rem, 5%, 3rem);       /* adaptive padding */

/* min() — use the SMALLER of the values */
width: min(100%, 600px);    /* 100% on small screens, max 600px on large */

/* max() — use the LARGER of the values */
font-size: max(12px, 1vw);  /* never smaller than 12px, scales up with viewport */

/* var() — use a CSS variable */
color: var(--color-primary);
color: var(--color-primary, #3498db);  /* with fallback */

/* Modern color functions */
color: rgb(255 128 0 / 0.5);           /* red green blue / alpha (modern space syntax) */
color: hsl(200deg 80% 50% / 0.8);     /* hue saturation lightness / alpha */
color: oklch(60% 0.15 230);           /* perceptually uniform color space */

/* Gradient functions */
background: linear-gradient(45deg, red, blue);
background: radial-gradient(circle at top, red, blue);
background: conic-gradient(from 90deg, red, yellow, green, red);

/* url() — reference an external file */
background-image: url('images/bg.jpg');
cursor: url('icons/cursor.png'), auto;

/* env() — access environment variables (mainly for notched phones) */
padding-top: env(safe-area-inset-top);
padding-bottom: env(safe-area-inset-bottom);

/* counter() — CSS-only counters */
counter-reset: section;       /* reset on parent */
counter-increment: section;   /* increment on each child */
content: "Section " counter(section) ": "; /* display the count */
```

---

## 19. Specificity & Cascade

When two CSS rules target the same element, the browser needs to decide **which one wins**. This is determined by **specificity** and the **cascade**.

### The Cascade — Order of Priority

The browser applies styles in this priority (higher = wins):

```
1. Browser default styles         (lowest priority)
2. External stylesheets
3. Internal <style> tag
4. Inline styles (style="...")
5. !important declarations        (highest priority, use sparingly!)
```

When two rules have the **same cascade level**, the one written **later in the file wins**.

### Specificity — How Specific is Your Selector?

Think of specificity as a score `(a, b, c, d)`:

| Type | Score | Example |
|------|-------|---------|
| `!important` | Always wins | `color: red !important` |
| Inline style | `(1,0,0,0)` | `style="color:red"` |
| ID selector | `(0,1,0,0)` | `#header { }` |
| Class, pseudo-class, attribute | `(0,0,1,0)` | `.card { }` `:hover { }` `[type] { }` |
| Element, pseudo-element | `(0,0,0,1)` | `p { }` `::before { }` |
| Universal `*` | `(0,0,0,0)` | No specificity |

```css
/* Low specificity — easy to override */
p              { color: gray; }   /* (0,0,0,1) */
.card          { color: blue; }   /* (0,0,1,0) — wins over p */
#hero          { color: green; }  /* (0,1,0,0) — wins over .card */

/* Combined selectors add their scores */
.card p        { color: red; }    /* (0,0,1,1) */
#hero .title   { color: pink; }   /* (0,1,1,0) — wins over .card p */

/* !important — nuclear option. Avoid unless necessary */
p { color: red !important; }      /* overrides everything */
```

> 💡 **Tips:**
> - Prefer classes over IDs for styling (easier to override)
> - Avoid `!important` — it makes CSS hard to maintain
> - More specific selectors aren't always better

### Inheritance — Properties That Pass Down

Some CSS properties automatically apply to child elements:

```css
/* These properties INHERIT by default (pass down to children): */
/* color, font-family, font-size, font-weight, font-style,
   line-height, letter-spacing, text-align, text-transform,
   list-style, cursor, visibility */

/* Non-inheriting properties: margin, padding, border, background,
   width, height, display, position, etc. */

/* Force inheritance */
.child { color: inherit; }        /* use parent's color */
.child { font-size: inherit; }

/* Reset to the property's default initial value */
.element { color: initial; }      /* black (initial for color) */

/* Reset to what the browser would normally apply */
.element { color: revert; }

/* Reset ALL properties at once */
.element { all: initial; }        /* danger! resets everything */
```

### Modern Cascade Layers

```css
/* @layer lets you explicitly control which styles win */
@layer base, components, utilities;
/* utilities beats components beats base — regardless of specificity! */

@layer base {
  h1 { font-size: 2rem; color: black; }
}

@layer utilities {
  .text-red { color: red; }  /* wins over base, even with lower specificity */
}
```

---

## 20. Advanced Techniques

### CSS Nesting (native, no preprocessor needed)

Write related styles together without repeating selectors. Supported in modern browsers.

```css
/* Without nesting — repetitive */
.card { padding: 1rem; }
.card h2 { font-size: 1.5rem; }
.card:hover { box-shadow: 0 8px 24px rgba(0,0,0,0.2); }
.card .button { background: blue; }

/* With nesting — clean! */
.card {
  padding: 1rem;

  & h2 {             /* & refers to the parent (.card) */
    font-size: 1.5rem;
  }

  &:hover {           /* .card:hover */
    box-shadow: 0 8px 24px rgba(0,0,0,0.2);
  }

  & .button {         /* .card .button */
    background: blue;
  }

  @media (min-width: 768px) {  /* nest media queries too! */
    padding: 2rem;
  }
}
```

### Container Queries — Respond to Parent Size (not screen size)

Media queries respond to the screen width. Container queries respond to the **parent element's width**. Much more powerful for reusable components.

```css
/* Step 1: Make the parent a "container" */
.sidebar {
  container-type: inline-size;  /* track width */
  container-name: sidebar;      /* give it a name */
}

/* Step 2: Apply styles based on container width */
@container sidebar (min-width: 400px) {
  .card {
    flex-direction: row;  /* goes horizontal when sidebar is wide enough */
    font-size: 1.1rem;
  }
}
/* Now the card responds to its container, not the screen! */
```

### Scroll Snap — Smooth Snapping Scroll

Makes scroll stop at specific points — great for sliders and full-page sections.

```css
/* Container */
.slider {
  overflow-x: scroll;
  scroll-snap-type: x mandatory;
  /* x = horizontal, mandatory = must snap to a point */
  display: flex;
}

/* Each slide */
.slide {
  scroll-snap-align: start;  /* snap to the start edge of each slide */
  min-width: 100%;           /* each slide is full width */
  flex-shrink: 0;
}
```

### Aspect Ratio — Maintain Proportions

```css
/* Keep a 16:9 ratio (video) — no more padding hacks! */
.video-wrapper {
  aspect-ratio: 16 / 9;
  width: 100%;
}

/* Perfect square (profile picture) */
.avatar {
  aspect-ratio: 1;    /* same as 1 / 1 */
  width: 80px;
}

/* Golden ratio */
.card {
  aspect-ratio: 1.618 / 1;
}
```

### CSS Clip Path — Custom Shapes

Cut elements into non-rectangular shapes.

```css
clip-path: circle(50%);                          /* circle */
clip-path: ellipse(60% 40%);                     /* ellipse */
clip-path: polygon(0 0, 100% 0, 80% 100%, 0 100%); /* slanted bottom */
clip-path: polygon(50% 0%, 100% 100%, 0% 100%); /* triangle */
clip-path: inset(10px 20px round 8px);           /* rounded rectangle cutout */
```

### Filters & Blend Modes

```css
/* FILTERS — apply visual effects like Photoshop */
filter: blur(4px);               /* gaussian blur */
filter: brightness(1.5);         /* brighter (> 1) or darker (< 1) */
filter: contrast(1.5);           /* more contrast */
filter: grayscale(100%);         /* black and white */
filter: sepia(80%);              /* warm sepia tone */
filter: hue-rotate(90deg);       /* shift colors */
filter: invert(100%);            /* invert colors */
filter: saturate(2);             /* more vivid colors */
filter: drop-shadow(2px 4px 8px rgba(0,0,0,0.3)); /* shadow that respects transparency */

/* Combine multiple filters */
filter: blur(2px) brightness(0.8) grayscale(50%);

/* BLEND MODES — how an element blends with what's behind it */
mix-blend-mode: multiply;    /* dark colors multiply together */
mix-blend-mode: screen;      /* light colors combine */
mix-blend-mode: overlay;     /* mix of multiply and screen */
mix-blend-mode: darken;
mix-blend-mode: lighten;
mix-blend-mode: color-dodge;
mix-blend-mode: difference;  /* inverted difference */

background-blend-mode: overlay; /* blend background layers with each other */
```

### Dark Mode

```css
/* AUTOMATIC — detect OS preference */
:root {
  --bg:   #ffffff;
  --text: #333333;
}

@media (prefers-color-scheme: dark) {
  :root {
    --bg:   #1a1a2e;
    --text: #eeeeee;
  }
}

/* MANUAL — toggle with a class (e.g. via JavaScript) */
:root {
  --bg:   #ffffff;
  --text: #333333;
}

[data-theme="dark"] {  /* or .dark-mode on <body> */
  --bg:   #1a1a2e;
  --text: #eeeeee;
}

/* Apply the variables everywhere */
body {
  background: var(--bg);
  color: var(--text);
  transition: background 0.3s ease, color 0.3s ease; /* smooth theme switch */
}
```

### Logical Properties — RTL & International Layout

Instead of `left/right`, use start/end to support right-to-left languages automatically.

```css
/* OLD WAY — breaks in RTL languages like Arabic */
margin-left: 16px;
padding-right: 24px;
border-left: 2px solid blue;

/* NEW WAY — works in both LTR and RTL */
margin-inline-start: 16px;    /* left in LTR, right in RTL */
padding-inline-end: 24px;     /* right in LTR, left in RTL */
border-inline-start: 2px solid blue;

/* Shorthand */
margin-block: 1rem;    /* top AND bottom (vertical) */
margin-inline: auto;   /* left AND right (horizontal) → centers element! */
padding-block-start: 2rem;  /* top */
padding-block-end: 2rem;    /* bottom */
```

### Performance Tips

Write CSS that's fast and doesn't slow down your page.

```css
/* ✅ Animate ONLY transform and opacity — they run on the GPU, no layout recalculation */
.element { transform: translateX(100px); }  /* ✅ fast */
.element { opacity: 0.5; }                  /* ✅ fast */
.element { left: 100px; }                   /* ❌ slow — triggers layout */
.element { width: 200px; }                  /* ❌ slow — triggers layout */

/* will-change — tells browser to prepare for animation (use sparingly!) */
.animated-element {
  will-change: transform, opacity;
  /* Only add this to elements that ARE animating. Too many = waste memory */
}

/* contain — tell browser this element is isolated, skip recalculating neighbors */
.widget {
  contain: layout style;   /* great for widgets and cards */
}

/* content-visibility — skip rendering off-screen content */
.below-fold-section {
  content-visibility: auto;
  /* Browser skips rendering this until the user scrolls to it */
}
```

---

## 🧰 Quick Reference Cheat Sheet

```css
/* ─── RESET ─────────────────────────────────── */
*, *::before, *::after { box-sizing: border-box; }
body { margin: 0; font-family: sans-serif; }
img  { max-width: 100%; height: auto; display: block; }

/* ─── CENTERING ──────────────────────────────── */
/* Method 1: Flexbox (best for most cases) */
.center { display: flex; justify-content: center; align-items: center; }

/* Method 2: Grid */
.center { display: grid; place-items: center; }

/* Method 3: Center a block element horizontally */
.box { width: 600px; margin: 0 auto; }

/* Method 4: Absolute center (works regardless of size) */
.overlay {
  position: absolute;
  top: 50%; left: 50%;
  transform: translate(-50%, -50%);
}

/* ─── TYPOGRAPHY ─────────────────────────────── */
/* Truncate text with ellipsis */
.truncate { white-space: nowrap; overflow: hidden; text-overflow: ellipsis; }

/* Multi-line clamp (limit to N lines) */
.clamp-3 {
  display: -webkit-box;
  -webkit-box-orient: vertical;
  -webkit-line-clamp: 3;
  overflow: hidden;
}

/* ─── LAYOUT ─────────────────────────────────── */
/* Simple responsive grid */
.grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
  gap: 1rem;
}

/* Sticky header */
header { position: sticky; top: 0; z-index: 100; }

/* Full-height page */
body { min-height: 100dvh; }

/* ─── VISUALS ────────────────────────────────── */
/* Smooth scroll */
html { scroll-behavior: smooth; }

/* Custom selection color */
::selection { background: #ffd700; color: black; }

/* Visually hidden (accessible, still in DOM) */
.sr-only {
  position: absolute; width: 1px; height: 1px;
  padding: 0; margin: -1px; overflow: hidden;
  clip: rect(0,0,0,0); border: 0;
}

/* Aspect ratio box */
.ratio-16-9 { aspect-ratio: 16 / 9; }

/* ─── COMMON PATTERNS ────────────────────────── */
/* Card */
.card {
  background: white;
  border-radius: 12px;
  padding: 1.5rem;
  box-shadow: 0 4px 12px rgba(0,0,0,0.1);
}

/* Button */
.btn {
  display: inline-block;
  padding: 0.75rem 1.5rem;
  border-radius: 8px;
  cursor: pointer;
  border: none;
  transition: all 0.2s ease;
}

/* Overlay */
.overlay {
  position: fixed;
  inset: 0;    /* shorthand for top:0 right:0 bottom:0 left:0 */
  background: rgba(0,0,0,0.5);
  z-index: 100;
}
```

---

## 📚 Resources to Keep Learning

| Resource | What it's for |
|----------|---------------|
| [MDN Web Docs — CSS](https://developer.mozilla.org/en-US/docs/Web/CSS) | The official reference. The best. |
| [CSS-Tricks](https://css-tricks.com) | Guides, tricks, and the Flexbox/Grid guides |
| [Can I Use](https://caniuse.com) | Check if a CSS feature works in browsers |
| [Flexbox Froggy](https://flexboxfroggy.com) | Learn Flexbox by playing a game 🐸 |
| [Grid Garden](https://cssgridgarden.com) | Learn Grid by playing a game 🥕 |
| [CSS Specificity Calculator](https://specificity.keegan.st) | Understand who beats who |
| [Gradient Generator](https://cssgradient.io) | Visual gradient builder |
| [cubic-bezier.com](https://cubic-bezier.com) | Build custom animation curves visually |

---

<div align="center">

⭐ **Star this if it helped you!** ⭐

Made with ❤️ — Happy Styling!

</div>
