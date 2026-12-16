# Complete CSS Course: Beginner to Advanced

A practical CSS guide with explanations, examples, and complete projects. Use this README as a learning path and reference.

## Table of Contents

1. What Is CSS?
2. Adding CSS to HTML
3. CSS Syntax and Comments
4. Selectors
5. Cascade, Specificity, and Inheritance
6. Colors and Units
7. Box Model
8. Display and Visibility
9. Sizing and Overflow
10. Typography
11. Backgrounds, Borders, and Shadows
12. Pseudo-Classes and Pseudo-Elements
13. Positioning and Stacking
14. Flexbox
15. CSS Grid
16. Responsive Design
17. Container Queries
18. Forms and Focus States
19. Transitions and Transforms
20. Animations
21. CSS Custom Properties
22. CSS Functions
23. Advanced Selectors
24. Cascade Layers and Feature Queries
25. CSS Nesting
26. BEM and CSS Architecture
27. Accessibility
28. Performance
29. Debugging
30. Complete Responsive Project
31. Practice Exercises
32. CSS Cheat Sheet
33. Recommended Learning Order

---

# 1. What Is CSS?

**CSS (Cascading Style Sheets)** is a stylesheet language used to control the appearance and layout of HTML documents.

HTML defines the structure of a webpage. CSS controls how that structure looks.

CSS is used to:

- Change colors and backgrounds.
- Style text and fonts.
- Control spacing and dimensions.
- Create website layouts.
- Make responsive websites.
- Add transitions and animations.

### First CSS example

**index.html**

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>My First CSS Website</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

    <main class="card">
        <h1>Hello CSS!</h1>
        <p>Welcome to my first CSS website.</p>
        <button>Get Started</button>
    </main>

</body>
</html>
```

**style.css**

```css
body {
    margin: 0;
    min-height: 100vh;
    display: grid;
    place-items: center;
    font-family: Arial, sans-serif;
    background-color: #f1f5f9;
}

.card {
    width: min(90%, 400px);
    padding: 30px;
    text-align: center;
    background-color: white;
    border-radius: 15px;
    box-shadow: 0 10px 25px rgb(0 0 0 / 10%);
}

h1 {
    color: #2563eb;
}

p {
    color: #475569;
}

button {
    padding: 10px 20px;
    color: white;
    background-color: #2563eb;
    border: none;
    border-radius: 8px;
    cursor: pointer;
}
```

**Explanation:**

- `body` styles the entire webpage.
- `.card` selects the element with the card class.
- `padding` creates inner spacing.
- `background-color` changes the background.
- `border-radius` rounds the corners.
- `box-shadow` creates a shadow.

# 2. Adding CSS to HTML

There are three methods.

### 2.1 External CSS

Recommended for real projects.

```html
<head>
    <link rel="stylesheet" href="style.css">
</head>
```

### 2.2 Internal CSS

CSS is written inside the HTML document.

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <title>Internal CSS</title>

    <style>
        body {
            background-color: lightblue;
        }

        h1 {
            color: darkblue;
        }
    </style>
</head>
<body>
    <h1>Hello World</h1>
</body>
</html>
```

### 2.3 Inline CSS

CSS is written directly inside an HTML element.

```html
<h1 style="color: red; font-size: 40px;">
    Hello World
</h1>
```

**Best practice:** Use external CSS for normal application development because it makes your code easier to organize, reuse, and maintain.

# 3. CSS Syntax and Comments

CSS syntax consists of a selector and a declaration block.

```css
selector {
    property: value;
}
```

Example:

```css
h1 {
    color: blue;
    font-size: 36px;
    text-align: center;
}
```

Explanation:

- `h1` is the selector.
- `color` is a property.
- `blue` is its value.
- `font-size` controls text size.
- Each declaration ends with a semicolon.

### CSS comments

```css
/* This is a CSS comment */

body {
    background-color: white;
}

/*
   Multiple-line
   CSS comment
*/
```

Comments help developers understand their code.

# 4. CSS Selectors

Selectors specify which HTML elements CSS should style.

### 4.1 Element selector

```css
p {
    color: blue;
}
```

Styles every paragraph.

### 4.2 Class selector

HTML:

```html
<p class="description">Hello CSS</p>
```

CSS:

```css
.description {
    color: green;
    font-size: 20px;
}
```

A class starts with a dot (`.`) in CSS.

### 4.3 ID selector

HTML:

```html
<h1 id="title">My Website</h1>
```

CSS:

```css
#title {
    color: red;
}
```

An ID starts with `#`.

### 4.4 Universal selector

```css
* {
    box-sizing: border-box;
}
```

Selects every element.

### 4.5 Group selector

```css
h1, h2, p {
    font-family: Arial, sans-serif;
}
```

Applies the same declarations to multiple selectors.

### 4.6 Descendant selector

```css
.container p {
    color: blue;
}
```

Selects all paragraphs inside `.container`, including nested descendants.

### 4.7 Child selector

```css
.container > p {
    color: red;
}
```

Selects only direct paragraph children.

### 4.8 Adjacent sibling selector

```css
h2 + p {
    color: green;
}
```

