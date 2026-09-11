# 🎨 CSS Beginner to Advanced — Complete GitHub Guide

A complete **CSS (Cascading Style Sheets)** learning guide from **beginner to advanced**, including explanations, examples, best practices, responsive design, Flexbox, Grid, animations, variables, modern CSS, and projects.

> **Language:** English + Khmer
> **Level:** Beginner → Intermediate → Advanced
> **Purpose:** Learning, practice, projects, and GitHub README documentation

---

# 📚 Table of Contents

* [1. What is CSS?](#1-what-is-css)
* [2. How CSS Works](#2-how-css-works)
* [3. Ways to Add CSS](#3-ways-to-add-css)
* [4. CSS Syntax](#4-css-syntax)
* [5. Selectors](#5-selectors)
* [6. Colors](#6-colors)
* [7. Units](#7-units)
* [8. Fonts and Text](#8-fonts-and-text)
* [9. Backgrounds](#9-backgrounds)
* [10. Borders](#10-borders)
* [11. Width and Height](#11-width-and-height)
* [12. Margin and Padding](#12-margin-and-padding)
* [13. Box Model](#13-box-model)
* [14. Display](#14-display)
* [15. Position](#15-position)
* [16. z-index](#16-z-index)
* [17. Overflow](#17-overflow)
* [18. Pseudo-classes](#18-pseudo-classes)
* [19. Pseudo-elements](#19-pseudo-elements)
* [20. Combinators](#20-combinators)
* [21. Specificity](#21-specificity)
* [22. CSS Variables](#22-css-variables)
* [23. Flexbox](#23-flexbox)
* [24. CSS Grid](#24-css-grid)
* [25. Responsive Design](#25-responsive-design)
* [26. Media Queries](#26-media-queries)
* [27. Transitions](#27-transitions)
* [28. Transforms](#28-transforms)
* [29. Animations](#29-animations)
* [30. Gradients](#30-gradients)
* [31. Shadows](#31-shadows)
* [32. Opacity](#32-opacity)
* [33. CSS Functions](#33-css-functions)
* [34. calc()](#34-calc)
* [35. min(), max(), clamp()](#35-min-max-clamp)
* [36. CSS Nesting](#36-css-nesting)
* [37. CSS Logical Properties](#37-css-logical-properties)
* [38. Object Fit](#38-object-fit)
* [39. Filters](#39-filters)
* [40. Custom Fonts](#40-custom-fonts)
* [41. CSS @import](#41-css-import)
* [42. CSS Layers](#42-css-layers)
* [43. Container Queries](#43-container-queries)
* [44. Dark Mode](#44-dark-mode)
* [45. Accessibility](#45-accessibility)
* [46. CSS Architecture](#46-css-architecture)
* [47. Performance](#47-performance)
* [48. Best Practices](#48-best-practices)
* [49. Beginner Project](#49-beginner-project)
* [50. Intermediate Project](#50-intermediate-project)
* [51. Advanced Project](#51-advanced-project)
* [52. CSS Learning Roadmap](#52-css-learning-roadmap)

---

# 1. What is CSS?

## English

**CSS (Cascading Style Sheets)** is a stylesheet language used to control the appearance and layout of HTML elements.

HTML provides the structure:

```html
<h1>Hello World</h1>
```

CSS provides the design:

```css
h1 {
  color: blue;
  font-size: 40px;
}
```

## Khmer

**CSS (Cascading Style Sheets)** គឺជា language ដែលប្រើសម្រាប់កំណត់ **រូបរាង, ពណ៌, ទំហំ, spacing និង layout** របស់ HTML។

* HTML = Structure
* CSS = Design
* JavaScript = Behavior

### Example

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">

  <title>CSS Example</title>

  <style>
    h1 {
      color: blue;
      font-size: 40px;
    }
  </style>
</head>

<body>

  <h1>Hello CSS</h1>

</body>
</html>
```

---

# 2. How CSS Works

CSS connects selectors to declarations.

```css
selector {
  property: value;
}
```

Example:

```css
p {
  color: red;
  font-size: 20px;
}
```

Explanation:

```text
p          → Selector
color      → Property
red        → Value
font-size  → Property
20px       → Value
```

## Khmer

CSS ដំណើរការដោយជ្រើសរើស HTML element ហើយកំណត់ style ទៅលើវា។

```css
p {
  color: red;
}
```

មានន័យថា៖

> `<p>` ទាំងអស់នឹងមានអក្សរពណ៌ក្រហម។

---

# 3. Ways to Add CSS

There are 3 common ways to add CSS.

## 3.1 Inline CSS

```html
<h1 style="color: red;">Hello</h1>
```

### Khmer

CSS សរសេរផ្ទាល់នៅក្នុង HTML element។

---

## 3.2 Internal CSS

```html
<!DOCTYPE html>
<html>
<head>

  <style>
    h1 {
      color: blue;
    }
  </style>

</head>

<body>

  <h1>Hello</h1>

</body>
</html>
```

---

## 3.3 External CSS

### index.html

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">

  <title>External CSS</title>

  <link rel="stylesheet" href="style.css">
</head>

<body>

  <h1>Hello CSS</h1>

</body>
</html>
```

### style.css

```css
h1 {
  color: blue;
  font-size: 40px;
}
```

### Recommended

For real projects, **External CSS** is usually the cleanest approach.

---

# 4. CSS Syntax

Basic syntax:

```css
selector {
  property: value;
}
```

Example:

```css
body {
  background-color: white;
  color: black;
}

h1 {
  font-size: 40px;
  text-align: center;
}
```

## Khmer

* Selector → ជ្រើសរើស element
* Property → អ្វីដែលយើងចង់កែ
* Value → តម្លៃដែលយើងកំណត់

---

# 5. Selectors

Selectors are used to select HTML elements.

## 5.1 Element Selector

```css
p {
  color: blue;
}
```

---

## 5.2 Class Selector

HTML:

```html
<p class="title">Hello</p>
```

CSS:

```css
.title {
  color: red;
}
```

---

## 5.3 ID Selector

HTML:

```html
<p id="main-title">Hello</p>
```

CSS:

```css
#main-title {
  color: green;
}
```

---

## 5.4 Universal Selector

```css
* {
  margin: 0;
  padding: 0;
}
```

---

## 5.5 Multiple Selectors

```css
h1,
h2,
p {
  font-family: Arial, sans-serif;
}
```

---

## Full Example

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">

  <title>CSS Selectors</title>

  <style>

    * {
      box-sizing: border-box;
    }

    h1 {
      color: blue;
    }

    .description {
      color: green;
    }

    #special {
      color: red;
    }

  </style>
</head>

<body>

  <h1>CSS Selectors</h1>

  <p class="description">
    This is a class selector.
  </p>

  <p id="special">
    This is an ID selector.
  </p>

</body>
</html>
```

---

# 6. Colors

CSS supports several color formats.

## Named Colors

```css
h1 {
  color: red;
}
```

## HEX

```css
h1 {
  color: #ff0000;
}
```

## RGB

```css
h1 {
  color: rgb(255, 0, 0);
}
```

## RGBA

```css
h1 {
  color: rgba(255, 0, 0, 0.5);
}
```

## HSL

```css
h1 {
  color: hsl(0, 100%, 50%);
}
```

## Full Example

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">

  <title>CSS Colors</title>

  <style>

    .red {
      color: red;
    }

    .hex {
      color: #2563eb;
    }

    .rgb {
      color: rgb(34, 197, 94);
    }

    .rgba {
      color: rgba(239, 68, 68, 0.7);
    }

    .hsl {
      color: hsl(270, 70%, 50%);
    }

  </style>
</head>

<body>

  <p class="red">Named Color</p>
  <p class="hex">HEX Color</p>
  <p class="rgb">RGB Color</p>
  <p class="rgba">RGBA Color</p>
  <p class="hsl">HSL Color</p>

</body>
</html>
```

---

# 7. Units

CSS units are used for sizes.

## Absolute Units

```css
px
```

Example:

```css
h1 {
  font-size: 32px;
}
```

## Relative Units

Common units:

```text
%
em
rem
vw
vh
vmin
vmax
```

Example:

```css
.container {
  width: 80%;
}

.title {
  font-size: 2rem;
}

.hero {
  min-height: 100vh;
}
```

## Khmer

* `px` → ទំហំថេរ
* `%` → ទាក់ទងនឹង parent
* `rem` → ទាក់ទងនឹង root font-size
* `em` → ទាក់ទងនឹង font-size របស់ element/context
* `vw` → viewport width
* `vh` → viewport height

---

# 8. Fonts and Text

Important properties:

```css
font-family
font-size
font-weight
font-style
line-height
letter-spacing
text-align
text-decoration
text-transform
```

## Full Example

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">

  <title>CSS Typography</title>

  <style>

    body {
      font-family: Arial, sans-serif;
    }

    h1 {
      font-size: 40px;
      font-weight: 700;
      text-align: center;
      text-transform: uppercase;
    }

    p {
      font-size: 18px;
      line-height: 1.6;
      letter-spacing: 0.5px;
    }

    a {
      text-decoration: none;
    }

  </style>
</head>

<body>

  <h1>Typography</h1>

  <p>
    CSS allows us to control the appearance of text.
  </p>

  <a href="#">Read More</a>

</body>
</html>
```

---

# 9. Backgrounds

CSS background properties:

```css
background-color
background-image
background-size
background-position
background-repeat
```

Example:

```css
.hero {
  background-color: #111827;

  background-image: url("hero.jpg");

  background-size: cover;
  background-position: center;
  background-repeat: no-repeat;
}
```

## Khmer

`background-size: cover` មានន័យថា image នឹងព្យាយាមគ្របដណ្តប់ container ទាំងមូល។

---

# 10. Borders

```css
.box {
  border: 2px solid black;
  border-radius: 10px;
}
```

Individual borders:

```css
.box {
  border-top: 2px solid red;
  border-right: 2px solid blue;
  border-bottom: 2px solid green;
  border-left: 2px solid black;
}
```

---

# 11. Width and Height

```css
.box {
  width: 300px;
  height: 200px;
}
```

Responsive:

```css
.container {
  width: 100%;
  max-width: 1200px;
}
```

Other properties:

```css
min-width
max-width
min-height
max-height
```

---

# 12. Margin and Padding

## Margin

Space outside an element.

```css
.box {
  margin: 20px;
}
```

## Padding

Space inside an element.

```css
.box {
  padding: 20px;
}
```

Example:

```css
.card {
  margin: 30px;
  padding: 20px;
}
```

## Khmer

```text
Margin  = ចន្លោះខាងក្រៅ
Padding = ចន្លោះខាងក្នុង
```

---

# 13. Box Model

Every HTML element can be understood as:

```text
┌──────────────────────────────┐
│            Margin            │
│  ┌────────────────────────┐  │
│  │         Border         │  │
│  │  ┌──────────────────┐  │  │
│  │  │      Padding     │  │  │
│  │  │  ┌────────────┐  │  │  │
│  │  │  │  Content   │  │  │  │
│  │  │  └────────────┘  │  │  │
│  │  └──────────────────┘  │  │
│  └────────────────────────┘  │
└──────────────────────────────┘
```

Recommended:

```css
* {
  box-sizing: border-box;
}
```

This makes width/height calculations easier.

---

# 14. Display

Common values:

```css
block
inline
inline-block
none
flex
grid
```

Example:

```css
.hidden {
  display: none;
}

.container {
  display: flex;
}
```

## Block

```css
div {
  display: block;
}
```

## Inline

```css
span {
  display: inline;
}
```

## Inline-block

```css
button {
  display: inline-block;
}
```

---

# 15. Position

CSS position values:

```text
static
relative
absolute
fixed
sticky
```

## Relative

```css
.parent {
  position: relative;
}
```

## Absolute

```css
.child {
  position: absolute;
  top: 0;
  right: 0;
}
```

## Fixed

```css
.button {
  position: fixed;
  right: 20px;
  bottom: 20px;
}
```

## Sticky

```css
.navbar {
  position: sticky;
  top: 0;
}
```

## Full Example

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">

  <title>CSS Position</title>

  <style>

    .parent {
      position: relative;
      width: 400px;
      height: 250px;
      background: lightgray;
    }

    .child {
      position: absolute;
      top: 20px;
      right: 20px;

      padding: 20px;
      background: black;
      color: white;
    }

  </style>
</head>

<body>

  <div class="parent">

    <div class="child">
      Absolute Element
    </div>

  </div>

</body>
</html>
```

---

# 16. z-index

`z-index` controls stacking order.

```css
.box-one {
  position: absolute;
  z-index: 1;
}

.box-two {
  position: absolute;
  z-index: 2;
}
```

Higher `z-index` normally appears above lower stacking levels when the elements participate in compatible stacking contexts.

---

# 17. Overflow

```css
overflow: visible;
overflow: hidden;
overflow: scroll;
overflow: auto;
```

Example:

```css
.box {
  width: 300px;
  height: 150px;

  overflow: auto;
}
```

---

# 18. Pseudo-classes

Pseudo-classes describe a special state.

Common examples:

```css
:hover
:focus
:active
:visited
:first-child
:last-child
:nth-child()
:not()
```

Example:

```css
button:hover {
  background: black;
  color: white;
}
```

### Full Example

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">

  <title>Pseudo Classes</title>

  <style>

    button {
      padding: 12px 20px;
      border: none;
      cursor: pointer;
    }

    button:hover {
      background: black;
      color: white;
    }

    input:focus {
      outline: 3px solid blue;
    }

    li:first-child {
      font-weight: bold;
    }

    li:nth-child(2) {
      color: red;
    }

  </style>
</head>

<body>

  <button>Hover Me</button>

  <br><br>

  <input type="text" placeholder="Focus me">

  <ul>
    <li>First</li>
    <li>Second</li>
    <li>Third</li>
  </ul>

</body>
</html>
```

---

# 19. Pseudo-elements

Common pseudo-elements:

```css
::before
::after
::first-letter
::first-line
::selection
```

Example:

```css
.title::before {
  content: "★ ";
}
```

Full example:

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">

  <title>Pseudo Elements</title>

  <style>

    .title::before {
      content: "★ ";
    }

    .title::after {
      content: " ★";
    }

    p::first-letter {
      font-size: 40px;
      font-weight: bold;
    }

  </style>
</head>

<body>

  <h1 class="title">CSS</h1>

  <p>
    CSS is used to style web pages.
  </p>

</body>
</html>
```

---

# 20. Combinators

## Descendant

```css
.container p {
  color: blue;
}
```

Selects any `p` inside `.container`.

## Child

```css
.container > p {
  color: red;
}
```

Only direct children.

## Adjacent sibling

```css
h1 + p {
  color: green;
}
```

Selects the first `p` immediately after `h1`.

## General sibling

```css
h1 ~ p {
  color: purple;
}
```

Selects later sibling paragraphs.

---

# 21. Specificity

When multiple CSS rules target the same element, CSS uses the cascade and specificity to determine which declarations apply.

A simplified specificity order is:

```text
Inline styles
ID
Class / Attribute / Pseudo-class
Element / Pseudo-element
```

Example:

```css
p {
  color: blue;
}

.text {
  color: green;
}

#message {
  color: red;
}
```

HTML:

```html
<p id="message" class="text">
  Hello
</p>
```

The ID selector wins over the class and element selector for `color`.

## Important

Avoid unnecessary use of:

```css
!important
```

Use it only when there is a good reason.

---

# 22. CSS Variables

CSS custom properties allow reusable values.

```css
:root {
  --primary-color: #2563eb;
  --text-color: #111827;
  --spacing: 20px;
}

button {
  background: var(--primary-color);
  color: white;
  padding: var(--spacing);
}
```

## Full Example

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">

  <title>CSS Variables</title>

  <style>

    :root {
      --primary: #2563eb;
      --dark: #111827;
      --space: 20px;
    }

    body {
      margin: 0;
      font-family: Arial, sans-serif;
    }

    .card {
      padding: var(--space);
      border: 2px solid var(--primary);
    }

    .button {
      background: var(--primary);
      color: white;
      padding: 12px 20px;
      border: none;
    }

  </style>
</head>

<body>

  <div class="card">

    <h1>CSS Variables</h1>

    <button class="button">
      Click Me
    </button>

  </div>

</body>
</html>
```

---

# 23. Flexbox

Flexbox is one of the most important CSS layout systems.

Use:

```css
display: flex;
```

Important properties:

```css
flex-direction
justify-content
align-items
align-content
gap
flex-wrap
flex
flex-grow
flex-shrink
flex-basis
```

## Basic Example

```css
.container {
  display: flex;
  justify-content: center;
  align-items: center;
  gap: 20px;
}
```

## Full Example

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">

  <title>Flexbox</title>

  <style>

    * {
      box-sizing: border-box;
    }

    body {
      margin: 0;
      font-family: Arial, sans-serif;
    }

    .container {
      min-height: 100vh;

      display: flex;

      justify-content: center;
      align-items: center;

      gap: 20px;
      flex-wrap: wrap;

      padding: 20px;
    }

    .box {
      width: 150px;
      height: 150px;

      display: flex;
      justify-content: center;
      align-items: center;

      background: #2563eb;
      color: white;
    }

  </style>
</head>

<body>

  <div class="container">

    <div class="box">Box 1</div>
    <div class="box">Box 2</div>
    <div class="box">Box 3</div>

  </div>

</body>
</html>
```

## Khmer

Flexbox គឺសម្រាប់រៀបចំ elements ក្នុង row ឬ column។

```text
justify-content → រៀបចំតាម main axis
align-items     → រៀបចំតាម cross axis
gap             → ចន្លោះរវាង items
flex-direction  → row / column
```

---

# 24. CSS Grid

CSS Grid is useful for two-dimensional layouts.

```css
.container {
  display: grid;
}
```

Example:

```css
.container {
  display: grid;

  grid-template-columns: repeat(3, 1fr);

  gap: 20px;
}
```

## Full Example

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">

  <title>CSS Grid</title>

  <style>

    * {
      box-sizing: border-box;
    }

    body {
      margin: 0;
      font-family: Arial, sans-serif;
    }

    .grid {
      display: grid;

      grid-template-columns:
        repeat(3, 1fr);

      gap: 20px;

      padding: 20px;
    }

    .card {
      padding: 40px;

      background: #e5e7eb;

      text-align: center;
    }

    @media (max-width: 768px) {

      .grid {
        grid-template-columns: repeat(2, 1fr);
      }

    }

    @media (max-width: 480px) {

      .grid {
        grid-template-columns: 1fr;
      }

    }

  </style>
</head>

<body>

  <div class="grid">

    <div class="card">1</div>
    <div class="card">2</div>
    <div class="card">3</div>
    <div class="card">4</div>
    <div class="card">5</div>
    <div class="card">6</div>

  </div>

</body>
</html>
```

## Khmer

Grid គឺល្អសម្រាប់ layout ដែលមាន **rows + columns**។

---

# 25. Responsive Design

Responsive design means a website adapts to different screen sizes.

```text
Desktop
Tablet
Mobile
```

Example:

```css
.container {
  width: 1200px;
  max-width: 100%;
  margin: auto;
  padding: 20px;
}
```

---

# 26. Media Queries

Media queries apply styles based on conditions such as viewport width.

```css
@media (max-width: 768px) {

  .container {
    padding: 10px;
  }

}
```

Full example:

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">

  <meta
    name="viewport"
    content="width=device-width, initial-scale=1.0"
  >

  <title>Responsive CSS</title>

  <style>

    .container {
      display: flex;
      gap: 20px;
    }

    .card {
      flex: 1;
      padding: 40px;
      background: #e5e7eb;
    }

    @media (max-width: 768px) {

      .container {
        flex-direction: column;
      }

    }

  </style>
</head>

<body>

  <div class="container">

    <div class="card">Card 1</div>
    <div class="card">Card 2</div>
    <div class="card">Card 3</div>

  </div>

</body>
</html>
```

---

# 27. Transitions

Transitions make property changes smoother.

```css
button {
  background: black;
  color: white;

  transition:
    background-color 0.3s ease,
    transform 0.3s ease;
}

button:hover {
  background: blue;
  transform: translateY(-2px);
}
```

---

# 28. Transforms

Common transforms:

```css
translate()
translateX()
translateY()
scale()
rotate()
skew()
```

Example:

```css
.box:hover {
  transform: scale(1.1);
}
```

Multiple transforms:

```css
.box:hover {
  transform:
    translateY(-10px)
    rotate(5deg)
    scale(1.05);
}
```

---

# 29. Animations

CSS animations use `@keyframes`.

```css
@keyframes move {

  from {
    transform: translateX(0);
  }

  to {
    transform: translateX(200px);
  }

}

.box {
  animation: move 2s ease-in-out infinite alternate;
}
```

## Full Example

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">

  <title>CSS Animation</title>

  <style>

    .box {
      width: 100px;
      height: 100px;

      background: blue;

      animation:
        move 2s ease-in-out infinite alternate;
    }

    @keyframes move {

      from {
        transform: translateX(0);
      }

      to {
        transform: translateX(300px);
      }

    }

  </style>
</head>

<body>

  <div class="box"></div>

</body>
</html>
```

---

# 30. Gradients

## Linear Gradient

```css
.hero {
  background:
    linear-gradient(
      135deg,
      #2563eb,
      #7c3aed
    );
}
```

## Radial Gradient

```css
.hero {
  background:
    radial-gradient(
      circle,
      #2563eb,
      #111827
    );
}
```

---

# 31. Shadows

## Box Shadow

```css
.card {
  box-shadow:
    0 10px 30px
    rgba(0, 0, 0, 0.15);
}
```

## Text Shadow

```css
h1 {
  text-shadow:
    2px 2px 5px
    rgba(0, 0, 0, 0.3);
}
```

---

# 32. Opacity

```css
.box {
  opacity: 0.5;
}
```

Range:

```text
0   = completely transparent
1   = completely visible
```

---

# 33. CSS Functions

CSS provides useful functions:

```css
var()
calc()
min()
max()
clamp()
rgb()
hsl()
url()
```

Example:

```css
.box {
  width: calc(100% - 40px);
}
```

---

# 34. calc()

`calc()` performs calculations.

```css
.container {
  width: calc(100% - 40px);
}
```

Example:

```css
.sidebar {
  width: 300px;
}

.main {
  width: calc(100% - 300px);
}
```

---

# 35. min(), max(), clamp()

## min()

```css
.box {
  width: min(90%, 1200px);
}
```

## max()

```css
.box {
  width: max(300px, 50%);
}
```

## clamp()

`clamp(minimum, preferred, maximum)`

```css
h1 {
  font-size: clamp(
    2rem,
    5vw,
    5rem
  );
}
```

This is very useful for responsive typography.

---

# 36. CSS Nesting

Modern CSS supports nesting.

```css
.card {
  padding: 20px;

  & h2 {
    margin-bottom: 10px;
  }

  &:hover {
    transform: translateY(-5px);
  }
}
```

This can make related styles easier to organize.

> Browser support should be considered when supporting older environments.

---

# 37. CSS Logical Properties

Logical properties are useful for internationalization and different writing directions.

Instead of:

```css
margin-left: 20px;
```

you can use:

```css
margin-inline-start: 20px;
```

Other examples:

```css
padding-inline
padding-block
margin-inline
margin-block
border-inline
border-block
inset-inline
inset-block
```

Example:

```css
.card {
  padding-inline: 20px;
  padding-block: 30px;
}
```

---

# 38. Object Fit

Useful for images and videos.

```css
img {
  width: 300px;
  height: 200px;

  object-fit: cover;
}
```

Common values:

```text
fill
contain
cover
none
scale-down
```

Example:

```css
.product-image {
  width: 100%;
  height: 250px;

  object-fit: cover;
}
```

---

# 39. Filters

CSS filters can modify visual appearance.

```css
img {
  filter: grayscale(100%);
}
```

Other filters:

```css
blur()
brightness()
contrast()
grayscale()
hue-rotate()
invert()
opacity()
saturate()
sepia()
```

Example:

```css
.image:hover {
  filter: brightness(1.1) saturate(1.2);
}
```

---

# 40. Custom Fonts

You can load custom font files using `@font-face`.

```css
@font-face {
  font-family: "MyFont";

  src: url("./fonts/my-font.woff2")
    format("woff2");

  font-weight: 400;
  font-style: normal;
}

body {
  font-family: "MyFont", sans-serif;
}
```

---

# 41. CSS @import

CSS can import another stylesheet.

```css
@import url("reset.css");
@import url("components.css");
```

For many production applications, however, your build system's CSS processing approach is usually preferable to relying heavily on runtime stylesheet imports.

---

# 42. CSS Layers

CSS Cascade Layers help organize cascade priority.

```css
@layer reset, base, components, utilities;

@layer reset {

  * {
    box-sizing: border-box;
  }

}

@layer base {

  body {
    margin: 0;
  }

}

@layer components {

  .card {
    padding: 20px;
  }

}

@layer utilities {

  .hidden {
    display: none;
  }

}
```

This is useful for larger CSS projects.

---

# 43. Container Queries

Container queries allow a component to respond to the size of its container rather than only the viewport.

Example:

```css
.card-container {
  container-type: inline-size;
}

.card {
  display: block;
}

@container (min-width: 600px) {

  .card {
    display: grid;
    grid-template-columns: 1fr 1fr;
  }

}
```

## Khmer

Media Query មើលទៅលើ **viewport**។

Container Query មើលទៅលើ **container របស់ component**។

នេះមានប្រយោជន៍សម្រាប់ reusable components។

---

# 44. Dark Mode

CSS can respond to the user's preferred color scheme.

```css
@media (prefers-color-scheme: dark) {

  body {
    background: #111827;
    color: white;
  }

}
```

## Full Example

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">

  <meta
    name="viewport"
    content="width=device-width, initial-scale=1.0"
  >

  <title>Dark Mode</title>

  <style>

    :root {
      color-scheme: light dark;
    }

    body {
      margin: 0;
      padding: 40px;

      font-family: Arial, sans-serif;
    }

    .card {
      padding: 30px;
      border: 1px solid;
      border-radius: 12px;
    }

    @media (prefers-color-scheme: dark) {

      body {
        background: #111827;
        color: #f9fafb;
      }

    }

  </style>
</head>

<body>

  <div class="card">

    <h1>Dark Mode</h1>

    <p>
      This page responds to the user's preferred color scheme.
    </p>

  </div>

</body>
</html>
```

---

# 45. Accessibility

Good CSS should support accessibility.

## Do not remove focus without replacement

Bad:

```css
button:focus {
  outline: none;
}
```

Better:

```css
button:focus-visible {
  outline: 3px solid blue;
  outline-offset: 3px;
}
```

## Respect reduced motion

```css
@media (prefers-reduced-motion: reduce) {

  *,
  *::before,
  *::after {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
    scroll-behavior: auto !important;
  }

}
```

## Khmer

Accessibility មានន័យថា website អាចប្រើបានសម្រាប់មនុស្សដែលមានតម្រូវការផ្សេងៗគ្នា។

គួរយកចិត្តទុកដាក់លើ៖

* Keyboard navigation
* Focus states
* Color contrast
* Font size
* Reduced motion
* Readability

---

# 46. CSS Architecture

Large projects need organization.

Example:

```text
project/
│
├── index.html
│
├── css/
│   ├── reset.css
│   ├── variables.css
│   ├── base.css
│   ├── layout.css
│   ├── components.css
│   ├── utilities.css
│   └── main.css
│
└── images/
```

Another approach:

```text
css/
├── base/
├── components/
├── layout/
├── pages/
└── utilities/
```

## Khmer

Project ធំៗគួររៀបចំ CSS ជាផ្នែកៗ ដើម្បីងាយ:

* អាន
* Debug
* Maintain
* Reuse
* Scale

---

# 47. Performance

Good CSS can improve website performance.

### Avoid unnecessary CSS

Bad:

```css
div p span a {
  color: red;
}
```

Prefer simple class selectors:

```css
.nav-link {
  color: red;
}
```

### Avoid excessive animations

Use animations carefully, especially on mobile devices.

### Prefer transform for movement

Instead of frequently animating:

```css
left: 100px;
```

prefer:

```css
transform: translateX(100px);
```

when appropriate.

---

# 48. Best Practices

## 1. Use meaningful class names

Good:

```css
.product-card {}
```

Bad:

```css
.box1 {}
```

---

## 2. Use CSS variables

```css
:root {
  --primary-color: #2563eb;
  --text-color: #111827;
}
```

---

## 3. Use `box-sizing`

```css
*,
*::before,
*::after {
  box-sizing: border-box;
}
```

---

## 4. Avoid unnecessary `!important`

```css
/* Avoid */
color: red !important;
```

---

## 5. Make layouts responsive

Use:

```css
flex
grid
%
rem
vw
vh
clamp()
media queries
container queries
```

---

## 6. Keep CSS readable

Good:

```css
.card {
  padding: 20px;
  border-radius: 12px;
  background: white;
}
```

Avoid putting many unrelated rules into one line.

---

# 49. Beginner Project

# 👤 Personal Profile Card

## Project Structure

```text
profile-card/
│
├── index.html
└── style.css
```

## index.html

```html
<!DOCTYPE html>
<html lang="en">

<head>

  <meta charset="UTF-8">

  <meta
    name="viewport"
    content="width=device-width, initial-scale=1.0"
  >

  <title>Profile Card</title>

  <link rel="stylesheet" href="style.css">

</head>

<body>

  <main class="page">

    <section class="profile-card">

      <div class="avatar">
        H
      </div>

      <h1>Heng</h1>

      <p class="role">
        Web Developer
      </p>

      <p class="description">
        I am learning HTML, CSS, JavaScript
        and modern web development.
      </p>

      <div class="actions">

        <a href="#" class="button">
          Contact
        </a>

        <a href="#" class="button secondary">
          GitHub
        </a>

      </div>

    </section>

  </main>

</body>

</html>
```

## style.css

```css
*,
*::before,
*::after {
  box-sizing: border-box;
}

body {
  margin: 0;

  font-family:
    Arial,
    sans-serif;

  background: #f3f4f6;
  color: #111827;
}

.page {
  min-height: 100vh;

  display: flex;

  justify-content: center;
  align-items: center;

  padding: 20px;
}

.profile-card {
  width: 100%;
  max-width: 400px;

  padding: 30px;

  text-align: center;

  background: white;

  border-radius: 16px;

  box-shadow:
    0 10px 30px
    rgba(0, 0, 0, 0.1);
}

.avatar {
  width: 90px;
  height: 90px;

  margin: 0 auto 20px;

  display: flex;

  justify-content: center;
  align-items: center;

  border-radius: 50%;

  background: #2563eb;
  color: white;

  font-size: 32px;
  font-weight: bold;
}

.role {
  color: #2563eb;
  font-weight: 600;
}

.description {
  line-height: 1.6;
  color: #4b5563;
}

.actions {
  display: flex;

  justify-content: center;

  gap: 12px;

  margin-top: 24px;
}

.button {
  padding: 12px 18px;

  border-radius: 8px;

  background: #2563eb;

  color: white;

  text-decoration: none;

  transition:
    transform 0.2s ease,
    opacity 0.2s ease;
}

.button:hover {
  transform: translateY(-2px);
  opacity: 0.9;
}

.button.secondary {
  background: #111827;
}
```

---

# 50. Intermediate Project

# 🛍️ Responsive Product Page

## Project Structure

```text
product-page/
│
├── index.html
└── style.css
```

## index.html

```html
<!DOCTYPE html>
<html lang="en">

<head>

  <meta charset="UTF-8">

  <meta
    name="viewport"
    content="width=device-width, initial-scale=1.0"
  >

  <title>Product Page</title>

  <link rel="stylesheet" href="style.css">

</head>

<body>

  <header class="navbar">

    <h1 class="logo">
      Shop
    </h1>

    <nav>
      <a href="#">Home</a>
      <a href="#">Products</a>
      <a href="#">Contact</a>
    </nav>

  </header>

  <main>

    <section class="product">

      <div class="product-image">

        <img
          src="https://picsum.photos/700/700"
          alt="Product"
        >

      </div>

      <div class="product-info">

        <p class="category">
          Electronics
        </p>

        <h2>
          Modern Headphones
        </h2>

        <p class="description">
          High-quality wireless headphones
          designed for everyday use.
        </p>

        <p class="price">
          $99.00
        </p>

        <button class="buy-button">
          Add to Cart
        </button>

      </div>

    </section>

  </main>

</body>

</html>
```

## style.css

```css
*,
*::before,
*::after {
  box-sizing: border-box;
}

:root {
  --primary: #2563eb;
  --text: #111827;
  --muted: #6b7280;
  --background: #f9fafb;
}

body {
  margin: 0;

  font-family:
    Arial,
    sans-serif;

  color: var(--text);

  background:
    var(--background);
}

.navbar {
  min-height: 70px;

  padding:
    0 5%;

  display: flex;

  justify-content: space-between;
  align-items: center;

  background: white;

  border-bottom:
    1px solid #e5e7eb;
}

.logo {
  margin: 0;
}

.navbar nav {
  display: flex;

  gap: 20px;
}

.navbar a {
  color: var(--text);

  text-decoration: none;
}

.product {
  width: min(1100px, 90%);

  margin: 60px auto;

  display: grid;

  grid-template-columns:
    repeat(2, 1fr);

  gap: 60px;

  align-items: center;
}

.product-image img {
  width: 100%;

  display: block;

  border-radius: 20px;

  object-fit: cover;
}

.category {
  color: var(--primary);

  font-weight: 600;
}

.product-info h2 {
  font-size:
    clamp(2rem, 5vw, 4rem);

  margin:
    10px 0 20px;
}

.description {
  color: var(--muted);

  line-height: 1.7;
}

.price {
  font-size: 32px;

  font-weight: bold;

  margin:
    30px 0;
}

.buy-button {
  padding:
    14px 24px;

  border: none;

  border-radius: 8px;

  background:
    var(--primary);

  color: white;

  font-size: 16px;

  cursor: pointer;

  transition:
    transform 0.2s ease;
}

.buy-button:hover {
  transform:
    translateY(-2px);
}

@media (max-width: 768px) {

  .navbar {
    padding: 20px;

    flex-direction: column;

    gap: 15px;
  }

  .product {
    grid-template-columns: 1fr;

    margin:
      30px auto;
  }

}
```

---

# 51. Advanced Project

# 🍽️ Responsive Restaurant Website

This project combines:

```text
CSS Variables
Flexbox
Grid
Responsive Design
Media Queries
Pseudo-classes
Transitions
Animations
Typography
Cards
Navigation
Hero section
```

## Project Structure

```text
restaurant/
│
├── index.html
├── style.css
└── images/
    ├── hero.jpg
    ├── food-1.jpg
    ├── food-2.jpg
    └── food-3.jpg
```

## index.html

```html
<!DOCTYPE html>
<html lang="en">

<head>

  <meta charset="UTF-8">

  <meta
    name="viewport"
    content="width=device-width, initial-scale=1.0"
  >

  <meta
    name="description"
    content="Modern restaurant website"
  >

  <title>Delicious Restaurant</title>

  <link
    rel="stylesheet"
    href="style.css"
  >

</head>

<body>

  <header class="header">

    <div class="container nav">

      <a href="#" class="logo">
        Delicious
      </a>

      <nav class="menu">

        <a href="#home">Home</a>

        <a href="#menu">Menu</a>

        <a href="#about">About</a>

        <a href="#contact">Contact</a>

      </nav>

      <a href="#reservation"
         class="nav-button">
        Reserve
      </a>

    </div>

  </header>

  <main>

    <section
      id="home"
      class="hero"
    >

      <div class="container hero-content">

        <div>

          <p class="eyebrow">
            Fresh • Modern • Delicious
          </p>

          <h1>
            Good Food.
            Great Moments.
          </h1>

          <p>
            Enjoy delicious food made
            with fresh ingredients.
          </p>

          <div class="hero-actions">

            <a
              href="#menu"
              class="button primary"
            >
              View Menu
            </a>

            <a
              href="#reservation"
              class="button secondary"
            >
              Reserve Table
            </a>

          </div>

        </div>

      </div>

    </section>

    <section
      id="menu"
      class="section"
    >

      <div class="container">

        <div class="section-heading">

          <p class="eyebrow">
            Our Menu
          </p>

          <h2>
            Popular Dishes
          </h2>

        </div>

        <div class="food-grid">

          <article class="food-card">

            <img
              src="images/food-1.jpg"
              alt="Italian pasta"
            >

            <div class="food-content">

              <h3>
                Italian Pasta
              </h3>

              <p>
                Fresh pasta with
                delicious sauce.
              </p>

              <strong>
                $12
              </strong>

            </div>

          </article>

          <article class="food-card">

            <img
              src="images/food-2.jpg"
              alt="Grilled steak"
            >

            <div class="food-content">

              <h3>
                Grilled Steak
              </h3>

              <p>
                Tender steak with
                fresh vegetables.
              </p>

              <strong>
                $24
              </strong>

            </div>

          </article>

          <article class="food-card">

            <img
              src="images/food-3.jpg"
              alt="Fresh salad"
            >

            <div class="food-content">

              <h3>
                Fresh Salad
              </h3>

              <p>
                Healthy salad with
                fresh ingredients.
              </p>

              <strong>
                $10
              </strong>

            </div>

          </article>

        </div>

      </div>

    </section>

    <section
      id="about"
      class="about section"
    >

      <div class="container about-grid">

        <div>

          <p class="eyebrow">
            About Us
          </p>

          <h2>
            We Cook With Passion
          </h2>

          <p>
            Our restaurant focuses on
            fresh ingredients, quality
            service and memorable
            dining experiences.
          </p>

        </div>

        <div class="about-box">

          <strong>
            10+
          </strong>

          <span>
            Years of Experience
          </span>

        </div>

      </div>

    </section>

    <section
      id="reservation"
      class="section reservation"
    >

      <div class="container">

        <div class="reservation-card">

          <p class="eyebrow">
            Reservation
          </p>

          <h2>
            Book Your Table
          </h2>

          <form class="reservation-form">

            <label>
              Name
              <input
                type="text"
                name="name"
                required
              >
            </label>

            <label>
              Email
              <input
                type="email"
                name="email"
                required
              >
            </label>

            <label>
              Guests
              <input
                type="number"
                name="guests"
                min="1"
                max="20"
                required
              >
            </label>

            <button
              type="submit"
              class="button primary"
            >
              Reserve Table
            </button>

          </form>

        </div>

      </div>

    </section>

  </main>

  <footer
    id="contact"
    class="footer"
  >

    <div class="container">

      <p>
        © 2026 Delicious Restaurant.
        All rights reserved.
      </p>

    </div>

  </footer>

</body>

</html>
```

## style.css

```css
*,
*::before,
*::after {
  box-sizing: border-box;
}

:root {
  --primary: #c2410c;
  --primary-dark: #9a3412;

  --text: #1f2937;
  --muted: #6b7280;

  --background: #fffaf5;
  --surface: #ffffff;

  --border: #e5e7eb;

  --radius: 16px;

  --container:
    1100px;
}

html {
  scroll-behavior: smooth;
}

body {
  margin: 0;

  font-family:
    Arial,
    sans-serif;

  color: var(--text);

  background:
    var(--background);

  line-height: 1.6;
}

img {
  max-width: 100%;
  height: auto;
}

a {
  color: inherit;
}

.container {
  width:
    min(
      90%,
      var(--container)
    );

  margin-inline: auto;
}

/* =========================
   HEADER
========================= */

.header {
  position: sticky;

  top: 0;

  z-index: 100;

  background:
    rgba(255, 255, 255, 0.95);

  backdrop-filter:
    blur(10px);

  border-bottom:
    1px solid var(--border);
}

.nav {
  min-height: 70px;

  display: flex;

  align-items: center;

  justify-content: space-between;

  gap: 20px;
}

.logo {
  font-size: 24px;

  font-weight: 800;

  text-decoration: none;
}

.menu {
  display: flex;

  gap: 24px;
}

.menu a {
  text-decoration: none;

  transition:
    color 0.2s ease;
}

.menu a:hover {
  color:
    var(--primary);
}

.nav-button {
  padding:
    10px 16px;

  border-radius: 8px;

  background:
    var(--primary);

  color: white;

  text-decoration: none;
}

/* =========================
   HERO
========================= */

.hero {
  min-height:
    80vh;

  display: flex;

  align-items: center;

  background:
    linear-gradient(
      135deg,
      #fff7ed,
      #ffedd5
    );
}

.hero-content {
  padding-block:
    80px;
}

.eyebrow {
  margin: 0 0 10px;

  color:
    var(--primary);

  font-weight: 700;

  text-transform:
    uppercase;

  letter-spacing:
    1px;
}

.hero h1 {
  max-width:
    700px;

  margin:
    0 0 20px;

  font-size:
    clamp(
      2.5rem,
      8vw,
      5rem
    );

  line-height:
    1.05;
}

.hero p {
  max-width:
    600px;

  color:
    var(--muted);

  font-size:
    18px;
}

.hero-actions {
  display: flex;

  flex-wrap: wrap;

  gap: 12px;

  margin-top:
    30px;
}

/* =========================
   BUTTON
========================= */

.button {
  display: inline-block;

  padding:
    13px 20px;

  border-radius:
    10px;

  text-decoration:
    none;

  border:
    1px solid transparent;

  cursor: pointer;

  transition:
    transform 0.2s ease,
    background-color 0.2s ease;
}

.button:hover {
  transform:
    translateY(-2px);
}

.button.primary {
  background:
    var(--primary);

  color:
    white;
}

.button.primary:hover {
  background:
    var(--primary-dark);
}

.button.secondary {
  background:
    white;

  border-color:
    var(--border);
}

/* =========================
   SECTIONS
========================= */

.section {
  padding-block:
    90px;
}

.section-heading {
  margin-bottom:
    40px;
}

.section-heading h2,
.about h2,
.reservation h2 {
  margin:
    0;

  font-size:
    clamp(
      2rem,
      5vw,
      3.5rem
    );
}

/* =========================
   FOOD GRID
========================= */

.food-grid {
  display: grid;

  grid-template-columns:
    repeat(
      3,
      minmax(0, 1fr)
    );

  gap: 24px;
}

.food-card {
  overflow: hidden;

  background:
    var(--surface);

  border:
    1px solid var(--border);

  border-radius:
    var(--radius);

  transition:
    transform 0.25s ease,
    box-shadow 0.25s ease;
}

.food-card:hover {
  transform:
    translateY(-6px);

  box-shadow:
    0 15px 40px
    rgba(0, 0, 0, 0.1);
}

.food-card img {
  width: 100%;

  height: 240px;

  object-fit:
    cover;

  display: block;
}

.food-content {
  padding:
    24px;
}

.food-content h3 {
  margin:
    0 0 8px;

  font-size:
    24px;
}

.food-content p {
  color:
    var(--muted);
}

.food-content strong {
  font-size:
    20px;

  color:
    var(--primary);
}

/* =========================
   ABOUT
========================= */

.about {
  background:
    white;
}

.about-grid {
  display: grid;

  grid-template-columns:
    2fr 1fr;

  gap: 40px;

  align-items: center;
}

.about-box {
  min-height:
    250px;

  display: flex;

  flex-direction: column;

  justify-content: center;

  align-items: center;

  border-radius:
    var(--radius);

  background:
    #fff7ed;

  text-align:
    center;
}

.about-box strong {
  font-size:
    64px;

  color:
    var(--primary);
}

.about-box span {
  color:
    var(--muted);
}

/* =========================
   RESERVATION
========================= */

.reservation-card {
  max-width:
    700px;

  margin-inline:
    auto;

  padding:
    40px;

  background:
    white;

  border:
    1px solid var(--border);

  border-radius:
    var(--radius);
}

.reservation-form {
  display: grid;

  gap: 20px;

  margin-top:
    30px;
}

.reservation-form label {
  display: grid;

  gap: 8px;

  font-weight:
    600;
}

.reservation-form input {
  width: 100%;

  padding:
    13px 14px;

  border:
    1px solid #d1d5db;

  border-radius:
    8px;

  font: inherit;
}

.reservation-form input:focus {
  outline:
    3px solid
    rgba(194, 65, 12, 0.2);

  border-color:
    var(--primary);
}

/* =========================
   FOOTER
========================= */

.footer {
  padding:
    30px 0;

  background:
    #111827;

  color:
    white;

  text-align:
    center;
}

/* =========================
   RESPONSIVE
========================= */

@media (max-width: 800px) {

  .menu {
    display: none;
  }

  .food-grid {
    grid-template-columns:
      repeat(
        2,
        minmax(0, 1fr)
      );
  }

  .about-grid {
    grid-template-columns:
      1fr;
  }

}

@media (max-width: 550px) {

  .nav-button {
    display: none;
  }

  .food-grid {
    grid-template-columns:
      1fr;
  }

  .section {
    padding-block:
      60px;
  }

  .reservation-card {
    padding:
      25px;
  }

  .hero-actions {
    flex-direction:
      column;
  }

  .hero-actions .button {
    text-align:
      center;
  }

}

/* =========================
   ACCESSIBILITY
========================= */

:focus-visible {
  outline:
    3px solid
    var(--primary);

  outline-offset:
    3px;
}

@media (prefers-reduced-motion: reduce) {

  *,
  *::before,
  *::after {
    animation-duration:
      0.01ms !important;

    animation-iteration-count:
      1 !important;

    transition-duration:
      0.01ms !important;

    scroll-behavior:
      auto !important;
  }

}
```

---

# 52. CSS Learning Roadmap

Follow this order when learning CSS.

## 🟢 Beginner

Learn:

```text
1. CSS Introduction
2. Syntax
3. Selectors
4. Colors
5. Units
6. Fonts
7. Text
8. Backgrounds
9. Borders
10. Width / Height
11. Margin
12. Padding
13. Box Model
14. Display
```

---

## 🟡 Intermediate

Then learn:

```text
15. Position
16. z-index
17. Overflow
18. Pseudo-classes
19. Pseudo-elements
20. Combinators
21. Specificity
22. Flexbox
23. Grid
24. Responsive Design
25. Media Queries
26. Transitions
27. Transforms
28. Animations
29. Gradients
30. Shadows
```

---

## 🔴 Advanced

Then learn:

```text
31. CSS Variables
32. calc()
33. min()
34. max()
35. clamp()
36. CSS Nesting
37. Logical Properties
38. Object Fit
39. Filters
40. Custom Fonts
41. CSS Layers
42. Container Queries
43. Dark Mode
44. Accessibility
45. CSS Architecture
46. Performance
47. Design Systems
48. Component-based CSS
```

---

# 🧠 CSS Mental Model

When building a website, think about CSS in this order:

```text
HTML
 ↓
Select elements
 ↓
Set box model
 ↓
Set typography
 ↓
Choose layout
 ↓
Flexbox / Grid
 ↓
Responsive design
 ↓
Interactions
 ↓
Transitions
 ↓
Animations
 ↓
Accessibility
 ↓
Performance
```

---

# 📌 Important CSS Properties Cheat Sheet

## Layout

```css
display
position
top
right
bottom
left
z-index
```

## Box Model

```css
width
height
margin
padding
border
box-sizing
```

## Flexbox

```css
display: flex
flex-direction
justify-content
align-items
flex-wrap
gap
flex
flex-grow
flex-shrink
```

## Grid

```css
display: grid
grid-template-columns
grid-template-rows
grid-column
grid-row
gap
place-items
```

## Typography

```css
font-family
font-size
font-weight
font-style
line-height
letter-spacing
text-align
text-decoration
text-transform
```

## Background

```css
background
background-color
background-image
background-size
background-position
background-repeat
```

## Effects

```css
opacity
box-shadow
text-shadow
filter
transform
transition
animation
```

## Responsive

```css
@media
@container
clamp()
min()
max()
```

---

# 🎯 Final CSS Checklist

Before considering yourself comfortable with CSS, you should be able to:

* [ ] Understand CSS syntax
* [ ] Use selectors
* [ ] Understand specificity
* [ ] Use colors
* [ ] Use CSS units
* [ ] Style typography
* [ ] Understand the box model
* [ ] Use margin and padding
* [ ] Use `display`
* [ ] Understand positioning
* [ ] Use Flexbox
* [ ] Use CSS Grid
* [ ] Build responsive layouts
* [ ] Use media queries
* [ ] Create hover effects
* [ ] Use transitions
* [ ] Use transforms
* [ ] Create animations
* [ ] Use CSS variables
* [ ] Use `calc()`
* [ ] Use `clamp()`
* [ ] Understand container queries
* [ ] Create dark mode
* [ ] Consider accessibility
* [ ] Organize large CSS projects
* [ ] Optimize CSS
* [ ] Build complete responsive websites

---

# 🇰🇭 សង្ខេបជាភាសាខ្មែរ

CSS គឺជាផ្នែកសំខាន់មួយសម្រាប់ Frontend Development។

ចងចាំ៖

```text
HTML
= Structure
= រចនាសម្ព័ន្ធ

CSS
= Style + Layout
= រូបរាង + ការរៀបចំ

JavaScript
= Behavior
= មុខងារ / អន្តរកម្ម
```

លំដាប់ដែលគួររៀន៖

```text
CSS Basics
     ↓
Selectors
     ↓
Box Model
     ↓
Display
     ↓
Position
     ↓
Flexbox
     ↓
Grid
     ↓
Responsive Design
     ↓
Animation
     ↓
CSS Variables
     ↓
Advanced CSS
     ↓
Accessibility
     ↓
Performance
     ↓
Real Projects
```

**គោលដៅសំខាន់បំផុត មិនមែនចាំ CSS properties ទាំងអស់ទេ។**

ត្រូវយល់ថា៖

> **"How does CSS calculate size, position, layout, and cascade?"**

នៅពេលយល់ពី **Box Model + Cascade + Flexbox + Grid + Responsive Design** អ្នកនឹងអាចបង្កើត UI ភាគច្រើនដែលត្រូវការសម្រាប់ Web Development។

---

# 🚀 Recommended Practice Projects

After completing this guide, build these projects:

```text
1. Profile Card
2. Login Page
3. Registration Page
4. Landing Page
5. Portfolio Website
6. Product Page
7. Pricing Page
8. Dashboard
9. Restaurant Website
10. E-commerce Website
11. Admin Panel
12. Responsive Blog
13. SaaS Landing Page
14. Company Website
15. Full Responsive Web Application UI
```

---

# ⭐ Final Advice

Don't learn CSS only by memorizing properties.

Learn by building.

```text
Learn
 ↓
Write Code
 ↓
Break It
 ↓
Debug It
 ↓
Understand Why
 ↓
Build Project
 ↓
Repeat
```

The most important CSS concepts to master are:

```text
1. Box Model
2. Cascade
3. Specificity
4. Flexbox
5. Grid
6. Responsive Design
7. Positioning
8. CSS Variables
9. Accessibility
10. Component Architecture
```

Once these concepts become natural, advanced CSS becomes much easier.
