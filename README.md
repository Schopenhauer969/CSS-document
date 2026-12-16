# Complete CSS Course: Beginner to Advanced

> A practical, step-by-step CSS guide with explanations and complete examples. Use this README as a learning path, a reference, or documentation for a GitHub repository.

## Table of Contents

1. [What Is CSS?](#1-what-is-css)
2. [How to Add CSS to HTML](#2-how-to-add-css-to-html)
3. [CSS Syntax and Comments](#3-css-syntax-and-comments)
4. [Selectors](#4-selectors)
5. [The Cascade, Specificity, and Inheritance](#5-the-cascade-specificity-and-inheritance)
6. [Colors and Units](#6-colors-and-units)
7. [The Box Model](#7-the-box-model)
8. [Display and Visibility](#8-display-and-visibility)
9. [Sizing and Overflow](#9-sizing-and-overflow)
10. [Typography](#10-typography)
11. [Backgrounds, Borders, and Shadows](#11-backgrounds-borders-and-shadows)
12. [Pseudo-Classes and Pseudo-Elements](#12-pseudo-classes-and-pseudo-elements)
13. [Positioning and Stacking](#13-positioning-and-stacking)
14. [Flexbox](#14-flexbox)
15. [CSS Grid](#15-css-grid)
16. [Responsive Web Design](#16-responsive-web-design)
17. [Container Queries](#17-container-queries)
18. [Forms and Focus States](#18-forms-and-focus-states)
19. [Transitions and Transforms](#19-transitions-and-transforms)
20. [Animations](#20-animations)
21. [CSS Custom Properties](#21-css-custom-properties)
22. [Useful CSS Functions](#22-useful-css-functions)
23. [Advanced Selectors](#23-advanced-selectors)
24. [Cascade Layers and Feature Queries](#24-cascade-layers-and-feature-queries)
25. [CSS Nesting](#25-css-nesting)
26. [Maintainable CSS and BEM](#26-maintainable-css-and-bem)
27. [Accessibility](#27-accessibility)
28. [Performance and Best Practices](#28-performance-and-best-practices)
29. [Debugging CSS](#29-debugging-css)
30. [Complete Responsive Project](#30-complete-responsive-project)
31. [Practice Exercises](#31-practice-exercises)
32. [CSS Cheat Sheet](#32-css-cheat-sheet)
33. [Recommended Learning Order](#33-recommended-learning-order)

---

## 1. What Is CSS?

**CSS (Cascading Style Sheets)** is the language used to control the presentation of HTML documents. HTML describes the structure and meaning of content; CSS controls how that content looks and is arranged.

CSS can control:

- Text color, font, size, and spacing.
- Element width, height, margin, padding, and borders.
- Page layouts using Flexbox and Grid.
- Responsive layouts for phones, tablets, and desktops.
- Hover effects, transitions, and animations.

### First example

Create two files in the same folder: `index.html` and `style.css`.

**`index.html`**

```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>My First CSS Page</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <main class="card">
    <h1>Hello, CSS!</h1>
    <p>CSS makes web pages easier to read and more attractive.</p>
    <a href="https://developer.mozilla.org/en-US/docs/Web/CSS">Learn CSS</a>
  </main>
</body>
</html>
```

**`style.css`**

```css
body {
  margin: 0;
  min-height: 100vh;
  display: grid;
  place-items: center;
  background-color: #f1f5f9;
  font-family: Arial, sans-serif;
}

.card {
  width: min(90%, 420px);
  padding: 2rem;
  border-radius: 1rem;
  background-color: white;
  box-shadow: 0 12px 30px rgb(15 23 42 / 12%);
}

h1 {
  color: #2563eb;
}

p {
  color: #475569;
  line-height: 1.6;
}

a {
  color: #1d4ed8;
}
```

**Explanation:** The HTML links to the external stylesheet with `<link>`. The CSS centers the card, adds spacing, sets colors, and styles its text. `class="card"` is selected with `.card` in CSS.

## 2. How to Add CSS to HTML

There are three common ways to add CSS.

### 2.1 External CSS (recommended)

Keep styles in a separate `.css` file. This makes large projects easier to maintain and allows multiple HTML pages to share one stylesheet.

```html
<head>
  <link rel="stylesheet" href="styles.css">
</head>
```

### 2.2 Internal CSS

Place CSS inside a `<style>` element in the HTML document's `<head>`.

```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Internal CSS Example</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      background: #f8fafc;
    }

    h1 {
      color: darkblue;
    }
  </style>
</head>
<body>
  <h1>Internal CSS</h1>
</body>
</html>
```

### 2.3 Inline CSS

Add a `style` attribute directly to an HTML element.

```html
<p style="color: crimson; font-weight: 700;">This paragraph uses inline CSS.</p>
```

**Guideline:** Prefer external CSS for normal projects. Inline styles are harder to reuse and override, so reserve them for exceptional cases such as dynamically generated styles.

## 3. CSS Syntax and Comments

A CSS rule consists of a **selector** and a **declaration block**. Each declaration contains a property and a value.

```css
/* This is a CSS comment. */

p {                    /* Selector */
  color: navy;          /* Property: value; */
  font-size: 1rem;
  line-height: 1.5;
}
```

- `p` selects paragraph elements.
- `color` and `font-size` are properties.
- `navy` and `1rem` are values.
- A semicolon ends each declaration.
- Curly braces contain the declarations for a rule.

Comments begin with `/*` and end with `*/`. Browsers ignore comments.

## 4. Selectors

Selectors identify the HTML elements that a CSS rule should style.

### 4.1 Basic selectors

**`index.html`**

```html
<h1 id="page-title">CSS Selectors</h1>
<p class="message">First paragraph</p>
<p class="message">Second paragraph</p>
<button>Save</button>
```

**`style.css`**

```css
/* Element selector: all h1 elements */
h1 {
  color: #0f172a;
}

/* Class selector: every element with class="message" */
.message {
  color: #475569;
}

/* ID selector: the element with id="page-title" */
#page-title {
  font-size: 2rem;
}

/* Universal selector: every element */
* {
  box-sizing: border-box;
}

/* Group selector: several selectors share declarations */
h1,
.message,
button {
  font-family: Arial, sans-serif;
}
```

### 4.2 Combinators

Combinators describe relationships between elements.

```css
/* Descendant: any p inside an article */
article p {
  color: #334155;
}

/* Child: only p elements that are direct children of .menu */
.menu > p {
  font-weight: 700;
}

/* Adjacent sibling: the first p immediately after an h2 */
h2 + p {
  margin-top: 0;
}

/* General sibling: every p after an h2 with the same parent */
h2 ~ p {
  color: #64748b;
}
```

### 4.3 Attribute selectors

```css
/* Elements with a type attribute equal to email */
input[type="email"] {
  border-color: #2563eb;
}

/* Links whose href begins with https */
a[href^="https"] {
  text-decoration-thickness: 2px;
}

/* Links whose href ends with .pdf */
a[href$=".pdf"] {
  font-weight: 700;
}

/* Elements whose class attribute contains the word card */
[class~="card"] {
  border-radius: 0.75rem;
}
```

## 5. The Cascade, Specificity, and Inheritance

The **cascade** is the system browsers use to decide which declarations apply when multiple CSS rules target the same element. The result can depend on origin, importance, cascade layer, specificity, scoping, and source order. Do not assume that the last rule always wins; it wins only when the earlier cascade criteria are tied.

### 5.1 Specificity

For ordinary author selectors, specificity is commonly described in this order:

1. ID selectors, such as `#header`.
2. Class, attribute, and pseudo-class selectors, such as `.button`, `[disabled]`, and `:hover`.
3. Type and pseudo-element selectors, such as `button` and `::before`.

For example:

```css
p {
  color: black;
}

.notice {
  color: green;
}

#main-notice {
  color: blue;
}
```

```html
<p id="main-notice" class="notice">This text is blue.</p>
```

The ID selector has higher specificity than the class and type selectors in this example.

### 5.2 Source order

When declarations have the same cascade priority and specificity, the later declaration wins.

```css
.note {
  color: gray;
}

.note {
  color: teal;
}
```

The text is teal.

### 5.3 Inheritance

Some properties, such as `color` and `font-family`, are inherited by descendants. Others, such as `margin` and `border`, are not normally inherited.

```css
body {
  color: #334155;
  font-family: Arial, sans-serif;
}

.card {
  border: 1px solid #cbd5e1;
}
```

Text inside `.card` inherits the body's text color and font unless another rule overrides them. The border does not pass down to child elements.

### 5.4 `!important`

`!important` changes the priority of a declaration within the cascade. It can make styles harder to maintain, so avoid using it as a routine fix.

```css
.warning {
  color: #b91c1c !important;
}
```

Use it only when there is a clear reason, such as a carefully managed utility rule or an override of third-party CSS that cannot otherwise be controlled.

## 6. Colors and Units

### 6.1 Color formats

```css
.color-examples {
  color: #1d4ed8;                       /* Hexadecimal */
  background-color: rgb(239 246 255);   /* RGB */
  border-color: hsl(221 83% 53%);       /* HSL */
}

.with-alpha {
  background-color: rgb(37 99 235 / 20%); /* 20% opacity */
}
```

CSS also supports named colors such as `tomato`, `black`, and `rebeccapurple`.

### 6.2 Common units

| Unit | Meaning | Typical use |
|---|---|---|
| `px` | CSS pixel | Borders and precise small details |
| `%` | Percentage relative to a context-dependent reference | Flexible widths |
| `em` | Relative to the element's font size (with property-specific details) | Component-relative spacing |
| `rem` | Relative to the root element's font size | Consistent typography and spacing |
| `vw` | 1% of the viewport width | Viewport-relative sizing |
| `vh` | 1% of the viewport height | Viewport-relative sizing |
| `dvh` | 1% of the dynamic viewport height | Mobile viewport-height layouts |
| `fr` | Fraction of available Grid space | Grid tracks |

Example:

```css
.units-example {
  width: 80%;
  max-width: 50rem;
  padding: 1.5rem;
  margin: 2rem auto;
  font-size: 1rem;
}

.hero-title {
  font-size: clamp(2rem, 5vw, 4.5rem);
}
```

**Tip:** Use `rem` for most font sizes and spacing because it scales with the user's root font-size preference. Use percentages, flexible Grid tracks, and `min()`, `max()`, or `clamp()` for fluid layouts.

## 7. The Box Model

Every element is represented by a rectangular box. The standard box model has four areas:

1. **Content** — text, images, or child content.
2. **Padding** — space between content and border.
3. **Border** — the edge around padding and content.
4. **Margin** — space outside the border.

```css
.box {
  width: 300px;
  padding: 20px;
  border: 5px solid #2563eb;
  margin: 24px;
}
```

With the default `content-box`, the rendered width is `300 + 40 + 10 = 350px`, excluding margins.

### Recommended box sizing reset

```css
*,
*::before,
*::after {
  box-sizing: border-box;
}
```

With `border-box`, the declared width includes content, padding, and border. This makes layout calculations more predictable.

### Margin and padding shorthand

```css
.example {
  margin: 10px;                 /* All four sides */
  padding: 10px 20px;           /* Top/bottom, left/right */
  margin: 10px 20px 30px;       /* Top, left/right, bottom */
  padding: 10px 20px 30px 40px; /* Top, right, bottom, left */
}
```

Logical properties adapt to writing direction and are useful for international layouts:

```css
.logical-card {
  padding-inline: 1.5rem; /* Start and end sides */
  padding-block: 1rem;    /* Top and bottom in horizontal writing */
  margin-inline: auto;
  border-inline-start: 4px solid #2563eb;
}
```

## 8. Display and Visibility

The `display` property controls how an element participates in layout.

```css
.block-example {
  display: block;
}

.inline-example {
  display: inline;
}

.inline-block-example {
  display: inline-block;
}

.flex-example {
  display: flex;
}

.grid-example {
  display: grid;
}

.hidden-example {
  display: none;
}
```

- `block` normally starts on a new line and can take available inline space.
- `inline` flows within text; width and height do not behave like they do on block boxes.
- `inline-block` flows inline but accepts width and height.
- `flex` creates a Flexbox formatting context.
- `grid` creates a Grid formatting context.
- `none` removes the element from layout and the accessibility tree in typical browser rendering.

Compare visibility options:

```css
.not-rendered {
  display: none;
}

.invisible-but-space-remains {
  visibility: hidden;
}

.transparent-but-layout-remains {
  opacity: 0;
}
```

`visibility: hidden` hides the element but keeps its layout space. `opacity: 0` makes it transparent but it can still receive pointer events and keyboard focus unless other properties or attributes change that behavior.

## 9. Sizing and Overflow

```css
.panel {
  width: 100%;
  max-width: 60rem;
  min-height: 12rem;
  height: auto;
  overflow: auto;
}

.single-line-title {
  overflow: hidden;
  white-space: nowrap;
  text-overflow: ellipsis;
}

.scroll-region {
  max-height: 18rem;
  overflow-y: auto;
}
```

- `min-width` and `min-height` set lower size limits.
- `max-width` and `max-height` set upper size limits.
- `overflow: visible` allows overflowing content to remain visible.
- `overflow: hidden` clips overflowing content.
- `overflow: auto` adds scrollbars when needed.
- `overflow: scroll` creates a scroll container even when scrolling is not needed in some environments.

## 10. Typography

Typography affects readability and hierarchy.

```css
body {
  font-family: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
  font-size: 1rem;
  line-height: 1.6;
  color: #1e293b;
}

h1 {
  font-size: clamp(2rem, 5vw, 3.5rem);
  font-weight: 800;
  line-height: 1.1;
  letter-spacing: -0.03em;
}

p {
  max-width: 65ch;
  margin-block: 0 1rem;
}

.uppercase-label {
  text-transform: uppercase;
  letter-spacing: 0.08em;
}

.article-link {
  text-decoration: underline;
  text-decoration-thickness: 0.08em;
  text-underline-offset: 0.2em;
}
```

Important properties include:

- `font-family`: preferred typefaces and fallback fonts.
- `font-size`: text size.
- `font-weight`: thickness, commonly `400` for normal and `700` for bold.
- `font-style`: normal or italic.
- `line-height`: space between lines.
- `letter-spacing`: space between characters.
- `text-align`: horizontal text alignment in the line box.
- `text-decoration`: underline, overline, or line-through styling.
- `text-transform`: uppercase, lowercase, or capitalization.

### Loading a web font

```css
@font-face {
  font-family: "Open Sans";
  src: url("./fonts/open-sans.woff2") format("woff2");
  font-style: normal;
  font-weight: 400;
  font-display: swap;
}

body {
  font-family: "Open Sans", Arial, sans-serif;
}
```

The font file must exist at the specified path. For a static font file, declare its actual weight (for example, `400`) and add separate `@font-face` rules for other weights. For a variable font that supports a weight range, you can declare a range such as `font-weight: 400 800`. `font-display: swap` lets fallback text appear while the custom font loads.

## 11. Backgrounds, Borders, and Shadows

```css
.feature-card {
  background-color: #ffffff;
  background-image: linear-gradient(135deg, #eff6ff, #dbeafe);
  background-repeat: no-repeat;
  background-position: center;
  background-size: cover;
  border: 1px solid #bfdbfe;
  border-radius: 1rem;
  box-shadow: 0 10px 30px rgb(15 23 42 / 10%);
}

.avatar {
  width: 4rem;
  aspect-ratio: 1;
  border: 3px solid white;
  border-radius: 50%;
}

.text-shadow-example {
  text-shadow: 0 2px 4px rgb(0 0 0 / 20%);
}
```

A background image is decorative unless the information it conveys is also available in meaningful text. Use an HTML `<img>` with appropriate alternative text for meaningful content images.

## 12. Pseudo-Classes and Pseudo-Elements

A **pseudo-class** selects an element in a particular state. A **pseudo-element** styles a specific part of an element or creates generated content.

### 12.1 Common pseudo-classes

```css
button:hover {
  background-color: #1d4ed8;
}

button:active {
  transform: translateY(1px);
}

input:focus {
  outline: 2px solid #2563eb;
  outline-offset: 2px;
}

input:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

li:first-child {
  font-weight: 700;
}

li:last-child {
  margin-bottom: 0;
}

tr:nth-child(even) {
  background-color: #f8fafc;
}
```

### 12.2 Common pseudo-elements

```css
.required-label::after {
  content: " *";
  color: #dc2626;
}

.quote::before {
  content: "“";
  font-size: 2em;
  color: #64748b;
}

.quote::after {
  content: "”";
  font-size: 2em;
  color: #64748b;
}

::selection {
  color: white;
  background: #2563eb;
}
```

Generated content should not be the only place where essential information appears. For example, provide an accessible text label for a required form field rather than relying only on the generated asterisk.

## 13. Positioning and Stacking

The `position` property controls how an element is positioned.

```css
.container {
  position: relative;
  min-height: 220px;
  border: 1px solid #cbd5e1;
}

.static-box {
  position: static; /* Normal document flow; default */
}

.relative-box {
  position: relative;
  top: 8px;
  left: 8px;
}

.absolute-badge {
  position: absolute;
  top: 1rem;
  right: 1rem;
}

.fixed-help-button {
  position: fixed;
  right: 1.5rem;
  bottom: 1.5rem;
}

.sticky-header {
  position: sticky;
  top: 0;
  z-index: 10;
}
```

- `static`: normal flow; offset properties do not position it.
- `relative`: remains in normal flow and can be offset. It often establishes the containing block for absolutely positioned descendants.
- `absolute`: removed from normal flow and positioned relative to its containing block.
- `fixed`: usually positioned relative to the viewport; certain ancestors with properties such as transforms can establish a different containing block.
- `sticky`: behaves like a relatively positioned element until it reaches a scroll threshold, then sticks within its scroll container.

### z-index

`z-index` controls stacking order within a stacking context. A larger number does not necessarily place an element above every other element on the page because stacking contexts are isolated from one another.

```css
.modal-backdrop {
  position: fixed;
  inset: 0;
  z-index: 100;
  background: rgb(15 23 42 / 55%);
}

.modal {
  position: fixed;
  inset: 50% auto auto 50%;
  z-index: 101;
  transform: translate(-50%, -50%);
  width: min(90%, 32rem);
  padding: 2rem;
  background: white;
  border-radius: 1rem;
}
```

## 14. Flexbox

**Flexbox** is a one-dimensional layout system. It is especially useful for arranging items in a row or a column.

### 14.1 Complete Flexbox example

**`index.html`**

```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Flexbox Example</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <header class="navbar">
    <a class="logo" href="#home">MySite</a>
    <nav aria-label="Main navigation">
      <ul class="nav-links">
        <li><a href="#home">Home</a></li>
        <li><a href="#services">Services</a></li>
        <li><a href="#contact">Contact</a></li>
      </ul>
    </nav>
  </header>

  <main class="cards" id="services">
    <article class="card">
      <h2>Design</h2>
      <p>Create clear and helpful interfaces.</p>
    </article>
    <article class="card">
      <h2>Development</h2>
      <p>Build reliable web experiences.</p>
    </article>
    <article class="card">
      <h2>Support</h2>
      <p>Keep products working smoothly.</p>
    </article>
  </main>
</body>
</html>
```

**`style.css`**

```css
*,
*::before,
*::after {
  box-sizing: border-box;
}

body {
  margin: 0;
  padding: 2rem;
  font-family: system-ui, sans-serif;
  color: #0f172a;
  background: #f1f5f9;
}

.navbar {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 1rem;
  max-width: 70rem;
  margin: 0 auto 2rem;
  padding: 1rem 1.5rem;
  background: white;
  border-radius: 1rem;
}

.logo {
  color: #1d4ed8;
  font-weight: 800;
  text-decoration: none;
}

.nav-links {
  display: flex;
  flex-wrap: wrap;
  gap: 1rem;
  margin: 0;
  padding: 0;
  list-style: none;
}

.nav-links a {
  color: #334155;
  text-decoration: none;
}

.cards {
  display: flex;
  flex-wrap: wrap;
  align-items: stretch;
  gap: 1rem;
  max-width: 70rem;
  margin-inline: auto;
}

.card {
  flex: 1 1 15rem;
  padding: 1.5rem;
  background: white;
  border-radius: 1rem;
  box-shadow: 0 6px 20px rgb(15 23 42 / 6%);
}

@media (max-width: 40rem) {
  body {
    padding: 1rem;
  }

  .navbar {
    align-items: flex-start;
    flex-direction: column;
  }
}
```

### 14.2 Important Flexbox properties

**On the flex container:**

| Property | Purpose |
|---|---|
| `display: flex` | Creates a flex container |
| `flex-direction` | Sets row, row-reverse, column, or column-reverse |
| `justify-content` | Aligns items along the main axis |
| `align-items` | Aligns items along the cross axis |
| `align-content` | Aligns multiple flex lines when extra cross-axis space exists |
| `flex-wrap` | Allows items to wrap onto additional lines |
| `gap` | Sets spacing between items |

**On flex items:**

| Property | Purpose |
|---|---|
| `flex-grow` | Controls how an item can take extra space |
| `flex-shrink` | Controls how an item can shrink |
| `flex-basis` | Sets the initial main size |
| `flex` | Shorthand for grow, shrink, and basis |
| `align-self` | Overrides cross-axis alignment for one item |
| `order` | Changes visual order; use carefully because reading and keyboard order remain based on the document structure |

Example:

```css
.layout {
  display: flex;
  flex-direction: row;
  justify-content: space-between;
  align-items: center;
  flex-wrap: wrap;
  gap: 1rem;
}

.layout__main {
  flex: 2 1 20rem;
}

.layout__sidebar {
  flex: 1 1 14rem;
}
```

## 15. CSS Grid

**CSS Grid** is a two-dimensional layout system. It controls rows and columns together and is useful for page layouts, dashboards, and galleries.

### 15.1 Complete Grid example

**`index.html`**

```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>CSS Grid Gallery</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <main class="gallery">
    <article class="gallery-item gallery-item--featured">Featured</article>
    <article class="gallery-item">Item 2</article>
    <article class="gallery-item">Item 3</article>
    <article class="gallery-item">Item 4</article>
    <article class="gallery-item">Item 5</article>
    <article class="gallery-item">Item 6</article>
  </main>
</body>
</html>
```

**`style.css`**

```css
* {
  box-sizing: border-box;
}

body {
  margin: 0;
  padding: 2rem;
  font-family: system-ui, sans-serif;
  background: #f8fafc;
}

.gallery {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(min(100%, 14rem), 1fr));
  grid-auto-rows: minmax(12rem, auto);
  gap: 1rem;
  max-width: 70rem;
  margin-inline: auto;
}

.gallery-item {
  display: grid;
  place-items: center;
  min-height: 12rem;
  padding: 1rem;
  color: white;
  font-size: 1.25rem;
  font-weight: 700;
  background: #2563eb;
  border-radius: 1rem;
}

.gallery-item--featured {
  grid-column: span 2;
  grid-row: span 2;
  background: #1e40af;
}

@media (max-width: 38rem) {
  .gallery-item--featured {
    grid-column: auto;
    grid-row: auto;
  }
}
```

### 15.2 Important Grid properties

```css
.grid-container {
  display: grid;
  grid-template-columns: 1fr 2fr 1fr;
  grid-template-rows: auto 1fr;
  gap: 1rem;
  justify-items: stretch;
  align-items: stretch;
}

.grid-item {
  grid-column: 1 / 3;
  grid-row: 1 / 2;
}
```

- `grid-template-columns` defines column tracks.
- `grid-template-rows` defines row tracks.
- `fr` distributes available space.
- `repeat()` repeats track definitions.
- `minmax()` defines a track's minimum and maximum size.
- `auto-fit` and `auto-fill` help create flexible repeated tracks.
- `grid-column` and `grid-row` place items across grid lines.
- `gap` defines row and column gaps.

### 15.3 Named grid areas

```css
.page-layout {
  display: grid;
  grid-template-columns: 15rem 1fr;
  grid-template-areas:
    "header header"
    "sidebar content"
    "footer footer";
  gap: 1rem;
}

.page-header { grid-area: header; }
.page-sidebar { grid-area: sidebar; }
.page-content { grid-area: content; }
.page-footer { grid-area: footer; }

@media (max-width: 45rem) {
  .page-layout {
    grid-template-columns: 1fr;
    grid-template-areas:
      "header"
      "content"
      "sidebar"
      "footer";
  }
}
```

The visual placement should make sense alongside the DOM reading order. Do not use Grid placement to create a confusing reading or keyboard-navigation sequence.

## 16. Responsive Web Design

Responsive design makes a website adapt to different viewport sizes and user settings.

### 16.1 Mobile-first approach

Write the base layout for smaller screens first, then add enhancements for larger screens.

```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Responsive Layout</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <main class="product-list">
    <article class="product"><h2>Product One</h2><p>Product description.</p></article>
    <article class="product"><h2>Product Two</h2><p>Product description.</p></article>
    <article class="product"><h2>Product Three</h2><p>Product description.</p></article>
  </main>
</body>
</html>
```

```css
* {
  box-sizing: border-box;
}

body {
  margin: 0;
  padding: 1rem;
  font-family: system-ui, sans-serif;
}

.product-list {
  display: grid;
  grid-template-columns: 1fr;
  gap: 1rem;
  max-width: 72rem;
  margin-inline: auto;
}

.product {
  padding: 1.5rem;
  border: 1px solid #cbd5e1;
  border-radius: 0.75rem;
}

/* Medium screens and wider */
@media (min-width: 40rem) {
  .product-list {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }
}

/* Large screens and wider */
@media (min-width: 64rem) {
  .product-list {
    grid-template-columns: repeat(3, minmax(0, 1fr));
  }
}
```

### 16.2 Media query features

```css
/* Viewport width */
@media (max-width: 40rem) {
  .desktop-only {
    display: none;
  }
}

/* Landscape orientation */
@media (orientation: landscape) {
  .hero {
    min-height: 70vh;
  }
}

/* User prefers reduced motion */
@media (prefers-reduced-motion: reduce) {
  *,
  *::before,
  *::after {
    scroll-behavior: auto !important;
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
  }
}
```

Choose breakpoints when the content needs them rather than targeting specific phone models. Always include the viewport meta element in responsive HTML pages.

## 17. Container Queries

Media queries respond to the viewport or device environment. **Container queries** let a component respond to the size of its own container, which makes reusable components more flexible.

```html
<main class="dashboard">
  <article class="profile-card">
    <img src="https://placehold.co/160x160" alt="Abstract profile placeholder">
    <div>
      <h2>Alex Morgan</h2>
      <p>Frontend Developer</p>
    </div>
  </article>
</main>
```

```css
.dashboard {
  container-type: inline-size;
  container-name: dashboard;
  width: min(100%, 50rem);
  padding: 1rem;
}

.profile-card {
  display: grid;
  grid-template-columns: 1fr;
  gap: 1rem;
  padding: 1rem;
  border: 1px solid #cbd5e1;
  border-radius: 1rem;
}

.profile-card img {
  width: 5rem;
  aspect-ratio: 1;
  border-radius: 50%;
  object-fit: cover;
}

@container dashboard (min-width: 32rem) {
  .profile-card {
    grid-template-columns: auto 1fr;
    align-items: center;
  }
}
```

The query checks the size of the nearest ancestor container with the matching name. Container queries are supported in modern browsers; check your project's browser support requirements before relying on newer features.

## 18. Forms and Focus States

Forms need clear labels, readable controls, visible focus indicators, and helpful validation messages.

**`index.html`**

```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Styled Form</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <main class="form-card">
    <h1>Contact Us</h1>
    <form action="#" method="get">
      <label for="name">Name</label>
      <input id="name" name="name" type="text" autocomplete="name" required>

      <label for="email">Email</label>
      <input id="email" name="email" type="email" autocomplete="email" required>

      <label for="message">Message</label>
      <textarea id="message" name="message" rows="5" required></textarea>

      <button type="submit">Send message</button>
    </form>
  </main>
</body>
</html>
```

**`style.css`**

```css
* {
  box-sizing: border-box;
}

body {
  margin: 0;
  min-height: 100vh;
  display: grid;
  place-items: center;
  padding: 1rem;
  font-family: system-ui, sans-serif;
  background: #f1f5f9;
}

.form-card {
  width: min(100%, 32rem);
  padding: 2rem;
  background: white;
  border-radius: 1rem;
  box-shadow: 0 12px 32px rgb(15 23 42 / 10%);
}

form {
  display: grid;
  gap: 0.75rem;
}

label {
  font-weight: 700;
}

input,
textarea {
  width: 100%;
  padding: 0.75rem;
  color: #0f172a;
  font: inherit;
  border: 1px solid #94a3b8;
  border-radius: 0.5rem;
}

input:focus-visible,
textarea:focus-visible,
button:focus-visible {
  outline: 3px solid #60a5fa;
  outline-offset: 2px;
}

button {
  margin-top: 0.5rem;
  padding: 0.8rem 1rem;
  color: white;
  font: inherit;
  font-weight: 700;
  background: #1d4ed8;
  border: 0;
  border-radius: 0.5rem;
  cursor: pointer;
}

button:hover {
  background: #1e40af;
}

input:invalid:focus,
textarea:invalid:focus {
  border-color: #dc2626;
}
```

The example uses built-in HTML validation. A production form also needs server-side validation; CSS validation styles do not validate or securely process data.

## 19. Transitions and Transforms

A **transition** smoothly changes a property value over time. A **transform** visually moves, rotates, scales, or skews an element without changing normal document flow.

```html
<button class="animated-button" type="button">Hover over me</button>
```

```css
.animated-button {
  padding: 0.9rem 1.3rem;
  color: white;
  background: #2563eb;
  border: 0;
  border-radius: 0.75rem;
  cursor: pointer;
  transition:
    background-color 180ms ease,
    transform 180ms ease,
    box-shadow 180ms ease;
}

.animated-button:hover {
  background: #1d4ed8;
  transform: translateY(-3px);
  box-shadow: 0 8px 18px rgb(37 99 235 / 25%);
}

.animated-button:active {
  transform: translateY(0);
}

.rotated-icon {
  transform: rotate(15deg);
}

.large-element {
  transform: scale(1.1);
}
```

Common transform functions include `translate()`, `translateX()`, `translateY()`, `rotate()`, `scale()`, and `skew()`. Prefer animating `transform` and `opacity` for many UI effects because they often avoid expensive layout recalculation.

## 20. Animations

CSS animations use `@keyframes` to define stages of an animation.

```html
<div class="loading-dot" role="status" aria-label="Loading"></div>
```

```css
.loading-dot {
  width: 1.25rem;
  aspect-ratio: 1;
  border-radius: 50%;
  background: #2563eb;
  animation: pulse 900ms ease-in-out infinite alternate;
}

@keyframes pulse {
  from {
    opacity: 0.35;
    transform: scale(0.75);
  }

  to {
    opacity: 1;
    transform: scale(1.15);
  }
}

@media (prefers-reduced-motion: reduce) {
  .loading-dot {
    animation: none;
  }
}
```

Important animation properties:

- `animation-name`: the keyframes name.
- `animation-duration`: how long one cycle takes.
- `animation-timing-function`: the pace of the animation.
- `animation-delay`: waiting time before it starts.
- `animation-iteration-count`: number of cycles or `infinite`.
- `animation-direction`: direction of playback.
- `animation-fill-mode`: styles applied before or after the animation.

Do not animate large amounts of content unnecessarily. Respect the `prefers-reduced-motion` user preference.

## 21. CSS Custom Properties

Custom properties (often called CSS variables) store reusable values. They are declared with a name beginning with `--` and read with `var()`.

```css
:root {
  --color-primary: #2563eb;
  --color-text: #0f172a;
  --color-muted: #64748b;
  --color-surface: #ffffff;
  --radius-card: 1rem;
  --spacing-card: 1.5rem;
  --shadow-card: 0 8px 24px rgb(15 23 42 / 8%);
}

.card {
  padding: var(--spacing-card);
  color: var(--color-text);
  background: var(--color-surface);
  border-radius: var(--radius-card);
  box-shadow: var(--shadow-card);
}

.button {
  color: white;
  background: var(--color-primary, blue); /* blue is the fallback */
}
```

Custom properties inherit by default and can be changed on a component or theme container.

```css
[data-theme="dark"] {
  --color-text: #e2e8f0;
  --color-muted: #94a3b8;
  --color-surface: #0f172a;
}
```

## 22. Useful CSS Functions

```css
.responsive-card {
  width: min(100% - 2rem, 70rem);
  margin-inline: auto;
  padding: clamp(1rem, 3vw, 2.5rem);
}

.title {
  font-size: clamp(2rem, 4vw + 1rem, 4rem);
}

.two-column-layout {
  display: grid;
  grid-template-columns: minmax(0, 2fr) minmax(14rem, 1fr);
  gap: max(1rem, 2vw);
}

.calculated-width {
  width: calc(100% - 2rem);
}
```

- `calc()` performs calculations using compatible CSS values.
- `min()` chooses the smallest value from its arguments.
- `max()` chooses the largest value from its arguments.
- `clamp(min, preferred, max)` keeps a value within a minimum and maximum.
- `minmax()` defines a Grid track range.
- `var()` reads a custom property.

## 23. Advanced Selectors

### 23.1 `:is()`

Groups selectors and uses the specificity of the most specific selector in its argument list.

```css
:is(header, main, footer) h2 {
  color: #1e40af;
}
```

### 23.2 `:where()`

Works like `:is()` for matching, but contributes zero specificity. This is useful for low-specificity defaults.

```css
:where(article, section) p {
  line-height: 1.7;
}
```

### 23.3 `:not()`

Selects elements that do not match the supplied selector.

```css
button:not([disabled]) {
  cursor: pointer;
}
```

### 23.4 `:has()`

Selects an element when it contains or is related to a matching element according to the selector.

```css
.card:has(img) {
  padding-top: 0;
}

form:has(input:invalid) {
  border-color: #dc2626;
}
```

Check browser support when using newer selectors in projects that need to support older browsers.

### 23.5 Structural selectors

```css
/* Every third list item */
li:nth-child(3n) {
  color: #1d4ed8;
}

/* Odd rows */
tr:nth-child(odd) {
  background: #f8fafc;
}

/* First element of its type among siblings */
h2:first-of-type {
  margin-top: 0;
}
```

## 24. Cascade Layers and Feature Queries

### 24.1 Cascade layers

`@layer` lets you define an intentional order for groups of CSS rules. For normal declarations in named layers, later layers have higher priority than earlier layers; unlayered normal author styles have priority over layered normal author styles. Important declarations have a reversed layer order.

```css
@layer reset, base, components, utilities;

@layer reset {
  *,
  *::before,
  *::after {
    box-sizing: border-box;
  }
}

@layer base {
  body {
    margin: 0;
    font-family: system-ui, sans-serif;
  }
}

@layer components {
  .button {
    padding: 0.75rem 1rem;
    border-radius: 0.5rem;
  }
}

@layer utilities {
  .text-center {
    text-align: center;
  }
}
```

### 24.2 Feature queries with `@supports`

Use `@supports` to apply a rule only when the browser supports a feature.

```css
.card {
  padding: 1rem;
}

@supports (backdrop-filter: blur(10px)) {
  .glass-card {
    background: rgb(255 255 255 / 70%);
    backdrop-filter: blur(10px);
  }
}
```

A feature query checks CSS feature support; it does not guarantee that the effect will look identical on every device.

## 25. CSS Nesting

Modern CSS supports nesting rules inside other rules. It can keep related styles together. Use `&` when you want to refer explicitly to the parent selector.

```css
.card {
  padding: 1.5rem;
  border: 1px solid #cbd5e1;
  border-radius: 1rem;

  & h2 {
    margin-top: 0;
  }

  &:hover {
    border-color: #2563eb;
  }

  & .card__link {
    color: #1d4ed8;
  }
}
```

For projects that support older browsers, check compatibility or compile CSS through a build tool that supports your target browsers. Keep nesting shallow so selectors remain easy to understand.

## 26. Maintainable CSS and BEM

As projects grow, naming and organization become important. **BEM** means Block, Element, Modifier.

- **Block:** a standalone component, such as `.card`.
- **Element:** a part of a block, such as `.card__title`.
- **Modifier:** a variation, such as `.card--featured`.

```html
<article class="card card--featured">
  <h2 class="card__title">Featured article</h2>
  <p class="card__description">A short description of the article.</p>
  <a class="card__link" href="#read">Read article</a>
</article>
```

```css
.card {
  padding: 1.5rem;
  background: white;
  border: 1px solid #cbd5e1;
  border-radius: 1rem;
}

.card__title {
  margin-top: 0;
  color: #0f172a;
}

.card__description {
  color: #475569;
  line-height: 1.6;
}

.card__link {
  color: #1d4ed8;
  font-weight: 700;
}

.card--featured {
  border-color: #2563eb;
  box-shadow: 0 8px 24px rgb(37 99 235 / 12%);
}
```

A simple project structure:

```text
my-project/
├── index.html
├── css/
│   ├── reset.css
│   ├── variables.css
│   ├── base.css
│   ├── layout.css
│   └── components.css
└── images/
```

For a small project, one well-organized `style.css` file is perfectly reasonable. Split files when it improves team workflow and maintainability, not just to create more files.

## 27. Accessibility

Accessible CSS helps people use a site with different devices, input methods, and visual preferences.

### Practical rules

1. Keep text readable and provide sufficient foreground/background contrast.
2. Never remove keyboard focus indicators without replacing them with a clear alternative.
3. Do not communicate meaning through color alone.
4. Respect reduced-motion preferences.
5. Allow text to resize and layouts to reflow without unnecessary horizontal scrolling.
6. Ensure interactive targets are easy to identify and use.
7. Keep visual order consistent with the document's reading and keyboard order.

### Visible keyboard focus

```css
:focus-visible {
  outline: 3px solid #2563eb;
  outline-offset: 3px;
}

/* Do not use outline: none without providing a visible replacement. */
```

### Reduced motion

```css
@media (prefers-reduced-motion: reduce) {
  html {
    scroll-behavior: auto;
  }

  *,
  *::before,
  *::after {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
  }
}
```

CSS cannot make inaccessible HTML fully accessible by itself. Use semantic HTML, useful text alternatives, correct labels, and sensible keyboard behavior too.

## 28. Performance and Best Practices

- Prefer external stylesheets for shared site-wide styles.
- Remove unused CSS when it is safe to do so.
- Avoid very broad or unnecessarily complicated selectors.
- Keep selector specificity manageable; avoid repeated overrides and excessive `!important`.
- Use modern layout systems such as Flexbox and Grid rather than positioning every element manually.
- Prefer `transform` and `opacity` for many animations; test performance on real devices.
- Use appropriately sized images and do not use CSS background images for meaningful content images.
- Avoid loading too many font families and font weights.
- Test at narrow and wide viewport sizes, with keyboard navigation, and with zoom enabled.
- Check browser support for newer features before using them in production.

## 29. Debugging CSS

When a style does not work, check these items in order:

1. **HTML link:** Is the stylesheet path correct?
2. **Syntax:** Are braces, colons, and semicolons correct?
3. **Selector:** Does it match the intended element?
4. **Cascade:** Is another declaration overriding it?
5. **Computed values:** What value did the browser actually apply?
6. **Layout:** Is a parent using Flexbox, Grid, positioning, or overflow that affects the element?
7. **Viewport:** Is a media query active at the current screen size?
8. **Assets:** Are image and font paths correct?

### Temporary debugging outline

```css
/* Add temporarily while inspecting layout; remove afterward. */
.debug * {
  outline: 1px solid red;
}
```

Use browser Developer Tools to inspect an element, view matched rules, toggle declarations, check computed styles, and inspect the box model. The browser's computed-style panel is often the fastest way to find the winning value.

## 30. Complete Responsive Project

This final project combines semantic HTML, custom properties, Flexbox, Grid, responsive design, accessible focus states, and a reduced-motion preference.

### Folder structure

```text
css-portfolio/
├── index.html
└── style.css
```

### `index.html`

```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="description" content="A simple responsive portfolio page built with HTML and CSS.">
  <title>Jordan Lee | Frontend Developer</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <header class="site-header">
    <a class="site-logo" href="#home" aria-label="Jordan Lee, home">JL.</a>
    <nav class="site-nav" aria-label="Main navigation">
      <a href="#about">About</a>
      <a href="#projects">Projects</a>
      <a href="#contact">Contact</a>
    </nav>
  </header>

  <main>
    <section class="hero section-container" id="home">
      <div class="hero__content">
        <p class="eyebrow">Frontend Developer</p>
        <h1>Building clear, useful web experiences.</h1>
        <p class="hero__description">
          I create responsive interfaces with accessible HTML and maintainable CSS.
        </p>
        <a class="button" href="#projects">View my projects</a>
      </div>
      <div class="hero__visual" aria-hidden="true">
        <span class="hero__initials">JL</span>
      </div>
    </section>

    <section class="section-container" id="about">
      <div class="section-heading">
        <p class="eyebrow">Introduction</p>
        <h2>About me</h2>
      </div>
      <p class="about-copy">
        I enjoy solving practical problems, learning new tools, and turning ideas
        into simple, usable digital products.
      </p>
    </section>

    <section class="section-container" id="projects">
      <div class="section-heading">
        <p class="eyebrow">Selected work</p>
        <h2>Projects</h2>
      </div>
      <div class="project-grid">
        <article class="project-card">
          <div class="project-card__visual project-card__visual--blue" aria-hidden="true">01</div>
          <div class="project-card__body">
            <h3>Dashboard UI</h3>
            <p>A responsive dashboard concept for displaying useful information.</p>
            <a href="#contact">Ask about this project</a>
          </div>
        </article>

        <article class="project-card">
          <div class="project-card__visual project-card__visual--purple" aria-hidden="true">02</div>
          <div class="project-card__body">
            <h3>Product Landing Page</h3>
            <p>A clean landing page with a clear content hierarchy.</p>
            <a href="#contact">Ask about this project</a>
          </div>
        </article>

        <article class="project-card">
          <div class="project-card__visual project-card__visual--green" aria-hidden="true">03</div>
          <div class="project-card__body">
            <h3>Portfolio Website</h3>
            <p>A small portfolio layout designed for different screen sizes.</p>
            <a href="#contact">Ask about this project</a>
          </div>
        </article>
      </div>
    </section>

    <section class="section-container contact-section" id="contact">
      <div class="section-heading">
        <p class="eyebrow">Get in touch</p>
        <h2>Let's work together.</h2>
      </div>
      <p>Send a message to discuss a project or collaboration.</p>
      <a class="button" href="mailto:hello@example.com">Email me</a>
    </section>
  </main>

  <footer class="site-footer">
    <p>© 2026 Jordan Lee. Built with HTML and CSS.</p>
  </footer>
</body>
</html>
```

### `style.css`

```css
/* ------------------------------
   1. Design tokens and base styles
--------------------------------- */
:root {
  color-scheme: light;
  --color-bg: #f8fafc;
  --color-surface: #ffffff;
  --color-text: #0f172a;
  --color-muted: #475569;
  --color-primary: #2563eb;
  --color-primary-dark: #1d4ed8;
  --color-border: #e2e8f0;
  --radius-large: 1.25rem;
  --shadow-card: 0 12px 32px rgb(15 23 42 / 7%);
  --container-width: 72rem;
}

*,
*::before,
*::after {
  box-sizing: border-box;
}

html {
  scroll-behavior: smooth;
}

body {
  margin: 0;
  color: var(--color-text);
  background: var(--color-bg);
  font-family: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
  line-height: 1.6;
}

img {
  display: block;
  max-width: 100%;
}

a {
  color: var(--color-primary);
}

a:hover {
  color: var(--color-primary-dark);
}

:focus-visible {
  outline: 3px solid var(--color-primary);
  outline-offset: 4px;
}

/* ------------------------------
   2. Shared layout
--------------------------------- */
.section-container {
  width: min(100% - 2rem, var(--container-width));
  margin-inline: auto;
  padding-block: 4rem;
}

.section-heading {
  margin-bottom: 1.5rem;
}

.section-heading h2 {
  margin: 0;
  font-size: clamp(1.8rem, 3vw, 2.5rem);
  line-height: 1.15;
}

.eyebrow {
  margin: 0 0 0.5rem;
  color: var(--color-primary);
  font-size: 0.8rem;
  font-weight: 800;
  letter-spacing: 0.12em;
  text-transform: uppercase;
}

/* ------------------------------
   3. Header and navigation
--------------------------------- */
.site-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 1.5rem;
  width: min(100% - 2rem, var(--container-width));
  margin-inline: auto;
  padding-block: 1.25rem;
}

.site-logo {
  color: var(--color-text);
  font-size: 1.5rem;
  font-weight: 900;
  text-decoration: none;
}

.site-nav {
  display: flex;
  flex-wrap: wrap;
  gap: 1.25rem;
}

.site-nav a {
  color: var(--color-muted);
  font-weight: 650;
  text-decoration: none;
}

.site-nav a:hover {
  color: var(--color-primary);
}

/* ------------------------------
   4. Hero section
--------------------------------- */
.hero {
  display: grid;
  grid-template-columns: minmax(0, 1.2fr) minmax(15rem, 0.8fr);
  align-items: center;
  gap: 3rem;
  min-height: 32rem;
}

.hero h1 {
  max-width: 12ch;
  margin: 0;
  font-size: clamp(2.5rem, 6vw, 5rem);
  line-height: 1.03;
  letter-spacing: -0.055em;
}

.hero__description {
  max-width: 38rem;
  margin-block: 1.25rem 1.75rem;
  color: var(--color-muted);
  font-size: 1.1rem;
}

.hero__visual {
  display: grid;
  place-items: center;
  min-height: 22rem;
  overflow: hidden;
  background: linear-gradient(135deg, #dbeafe, #bfdbfe 55%, #c7d2fe);
  border-radius: 2rem;
}

.hero__initials {
  color: #1e40af;
  font-size: clamp(5rem, 12vw, 9rem);
  font-weight: 900;
  letter-spacing: -0.08em;
}

/* ------------------------------
   5. Buttons
--------------------------------- */
.button {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  min-height: 2.8rem;
  padding: 0.75rem 1.15rem;
  color: white;
  font-weight: 750;
  text-decoration: none;
  background: var(--color-primary);
  border-radius: 0.7rem;
  transition: background-color 180ms ease, transform 180ms ease;
}

.button:hover {
  color: white;
  background: var(--color-primary-dark);
  transform: translateY(-2px);
}

/* ------------------------------
   6. About and project cards
--------------------------------- */
.about-copy {
  max-width: 48rem;
  color: var(--color-muted);
  font-size: 1.1rem;
}

.project-grid {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 1.25rem;
}

.project-card {
  overflow: hidden;
  background: var(--color-surface);
  border: 1px solid var(--color-border);
  border-radius: var(--radius-large);
  box-shadow: var(--shadow-card);
}

.project-card__visual {
  display: grid;
  place-items: center;
  min-height: 12rem;
  color: white;
  font-size: 3rem;
  font-weight: 900;
}

.project-card__visual--blue {
  background: linear-gradient(135deg, #1d4ed8, #60a5fa);
}

.project-card__visual--purple {
  background: linear-gradient(135deg, #6d28d9, #c4b5fd);
}

.project-card__visual--green {
  background: linear-gradient(135deg, #047857, #6ee7b7);
}

.project-card__body {
  padding: 1.25rem;
}

.project-card__body h3 {
  margin: 0 0 0.5rem;
}

.project-card__body p {
  color: var(--color-muted);
}

.project-card__body a {
  font-weight: 700;
}

/* ------------------------------
   7. Contact and footer
--------------------------------- */
.contact-section {
  padding: 2rem;
  background: #eff6ff;
  border: 1px solid #dbeafe;
  border-radius: var(--radius-large);
}

.site-footer {
  padding: 2rem 1rem;
  color: var(--color-muted);
  text-align: center;
}

/* ------------------------------
   8. Responsive layouts
--------------------------------- */
@media (max-width: 55rem) {
  .hero {
    grid-template-columns: 1fr;
    gap: 2rem;
    min-height: auto;
  }

  .hero__visual {
    min-height: 16rem;
  }

  .project-grid {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }
}

@media (max-width: 38rem) {
  .site-header {
    align-items: flex-start;
    flex-direction: column;
  }

  .site-nav {
    gap: 0.9rem;
  }

  .section-container {
    padding-block: 2.75rem;
  }

  .project-grid {
    grid-template-columns: 1fr;
  }

  .contact-section {
    padding: 1.25rem;
  }
}

/* ------------------------------
   9. Motion preferences
--------------------------------- */
@media (prefers-reduced-motion: reduce) {
  html {
    scroll-behavior: auto;
  }

  *,
  *::before,
  *::after {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
  }
}
```

### Run the project

1. Create the `css-portfolio` folder.
2. Save the HTML as `index.html`.
3. Save the CSS as `style.css` in the same folder.
4. Open `index.html` in a browser.
5. Resize the browser window to test the responsive breakpoints.
6. Use Developer Tools to inspect the layout and test CSS declarations.

Replace the sample name, text, and `hello@example.com` address with your own information before publishing.

## 31. Practice Exercises

Complete these exercises in order. Try each one before checking documentation or searching for a solution.

### Beginner

1. Change a page's background, text color, and font.
2. Create a profile card using `padding`, `margin`, `border`, and `border-radius`.
3. Style a navigation menu with `:hover` and `:focus-visible`.
4. Make a button with different normal, hover, and active states.

### Intermediate

5. Build a three-card row with Flexbox and make it wrap on small screens.
6. Build a responsive image gallery with CSS Grid.
7. Create a form with styled labels, inputs, and visible focus states.
8. Make a header sticky and ensure it does not cover anchor targets.

### Advanced

9. Build a dashboard with named Grid areas.
10. Create a reusable card using CSS custom properties.
11. Use container queries to change a component's layout based on its parent width.
12. Organize a stylesheet using cascade layers.
13. Add a reduced-motion alternative for an animation.
14. Refactor a large stylesheet using a consistent naming convention such as BEM.

### Mini-projects

- Personal portfolio website.
- Responsive product landing page.
- Admin dashboard layout.
- Pricing table with three plans.
- Responsive photo gallery.
- Accessible login and registration forms.

## 32. CSS Cheat Sheet

| Goal | CSS |
|---|---|
| Text color | `color: #1e293b;` |
| Background | `background-color: #fff;` |
| Font size | `font-size: 1rem;` |
| Bold text | `font-weight: 700;` |
| Center text | `text-align: center;` |
| Space inside | `padding: 1rem;` |
| Space outside | `margin: 1rem;` |
| Rounded corners | `border-radius: 0.75rem;` |
| Shadow | `box-shadow: 0 4px 12px rgb(0 0 0 / 10%);` |
| Flexbox | `display: flex;` |
| Grid | `display: grid;` |
| Center with Grid | `display: grid; place-items: center;` |
| Flex gap | `gap: 1rem;` |
| Responsive rule | `@media (min-width: 48rem) { ... }` |
| Hover state | `a:hover { ... }` |
| Keyboard focus | `:focus-visible { ... }` |
| Custom property | `--brand: #2563eb;` |
| Use custom property | `color: var(--brand);` |
| Smooth change | `transition: transform 200ms ease;` |
| Hide overflow | `overflow: hidden;` |
| Sticky position | `position: sticky; top: 0;` |

## 33. Recommended Learning Order

Follow this sequence and build small examples as you learn:

1. CSS syntax, selectors, colors, and units.
2. Cascade, specificity, and inheritance.
3. Box model, sizing, display, and overflow.
4. Typography, backgrounds, borders, and shadows.
5. Pseudo-classes, pseudo-elements, and positioning.
6. Flexbox and CSS Grid.
7. Responsive design and media queries.
8. Forms, focus states, and accessibility.
9. Transitions, transforms, and animations.
10. Custom properties, advanced selectors, container queries, and cascade layers.
11. Code organization, debugging, and performance.
12. Build the complete portfolio project without copying the code line by line.

---

## Official Documentation and Further Learning

- [MDN: CSS](https://developer.mozilla.org/en-US/docs/Web/CSS)
- [MDN: CSS Guides](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides)
- [MDN: CSS Reference](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference)
- [web.dev: Learn CSS](https://web.dev/learn/css/)
- [W3C: CSS Working Group](https://www.w3.org/Style/CSS/)

> **Final advice:** Do not only read CSS. Write the code, change values, inspect the result in Developer Tools, test different screen sizes, and build projects. CSS becomes easier when you understand how the browser calculates layout and applies the cascade.