Selects the first paragraph immediately following an `h2`.

### 4.9 General sibling selector

```css
h2 ~ p {
    color: purple;
}
```

Selects subsequent paragraph siblings of an `h2`.

### 4.10 Attribute selectors

```css
input[type="email"] {
    border: 2px solid blue;
}

a[href^="https"] {
    color: green;
}

a[href$=".pdf"] {
    font-weight: bold;
}
```

# 5. Cascade, Specificity, and Inheritance

The cascade determines which CSS declarations are applied when multiple rules target the same element.

### 5.1 Specificity

Specificity helps determine which selector wins when declarations have the same cascade priority.

General selector specificity:

1. ID selectors.
2. Class, attribute, and pseudo-class selectors.
3. Element and pseudo-element selectors.

Example:

```css
p {
    color: black;
}

.message {
    color: green;
}

#message {
    color: blue;
}
```

HTML:

```html
<p id="message" class="message">
    Hello CSS
</p>
```

The text becomes blue because the ID selector has greater specificity in this example.

### 5.2 Source order

When cascade priority and specificity are equal, the later declaration wins.

```css
.title {
    color: red;
}

.title {
    color: blue;
}
```

The final text color is blue.

### 5.3 Inheritance

Some properties are inherited from parent elements.

```css
body {
    color: #333;
    font-family: Arial, sans-serif;
}
```

Text inside the body normally inherits these properties.

Properties such as `margin` and `border` are not normally inherited.

### 5.4 Important

```css
.title {
    color: red !important;
}
```

`!important` changes cascade priority. Avoid using it routinely because it makes styles harder to maintain.

# 6. Colors and Units

## 6.1 Color formats

```css
.colors {
    color: red;
    background-color: #2563eb;
    border-color: rgb(0 0 255);
}

.transparent {
    background-color: rgb(37 99 235 / 20%);
}

.hsl-example {
    color: hsl(220 80% 50%);
}
```

Supported formats include:

- Named colors.
- HEX.
- RGB and RGBA.
- HSL and HSLA.

## 6.2 CSS units

| Unit | Meaning |
|---|---|
| px | CSS pixels |
| % | Percentage |
| em | Relative to the element's font size |
| rem | Relative to the root font size |
| vw | 1% of viewport width |
| vh | 1% of viewport height |
| dvh | 1% of dynamic viewport height |
| fr | Fraction of available Grid space |

Example:

```css
.container {
    width: 80%;
    max-width: 1200px;
    padding: 2rem;
    margin: 2rem auto;
}

.title {
    font-size: 3rem;
}
```

**Tip:** Use `rem` for many typography and spacing values. Use flexible units to create responsive layouts.

# 7. CSS Box Model

Every HTML element is represented by a rectangular box.

The box model contains:

1. Content.
2. Padding.
3. Border.
4. Margin.

Example:

```css
.box {
    width: 300px;
    height: 200px;
    padding: 20px;
    border: 5px solid black;
    margin: 20px;
}
```

With the default `content-box`, the total content width plus padding and border is:

300 + 40 + 10 = 350px.

### Recommended box-sizing reset

```css
*,
*::before,
*::after {
    box-sizing: border-box;
}
```

With `border-box`, the declared width includes padding and border.

### Margin shorthand

```css
.box {
    margin: 10px;
    margin: 10px 20px;
    margin: 10px 20px 30px;
    margin: 10px 20px 30px 40px;
}
```

The four-value order is:

Top, Right, Bottom, Left.

### Padding shorthand

```css
.card {
    padding: 20px;
    padding: 10px 20px;
}
```

### Logical spacing

```css
.card {
    padding-inline: 20px;
    padding-block: 10px;
    margin-inline: auto;
}
```

Logical properties make layouts more adaptable to different writing directions.

# 8. Display and Visibility

The `display` property controls how elements participate in layout.

```css
.block {
    display: block;
}

.inline {
    display: inline;
}

.inline-block {
    display: inline-block;
}

.flex {
    display: flex;
}

.grid {
    display: grid;
}

.hidden {
    display: none;
}
```

Explanation:

| Value | Description |
|---|---|
| block | Starts a new line and uses available inline space |
| inline | Flows within text |
| inline-block | Flows inline but supports width and height |
| flex | Creates a Flexbox container |
| grid | Creates a Grid container |
| none | Removes the element from layout |

### Visibility comparison

```css
.hidden {
    display: none;
}

.invisible {
    visibility: hidden;
}

.transparent {
    opacity: 0;
}
```

- `display: none` removes the element from layout.
- `visibility: hidden` hides the element but preserves its space.
- `opacity: 0` makes it transparent but does not automatically remove its interaction or keyboard-focus behavior.

# 9. Sizing and Overflow

```css
.container {
    width: 100%;
    max-width: 1200px;
    min-height: 300px;
    overflow: auto;
}

.text {
    overflow: hidden;
    white-space: nowrap;
    text-overflow: ellipsis;
}

.scroll-box {
    max-height: 200px;
    overflow-y: auto;
}
```

Important properties:

- `width`
- `height`
- `min-width`
- `max-width`
- `min-height`
- `max-height`
- `overflow`
- `overflow-x`
- `overflow-y`

Overflow controls what happens when content is larger than its containing box.

# 10. Typography

Typography controls how text appears.

```css
body {
    font-family: Arial, sans-serif;
    font-size: 16px;
    font-weight: 400;
    line-height: 1.6;
    color: #333;
}

h1 {
    font-size: 40px;
    font-weight: 700;
    text-align: center;
    letter-spacing: -1px;
}

p {
    text-align: left;
    text-decoration: none;
    text-transform: none;
}
```

Important properties:

| Property | Purpose |
|---|---|
| font-family | Font type |
| font-size | Text size |
| font-weight | Text thickness |
| font-style | Normal or italic |
| line-height | Line spacing |
| letter-spacing | Character spacing |
| text-align | Text alignment |
| text-decoration | Underline, overline, etc. |
| text-transform | Uppercase or lowercase |

### Responsive typography

```css
h1 {
    font-size: clamp(2rem, 5vw, 4rem);
}
```

The value grows and shrinks within the defined limits.

# 11. Backgrounds, Borders, and Shadows

```css
.card {
    background-color: white;
    background-image: linear-gradient(
        135deg,
        #dbeafe,
        #eff6ff
    );

    background-position: center;
    background-repeat: no-repeat;
    background-size: cover;

    border: 1px solid #ddd;
    border-radius: 15px;

    box-shadow: 0 8px 20px rgb(0 0 0 / 10%);
}
```

### Border examples

```css
.box {
    border: 2px solid black;
    border-radius: 10px;
}

.top-border {
    border-top: 3px solid red;
}

.circle {
    width: 100px;
    aspect-ratio: 1;
    border-radius: 50%;
}
```

### Text shadow

```css
h1 {
    text-shadow: 2px 2px 4px rgb(0 0 0 / 25%);
}
```

Use an HTML image with meaningful alternative text when an image conveys important information. Decorative background images should not carry essential information.

# 12. Pseudo-Classes and Pseudo-Elements

## 12.1 Pseudo-classes

Pseudo-classes select elements based on their state or position.

```css
button:hover {
    background-color: blue;
}

button:active {
    transform: translateY(1px);
}

input:focus {
    border-color: blue;
}

input:disabled {
    opacity: 0.5;
}

li:first-child {
    color: red;
}

li:last-child {
    color: blue;
}

li:nth-child(even) {
    background-color: #eee;
}
```

## 12.2 Pseudo-elements

Pseudo-elements style specific parts of elements or generate decorative content.

```css
.title::before {
    content: "★ ";
    color: gold;
}

.title::after {
    content: " ✓";
    color: green;
}

::selection {
    color: white;
    background-color: blue;
}
```

Important pseudo-elements:

- `::before`
- `::after`
- `::first-letter`
- `::first-line`
- `::selection`
- `::placeholder`

Do not use generated content as the only source of essential information.

# 13. Positioning and Stacking

CSS positioning controls where an element appears.

```css
.static {
    position: static;
}

.relative {
    position: relative;
    top: 10px;
    left: 10px;
}

.absolute {
    position: absolute;
    top: 0;
    right: 0;
}

.fixed {
    position: fixed;
    right: 20px;
    bottom: 20px;
}

.sticky {
    position: sticky;
    top: 0;
}
```

### Explanation

| Position | Behavior |
|---|---|
| static | Normal document flow |
| relative | Positioned relative to its normal position |
| absolute | Removed from normal flow and positioned against its containing block |
| fixed | Usually positioned relative to the viewport |
| sticky | Switches between normal positioning and sticking within its scroll container |

### Example: Absolute positioning

```html
<div class="container">
    <span class="badge">NEW</span>
    <h2>Product</h2>
</div>
```

```css
.container {
    position: relative;
    padding: 40px;
    background-color: #eee;
}

.badge {
    position: absolute;
    top: 10px;
    right: 10px;
    padding: 5px 10px;
    color: white;
    background-color: red;
}
```

### Z-index

```css
.back {
    position: absolute;
    z-index: 1;
}

.front {
    position: absolute;
    z-index: 2;
}
```

A higher `z-index` controls stacking order within its stacking context. Stacking contexts can prevent a child element from appearing above elements outside its context.

# 14. Flexbox

Flexbox is a one-dimensional layout system used to arrange elements in a row or column.

### Complete Flexbox example

**index.html**

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Flexbox Website</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

    <header class="navbar">
        <h1>My Website</h1>

        <nav>
            <ul>
                <li><a href="#home">Home</a></li>
                <li><a href="#about">About</a></li>
                <li><a href="#contact">Contact</a></li>
            </ul>
        </nav>
    </header>

    <main class="cards">
        <article class="card">
            <h2>HTML</h2>
            <p>Website structure.</p>
        </article>

        <article class="card">
            <h2>CSS</h2>
            <p>Website styling.</p>
        </article>

        <article class="card">
            <h2>JavaScript</h2>
            <p>Website behavior.</p>
        </article>
    </main>

</body>
</html>
```

**style.css**

```css
* {
    box-sizing: border-box;
}

body {
    margin: 0;
    padding: 20px;
    font-family: Arial, sans-serif;
    background-color: #f1f5f9;
}

.navbar {
    display: flex;
    align-items: center;
    justify-content: space-between;
    flex-wrap: wrap;
    gap: 20px;
    padding: 20px;
    background-color: white;
}

.navbar ul {
    display: flex;
    flex-wrap: wrap;
    gap: 20px;
    margin: 0;
    padding: 0;
    list-style: none;
}

.navbar a {
    text-decoration: none;
    color: #333;
}

.cards {
    display: flex;
    flex-wrap: wrap;
    gap: 20px;
    margin-top: 30px;
}

.card {
    flex: 1 1 200px;
    padding: 30px;
    background-color: white;
    border-radius: 10px;
}

@media (max-width: 600px) {
    .navbar {
        align-items: flex-start;
        flex-direction: column;
    }
}
```

### Flexbox properties

Container properties:

| Property | Meaning |
|---|---|
| display | Activates Flexbox |
| flex-direction | Row or column |
| justify-content | Main-axis alignment |
| align-items | Cross-axis alignment |
| align-content | Aligns multiple flex lines |
| flex-wrap | Allows wrapping |
| gap | Space between items |

Item properties:

| Property | Meaning |
|---|---|
| flex-grow | Ability to grow |
| flex-shrink | Ability to shrink |
| flex-basis | Initial main size |
| flex | Shorthand for grow, shrink, and basis |
| align-self | Individual cross-axis alignment |
| order | Visual ordering |

# 15. CSS Grid

CSS Grid is a two-dimensional layout system. It controls rows and columns.

### Complete Grid example

**index.html**

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>CSS Grid</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

    <main class="grid-container">
        <article class="item">Item 1</article>
        <article class="item">Item 2</article>
        <article class="item">Item 3</article>
        <article class="item">Item 4</article>
        <article class="item">Item 5</article>
        <article class="item">Item 6</article>
    </main>

</body>
</html>
```

**style.css**

```css
* {
    box-sizing: border-box;
}

body {
    margin: 0;
    padding: 30px;
    font-family: Arial, sans-serif;
    background-color: #f8fafc;
}

.grid-container {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 20px;
}

.item {
    display: grid;
    place-items: center;
    min-height: 150px;
    color: white;
    background-color: #2563eb;
    border-radius: 10px;
}

@media (max-width: 768px) {
    .grid-container {
        grid-template-columns: repeat(2, 1fr);
    }
}

@media (max-width: 480px) {
    .grid-container {
        grid-template-columns: 1fr;
    }
}
```

### Important Grid properties

```css
.container {
    display: grid;

    grid-template-columns: 1fr 2fr 1fr;
    grid-template-rows: auto 1fr;

    gap: 20px;
    justify-items: stretch;
    align-items: stretch;
}
```

Common features:

- `grid-template-columns`
- `grid-template-rows`
- `grid-column`
- `grid-row`
- `grid-template-areas`
- `grid-auto-flow`
- `grid-auto-rows`
- `grid-auto-columns`
- `gap`
- `repeat()`
- `minmax()`
- `fr`

### Responsive Grid

```css
.grid-container {
    display: grid;
    grid-template-columns: repeat(
        auto-fit,
        minmax(min(100%, 250px), 1fr)
    );
    gap: 20px;
}
```

This automatically adjusts the number of columns based on available width.

# 16. Responsive Web Design

Responsive design allows a website to work across different screen sizes.

### Mobile-first example

**index.html**

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Responsive Website</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

    <main class="container">
        <article class="card">
            <h2>Card One</h2>
            <p>Responsive content.</p>
        </article>

        <article class="card">
            <h2>Card Two</h2>
            <p>Responsive content.</p>
        </article>

        <article class="card">
            <h2>Card Three</h2>
            <p>Responsive content.</p>
        </article>
    </main>

</body>
</html>
```

**style.css**

```css
* {
    box-sizing: border-box;
}

body {
    margin: 0;
    padding: 20px;
    font-family: Arial, sans-serif;
}

.container {
    display: grid;
    grid-template-columns: 1fr;
    gap: 20px;
}

.card {
    padding: 30px;
    background-color: #e2e8f0;
    border-radius: 10px;
}

/* Tablet */
@media (min-width: 600px) {
    .container {
        grid-template-columns: repeat(2, 1fr);
    }
}

/* Desktop */
@media (min-width: 1024px) {
    .container {
        grid-template-columns: repeat(3, 1fr);
    }
}
```

### Media query syntax

```css
@media (max-width: 768px) {
    body {
        background-color: lightblue;
    }
}

@media (min-width: 1024px) {
    body {
        background-color: white;
    }
}
```

Other useful media features include:

```css
@media (orientation: landscape) {
    /* Landscape styles */
}

@media (prefers-reduced-motion: reduce) {
    /* Reduced-motion styles */
}
```

Choose breakpoints based on when your content needs to change, not only based on specific device models.

# 17. Container Queries

Container queries allow components to respond to the size of their parent container rather than the entire viewport.

```html
<div class="dashboard">
    <article class="profile-card">
        <h2>John Smith</h2>
        <p>Frontend Developer</p>
    </article>
</div>
```

```css
.dashboard {
    container-type: inline-size;
    container-name: dashboard;
    width: 100%;
}

.profile-card {
    display: grid;
    gap: 10px;
    padding: 20px;
    background-color: #eff6ff;
}

@container dashboard (min-width: 500px) {
    .profile-card {
        grid-template-columns: 1fr 2fr;
    }
}
```

Use container queries to create reusable components that adapt to different layouts.

# 18. Forms and Focus States

CSS can improve form readability and user experience.

**index.html**

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Contact Form</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

    <main class="form-card">
        <h1>Contact Us</h1>

        <form action="#" method="get">

            <label for="name">Name</label>
            <input id="name" name="name" type="text" required>

            <label for="email">Email</label>
            <input id="email" name="email" type="email" required>

            <label for="message">Message</label>
            <textarea id="message" name="message" rows="5" required></textarea>

            <button type="submit">Submit</button>

        </form>
    </main>

</body>
</html>
```

**style.css**

```css
body {
    margin: 0;
    min-height: 100vh;
    display: grid;
    place-items: center;
    padding: 20px;
    font-family: Arial, sans-serif;
    background-color: #f1f5f9;
}

.form-card {
    width: min(100%, 450px);
    padding: 30px;
    background-color: white;
    border-radius: 12px;
}

form {
    display: grid;
    gap: 12px;
}

input,
textarea {
    width: 100%;
    padding: 12px;
    font: inherit;
    border: 1px solid #94a3b8;
    border-radius: 6px;
}

input:focus-visible,
textarea:focus-visible,
button:focus-visible {
    outline: 3px solid #60a5fa;
    outline-offset: 2px;
}

button {
    padding: 12px;
    color: white;
    font: inherit;
    background-color: #2563eb;
    border: none;
    border-radius: 6px;
    cursor: pointer;
}
```

HTML provides built-in form validation, but real applications must also validate and process submitted data securely on the server.

# 19. Transitions and Transforms

Transitions create smooth changes between property values.

```html
<button class="button" type="button">
    Hover Me
</button>
```

```css
.button {
    padding: 15px 25px;
    color: white;
    background-color: #2563eb;
    border: none;
    border-radius: 8px;
    cursor: pointer;

    transition:
        background-color 200ms ease,
        transform 200ms ease;
}

.button:hover {
    background-color: #1d4ed8;
    transform: translateY(-3px);
}

.button:active {
    transform: translateY(0);
}
```

### Transform functions

```css
.rotate {
    transform: rotate(45deg);
}

.scale {
    transform: scale(1.2);
}

.move {
    transform: translateX(50px);
}

.skew {
    transform: skew(10deg);
}
```

Common properties:

- `transition-property`
- `transition-duration`
- `transition-delay`
- `transition-timing-function`
- `transform`

# 20. CSS Animations

Animations allow elements to change styles through multiple keyframe stages.

```html
<div class="loading-circle"></div>
```

```css
.loading-circle {
    width: 50px;
    height: 50px;
    background-color: blue;
    border-radius: 50%;

    animation: pulse 1s infinite alternate;
}

@keyframes pulse {
    from {
        opacity: 0.3;
        transform: scale(0.7);
    }

    to {
        opacity: 1;
        transform: scale(1.2);
    }
}

@media (prefers-reduced-motion: reduce) {
    .loading-circle {
        animation: none;
    }
}
```

### Animation properties

| Property | Meaning |
|---|---|
| animation-name | Keyframes name |
| animation-duration | Animation duration |
| animation-delay | Start delay |
| animation-iteration-count | Repetition count |
| animation-direction | Playback direction |
| animation-fill-mode | Behavior before and after |
| animation-timing-function | Animation speed pattern |

Use animations carefully and respect reduced-motion preferences.

# 21. CSS Custom Properties

CSS custom properties are reusable values, often called CSS variables.

```css
:root {
    --primary-color: #2563eb;
    --secondary-color: #64748b;
    --background-color: #f8fafc;
    --border-radius: 10px;
    --spacing: 20px;
}

.card {
    padding: var(--spacing);
    background-color: white;
    border-radius: var(--border-radius);
}

.button {
    color: white;
    background-color: var(--primary-color);
}
```

### Theme example

```css
:root {
    --text-color: #0f172a;
    --surface-color: #ffffff;
}

[data-theme="dark"] {
    --text-color: #ffffff;
    --surface-color: #0f172a;
}

body {
    color: var(--text-color);
    background-color: var(--surface-color);
}
```

Custom properties improve consistency and make theme changes easier.

# 22. Useful CSS Functions

### calc()

Performs calculations.

```css
.container {
    width: calc(100% - 40px);
}
```

### min()

Uses the smallest provided value.

```css
.container {
    width: min(90%, 1200px);
}
```

### max()

Uses the largest provided value.

```css
.container {
    width: max(80%, 500px);
}
```

### clamp()

Controls a value with minimum, preferred, and maximum values.

```css
h1 {
    font-size: clamp(24px, 5vw, 60px);
}
```

### minmax()

Defines a minimum and maximum Grid track size.

```css
.grid {
    display: grid;
    grid-template-columns: repeat(3, minmax(200px, 1fr));
}
```

# 23. Advanced Selectors

### :is()

Groups selectors.

```css
:is(header, main, footer) h2 {
    color: blue;
}
```

### :where()

Groups selectors with zero specificity from its arguments.

```css
:where(article, section) p {
    line-height: 1.7;
}
```

### :not()

Selects elements that do not match a selector.

```css
button:not([disabled]) {
    cursor: pointer;
}
```

### :has()

Selects an element based on matching related elements.

```css
.card:has(img) {
    padding-top: 0;
}
```

### :nth-child()

Selects elements based on their position.

```css
li:nth-child(2) {
    color: red;
}

li:nth-child(odd) {
    background-color: #eee;
}
```

Check browser support when using newer selectors in projects that require older browsers.

# 24. Cascade Layers and Feature Queries

### Cascade layers

Use `@layer` to organize CSS into ordered groups.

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
        font-family: Arial, sans-serif;
    }
}

@layer components {
    .button {
        padding: 12px 20px;
        border-radius: 8px;
    }
}

@layer utilities {
    .text-center {
        text-align: center;
    }
}
```

For normal declarations, later named layers have higher priority than earlier named layers. Unlayered normal author declarations take priority over layered normal author declarations.

### @supports

Feature queries apply CSS when a browser supports a feature.

```css
.card {
    padding: 20px;
}

@supports (backdrop-filter: blur(10px)) {
    .glass-card {
        background-color: rgb(255 255 255 / 70%);
        backdrop-filter: blur(10px);
    }
}
```

# 25. CSS Nesting

Modern CSS supports nesting related rules inside a parent rule.

```css
.card {
    padding: 20px;
    border: 1px solid #ddd;

    & h2 {
        color: blue;
    }

    &:hover {
        border-color: green;
    }

    & .card-link {
        font-weight: bold;
    }
}
```

Nesting helps keep related styles together. Avoid excessive nesting and check browser compatibility when supporting older browsers.

# 26. BEM and CSS Architecture

BEM stands for:

- Block.
- Element.
- Modifier.

It is a naming convention used to organize CSS.

Example HTML:

```html
<article class="card card--featured">
    <h2 class="card__title">
        My Product
    </h2>

    <p class="card__description">
        Product description.
    </p>

    <a class="card__link" href="#product">
        Learn More
    </a>
</article>
```

Example CSS:

```css
.card {
    padding: 20px;
    background-color: white;
    border: 1px solid #ddd;
    border-radius: 10px;
}

.card__title {
    color: #2563eb;
}

.card__description {
    color: #64748b;
}

.card__link {
    color: blue;
}

.card--featured {
    border-color: blue;
}
```

### Naming structure

| Type | Example |
|---|---|
| Block | `.card` |
| Element | `.card__title` |
| Modifier | `.card--featured` |

### Suggested folder structure

```text
my-project/
│
├── index.html
│
├── css/
│   ├── reset.css
│   ├── variables.css
│   ├── base.css
│   ├── layout.css
│   └── components.css
│
└── images/
```

Use a structure that fits your project's actual size. A single organized stylesheet is often enough for a small application.

# 27. CSS Accessibility

Accessibility helps people use your website with different devices, input methods, and visual preferences.

Important rules:

1. Keep text readable.
2. Maintain sufficient text contrast.
3. Keep visible keyboard focus indicators.
4. Do not use color as the only way to communicate information.
5. Respect reduced-motion preferences.
6. Support browser zoom and text resizing.
7. Keep visual order consistent with document reading order.

### Keyboard focus

```css
:focus-visible {
    outline: 3px solid #2563eb;
    outline-offset: 3px;
}
```

### Reduced motion

```css
@media (prefers-reduced-motion: reduce) {
    *,
    *::before,
    *::after {
        animation-duration: 0.01ms !important;
        animation-iteration-count: 1 !important;
        transition-duration: 0.01ms !important;
    }
}
```

CSS alone cannot make inaccessible HTML fully accessible. Semantic HTML and correct labels are also important.

# 28. CSS Performance and Best Practices

Professional CSS should be readable, maintainable, and efficient.

Best practices:

- Prefer external stylesheets.
- Avoid unnecessary `!important`.
- Avoid excessive selector specificity.
- Use Flexbox and Grid for layouts.
- Reuse custom properties.
- Avoid unnecessary animations.
- Optimize image and font files.
- Remove unused CSS carefully.
- Test on multiple screen sizes.
- Check browser compatibility.
- Use consistent class naming.
- Keep your CSS organized.

Prefer animating `transform` and `opacity` for many common animations because they often avoid expensive layout recalculations.

# 29. Debugging CSS

When CSS does not work, investigate the following:

1. Is the CSS file connected correctly?
2. Is the selector correct?
3. Is the syntax valid?
4. Is another rule overriding the property?
5. Is the parent element affecting the layout?
6. Is an active media query changing the styles?
7. Are image and font paths correct?

### Temporary debugging example

```css
* {
    outline: 1px solid red;
}
```

Use this temporarily to see element boundaries. Remove it after debugging.

### Browser Developer Tools

Use Chrome DevTools or another browser's Developer Tools to:

- Inspect HTML elements.
- View applied CSS rules.
- See computed styles.
- Check the box model.
- Test different declarations.
- Inspect responsive layouts.
- Find layout and overflow problems.

# 30. Complete Responsive Project

Build a complete responsive portfolio website using the concepts in this course.

### Project folder

```text
css-portfolio/
│
├── index.html
└── style.css
```

## 30.1 HTML

**index.html**

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <meta
        name="description"
        content="A responsive personal portfolio built with HTML and CSS."
    >

    <title>My Portfolio</title>

    <link rel="stylesheet" href="style.css">
</head>
<body>

    <header class="header">
        <a href="#home" class="logo">MyPortfolio</a>

        <nav class="navbar" aria-label="Main navigation">
            <a href="#home">Home</a>
            <a href="#about">About</a>
            <a href="#projects">Projects</a>
            <a href="#contact">Contact</a>
        </nav>
    </header>

    <main>

        <section class="hero" id="home">

            <div class="hero-content">
                <p class="subtitle">Frontend Developer</p>

                <h1>
                    Hello, I'm a Web Developer
                </h1>

                <p>
                    I create responsive and user-friendly websites
                    using modern web technologies.
                </p>

                <a href="#projects" class="button">
                    View Projects
                </a>
            </div>

            <div class="hero-image" aria-hidden="true">
                <span>DEV</span>
            </div>

        </section>

        <section class="section" id="about">
            <h2>About Me</h2>

            <p>
                I enjoy learning web development and building
                useful digital products.
            </p>
        </section>

        <section class="section" id="projects">

            <h2>My Projects</h2>

            <div class="project-container">

                <article class="project-card">
                    <h3>POS System</h3>
                    <p>
                        A point of sale management application.
                    </p>
                </article>

                <article class="project-card">
                    <h3>Student Management</h3>
                    <p>
                        A system for managing student information.
                    </p>
                </article>

                <article class="project-card">
                    <h3>E-commerce</h3>
                    <p>
                        An online shopping website.
                    </p>
                </article>

            </div>

        </section>

        <section class="section contact" id="contact">

            <h2>Contact Me</h2>

            <p>
                Interested in working together?
            </p>

            <a href="mailto:hello@example.com" class="button">
                Send Email
            </a>

        </section>

    </main>

    <footer class="footer">
        <p>Copyright 2026 MyPortfolio. All rights reserved.</p>
    </footer>

</body>
</html>
```

## 30.2 CSS

**style.css**

```css
/* =========================
   1. CSS Variables
========================= */

:root {
    --primary: #2563eb;
    --primary-dark: #1d4ed8;
    --background: #f8fafc;
    --surface: #ffffff;
    --text: #0f172a;
    --muted: #64748b;
    --radius: 12px;
    --container: 1200px;
}

/* =========================
   2. Reset
========================= */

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
    font-family: Arial, sans-serif;
    color: var(--text);
    background-color: var(--background);
    line-height: 1.6;
}

a {
    color: var(--primary);
}

:focus-visible {
    outline: 3px solid var(--primary);
    outline-offset: 4px;
}

/* =========================
   3. Header
========================= */

.header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    flex-wrap: wrap;
    gap: 20px;

    max-width: var(--container);
    margin: auto;
    padding: 20px;
}

.logo {
    color: var(--text);
    font-size: 24px;
    font-weight: bold;
    text-decoration: none;
}

.navbar {
    display: flex;
    flex-wrap: wrap;
    gap: 20px;
}

.navbar a {
    color: var(--text);
    font-weight: bold;
    text-decoration: none;
}

.navbar a:hover {
    color: var(--primary);
}

/* =========================
   4. Hero
========================= */

.hero {
    display: grid;
    grid-template-columns: 1.2fr 0.8fr;
    align-items: center;
    gap: 40px;

    max-width: var(--container);
    min-height: 500px;
    margin: auto;
    padding: 30px 20px;
}

.hero-content h1 {
    font-size: clamp(32px, 5vw, 60px);
    line-height: 1.1;
}

.subtitle {
    color: var(--primary);
    font-weight: bold;
}

.hero-content p {
    color: var(--muted);
}

.hero-image {
    display: grid;
    place-items: center;
    min-height: 300px;
    color: #1e40af;
    font-size: 80px;
    font-weight: bold;
    background: linear-gradient(135deg, #dbeafe, #bfdbfe);
    border-radius: 20px;
}

/* =========================
   5. Buttons
========================= */

.button {
    display: inline-flex;
    padding: 12px 25px;
    color: white;
    font-weight: bold;
    text-decoration: none;
    background-color: var(--primary);
    border-radius: var(--radius);

    transition:
        background-color 200ms ease,
        transform 200ms ease;
}

.button:hover {
    color: white;
    background-color: var(--primary-dark);
    transform: translateY(-3px);
}

/* =========================
   6. Sections
========================= */

.section {
    max-width: var(--container);
    margin: auto;
    padding: 60px 20px;
}

.section h2 {
    font-size: 32px;
}

.section p {
    color: var(--muted);
}

/* =========================
   7. Project Grid
========================= */

.project-container {
    display: grid;
    grid-template-columns: repeat(3, minmax(0, 1fr));
    gap: 20px;
}

.project-card {
    padding: 25px;
    background-color: var(--surface);
    border: 1px solid #e2e8f0;
    border-radius: var(--radius);
    box-shadow: 0 5px 20px rgb(0 0 0 / 5%);
}

.project-card h3 {
    color: var(--primary);
}

/* =========================
   8. Contact
========================= */

.contact {
    padding: 40px 20px;
    background-color: #eff6ff;
    border-radius: var(--radius);
}

/* =========================
   9. Footer
========================= */

.footer {
    padding: 30px 20px;
    color: var(--muted);
    text-align: center;
}

/* =========================
   10. Tablet Responsive
========================= */

@media (max-width: 900px) {
    .hero {
        grid-template-columns: 1fr;
    }

    .project-container {
        grid-template-columns: repeat(2, 1fr);
    }
}

/* =========================
   11. Mobile Responsive
========================= */

@media (max-width: 600px) {
    .header {
        align-items: flex-start;
        flex-direction: column;
    }

    .navbar {
        gap: 12px;
    }

    .project-container {
        grid-template-columns: 1fr;
    }

    .hero {
        min-height: auto;
    }
}

/* =========================
   12. Reduced Motion
========================= */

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

1. Create a folder called `css-portfolio`.
2. Create `index.html`.
3. Create `style.css`.
4. Copy the HTML code into `index.html`.
5. Copy the CSS code into `style.css`.
6. Open `index.html` in your browser.
7. Resize the browser to test different screen sizes.

Replace the example content and email address with your own information.

# 31. Practice Exercises

Practice is necessary to become a professional CSS developer.

### Beginner Exercises

- Change background colors.
- Change font sizes and font families.
- Create a simple profile card.
- Practice padding and margin.
- Create buttons.
- Practice classes and IDs.

### Intermediate Exercises

- Build a responsive navigation bar.
- Create a three-column layout.
- Build a login form.
- Create a Flexbox card layout.
- Create a Grid image gallery.
- Practice media queries.

### Advanced Exercises

- Build an admin dashboard.
- Create a responsive portfolio.
- Create a dark and light theme using custom properties.
- Use container queries.
- Organize CSS with BEM.
- Create animations with reduced-motion support.
- Organize CSS using cascade layers.

### Mini Projects

1. Personal Portfolio Website.
2. Responsive Landing Page.
3. Admin Dashboard.
4. Login and Registration Page.
5. E-commerce Product Page.
6. Responsive Image Gallery.
7. Pricing Table.
8. Dashboard UI.

# 32. CSS Cheat Sheet

| Task | CSS |
|---|---|
| Text color | `color: red;` |
| Background | `background-color: white;` |
| Text size | `font-size: 20px;` |
| Bold text | `font-weight: bold;` |
| Center text | `text-align: center;` |
| Inner spacing | `padding: 20px;` |
| Outer spacing | `margin: 20px;` |
| Rounded corners | `border-radius: 10px;` |
| Shadow | `box-shadow: 0 5px 10px #ccc;` |
| Flexbox | `display: flex;` |
| Grid | `display: grid;` |
| Grid center | `place-items: center;` |
| Space between | `justify-content: space-between;` |
| Responsive CSS | `@media (max-width: 768px) { ... }` |
| Hover | `:hover` |
| Focus | `:focus-visible` |
| Position | `position: relative;` |
| Hide overflow | `overflow: hidden;` |
| Animation | `animation: pulse 1s infinite;` |
| Transition | `transition: all 0.3s ease;` |
| CSS variable | `--primary: blue;` |
| Use variable | `var(--primary)` |

# 33. Recommended Learning Order

Follow this sequence to learn CSS effectively:

1. CSS syntax and basic selectors.
2. Colors and CSS units.
3. Box model.
4. Display and visibility.
5. Typography.
6. Backgrounds, borders, and shadows.
7. Pseudo-classes and pseudo-elements.
8. Positioning and z-index.
9. Flexbox.
10. CSS Grid.
11. Responsive design.
12. Forms and accessibility.
13. Transitions and transforms.
14. CSS animations.
15. CSS custom properties.
16. Advanced selectors.
17. Container queries.
18. Cascade layers and CSS nesting.
19. BEM and CSS architecture.
20. Debugging and performance.
21. Complete real-world projects.

---

# Official CSS Documentation

Use these trusted resources for further study:

- [MDN CSS Documentation](https://developer.mozilla.org/en-US/docs/Web/CSS)
- [MDN CSS Guides](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides)
- [MDN CSS Reference](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference)
- [web.dev Learn CSS](https://web.dev/learn/css/)
- [W3C CSS](https://www.w3.org/Style/CSS/)

---

**Final Advice**

Do not just memorize CSS properties. Practice writing CSS every day, build real projects, inspect your pages with Developer Tools, and test your layouts on different screen sizes.

The goal is to understand how the browser calculates layout, applies the cascade, and renders your designs.
