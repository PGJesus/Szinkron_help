# HTML + CSS Cheat Sheet — Practical Exam

## HTML — page skeleton

```html
<!DOCTYPE html>
<html lang="hu">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Page title</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <!-- content -->
    <script src="app.js"></script>
</body>
</html>
```

---

## HTML — common tags

```html
<!-- text -->
<h1>Heading 1</h1> ... <h6>Heading 6</h6>
<p>Paragraph</p>
<strong>bold</strong> <em>italic</em> <u>underline</u>
<br>      <!-- line break -->
<hr>      <!-- horizontal rule -->
<span>inline</span>
<div>block container</div>

<!-- links & images -->
<a href="https://example.com" target="_blank">link</a>
<a href="page2.html">internal link</a>
<a href="#section1">anchor link</a>
<img src="img.jpg" alt="description" width="200">

<!-- lists -->
<ul>
    <li>Unordered item</li>
</ul>
<ol>
    <li>Ordered item</li>
</ol>

<!-- semantic structure -->
<header>...</header>
<nav>...</nav>
<main>...</main>
<section>...</section>
<article>...</article>
<aside>...</aside>
<footer>...</footer>
```

---

## HTML — tables

```html
<table>
    <thead>
        <tr>
            <th>Name</th>
            <th>Age</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Anna</td>
            <td>17</td>
        </tr>
        <tr>
            <td>Béla</td>
            <td>18</td>
        </tr>
    </tbody>
</table>

<!-- merging cells -->
<td colspan="2">Spans 2 columns</td>
<td rowspan="3">Spans 3 rows</td>
```

---

## HTML — forms ⭐

```html
<form id="myForm" action="/submit" method="post">

    <label for="name">Name:</label>
    <input type="text" id="name" name="name" required>

    <label for="age">Age:</label>
    <input type="number" id="age" name="age" min="0" max="120">

    <label for="email">Email:</label>
    <input type="email" id="email" name="email">

    <label for="pwd">Password:</label>
    <input type="password" id="pwd" name="pwd">

    <label for="dob">Birth date:</label>
    <input type="date" id="dob" name="dob">

    <label>
        <input type="checkbox" name="agree"> I agree
    </label>

    <p>Gender:</p>
    <label><input type="radio" name="gender" value="m"> Male</label>
    <label><input type="radio" name="gender" value="f"> Female</label>

    <label for="city">City:</label>
    <select id="city" name="city">
        <option value="bp">Budapest</option>
        <option value="pcs">Pécs</option>
        <option value="db">Debrecen</option>
    </select>

    <label for="msg">Message:</label>
    <textarea id="msg" name="msg" rows="4" cols="40"></textarea>

    <button type="submit">Send</button>
    <button type="reset">Clear</button>
</form>
```

### Common input types
`text`, `number`, `email`, `password`, `date`, `time`, `tel`, `url`, `color`, `range`, `file`, `hidden`, `checkbox`, `radio`, `submit`, `button`

### Useful attributes
`required` `placeholder="..."` `min="0"` `max="100"` `minlength="3"` `maxlength="20"` `pattern="[0-9]+"` `readonly` `disabled` `autofocus`

---

## CSS — how to apply

```html
<!-- external (preferred) -->
<link rel="stylesheet" href="style.css">

<!-- internal -->
<style>
    p { color: red; }
</style>

<!-- inline (avoid except for quick fixes) -->
<p style="color: red;">x</p>
```

---

## CSS — selectors

```css
* { ... }              /* all */
p { ... }              /* tag */
.btn { ... }           /* class */
#main { ... }          /* id */
p, h1 { ... }          /* multiple */
div p { ... }          /* descendant */
div > p { ... }        /* direct child */
div + p { ... }        /* next sibling */
a:hover { ... }        /* pseudo-class */
a:visited { ... }
input:focus { ... }
li:first-child { ... }
li:last-child { ... }
li:nth-child(2) { ... }
li:nth-child(odd) { ... }
input[type="text"] { ... }   /* attribute */
p::first-letter { ... }      /* pseudo-element */
```

---

## CSS — text & color

```css
p {
    color: #333;                 /* text color */
    color: rgb(50, 50, 50);
    color: rgba(0, 0, 0, 0.5);   /* alpha */

    font-family: Arial, sans-serif;
    font-size: 16px;             /* px, em, rem, % */
    font-weight: bold;           /* normal, bold, 100-900 */
    font-style: italic;
    text-decoration: underline;  /* none, line-through */
    text-align: center;          /* left, right, justify */
    line-height: 1.5;
    letter-spacing: 1px;
    text-transform: uppercase;
}
```

### Common colors
```css
red, blue, green, yellow, orange, purple, pink,
black, white, gray, lightgray, darkgray, navy, teal,
transparent
```

---

## CSS — box model ⭐

```
┌──────────────────────────────┐
│         margin               │  outside the border
│   ┌──────────────────────┐   │
│   │      border          │   │
│   │   ┌──────────────┐   │   │
│   │   │   padding    │   │   │  inside the border
│   │   │  ┌────────┐  │   │   │
│   │   │  │content │  │   │   │
│   │   │  └────────┘  │   │   │
│   │   └──────────────┘   │   │
│   └──────────────────────┘   │
└──────────────────────────────┘
```

```css
div {
    width: 200px;
    height: 100px;

    padding: 10px;                    /* all sides */
    padding: 10px 20px;               /* vert horiz */
    padding: 10px 20px 30px 40px;     /* top right bottom left */
    padding-top: 10px;

    margin: 20px;
    margin: 0 auto;                   /* center horizontally */

    border: 2px solid #333;
    border-radius: 8px;               /* rounded corners */
    border-radius: 50%;               /* circle */
    border-top: 1px dashed red;

    box-sizing: border-box;           /* width includes padding+border */
}
```

---

## CSS — backgrounds

```css
body {
    background-color: #f0f0f0;
    background-image: url("bg.jpg");
    background-size: cover;          /* contain, 100% 100% */
    background-position: center;
    background-repeat: no-repeat;

    /* shorthand */
    background: #f0f0f0 url("bg.jpg") no-repeat center/cover;
}
```

---

## CSS — display & positioning

```css
.box {
    display: block;        /* default for div, p, h1 */
    display: inline;       /* default for span, a, strong */
    display: inline-block; /* inline but accepts width/height */
    display: none;         /* hidden, takes no space */
    display: flex;         /* see below */
    display: grid;
}

.visible-but-invisible {
    visibility: hidden;    /* hidden but still takes space */
}

.positioned {
    position: static;      /* default */
    position: relative;    /* relative to original spot */
    position: absolute;    /* relative to nearest positioned ancestor */
    position: fixed;       /* relative to viewport */
    position: sticky;      /* sticks while scrolling */
    top: 10px;
    left: 20px;
    z-index: 10;           /* stack order */
}
```

---

## CSS — Flexbox ⭐ (best for layouts)

Parent:
```css
.container {
    display: flex;
    flex-direction: row;        /* row | column | row-reverse */
    justify-content: center;    /* main axis: flex-start | center | flex-end | space-between | space-around | space-evenly */
    align-items: center;        /* cross axis: stretch | center | flex-start | flex-end */
    flex-wrap: wrap;            /* nowrap | wrap */
    gap: 10px;                  /* spacing between items */
}
```

Children:
```css
.item {
    flex: 1;                    /* grow to fill space equally */
    flex-grow: 2;               /* grow twice as much */
    flex-basis: 200px;          /* base width */
    align-self: flex-end;       /* override align-items */
}
```

### Quick layouts

```css
/* Center anything */
.center {
    display: flex;
    justify-content: center;
    align-items: center;
    min-height: 100vh;
}

/* Navbar */
nav {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 1rem;
}

/* Card grid that wraps */
.cards {
    display: flex;
    flex-wrap: wrap;
    gap: 20px;
}
.card {
    flex: 1 1 250px;       /* grow shrink basis */
}
```

---

## CSS — common patterns

### Buttons
```css
button {
    background-color: #007bff;
    color: white;
    border: none;
    padding: 10px 20px;
    border-radius: 4px;
    cursor: pointer;
    font-size: 16px;
}
button:hover {
    background-color: #0056b3;
}
```

### Table styling
```css
table {
    border-collapse: collapse;
    width: 100%;
}
th, td {
    border: 1px solid #ccc;
    padding: 8px;
    text-align: left;
}
th {
    background-color: #f0f0f0;
}
tr:nth-child(even) {
    background-color: #f9f9f9;
}
tr:hover {
    background-color: #e0e0e0;
}
```

### Form styling
```css
input, select, textarea {
    width: 100%;
    padding: 8px;
    margin: 5px 0 15px 0;
    border: 1px solid #ccc;
    border-radius: 4px;
    box-sizing: border-box;
}
label {
    display: block;
    font-weight: bold;
}
```

### Hidden / shown utility
```css
.hidden { display: none; }
.invisible { visibility: hidden; }
```

---

## Units cheat

| Unit | Meaning |
|---|---|
| `px` | pixels (absolute) |
| `%` | percent of parent |
| `em` | relative to parent font size |
| `rem` | relative to root font size |
| `vw` / `vh` | 1% of viewport width/height |
| `auto` | browser decides |

---

## Quick reference

| Task | CSS |
|---|---|
| Center text | `text-align: center;` |
| Center block | `margin: 0 auto;` (with width) |
| Center anything | `display: flex; justify-content: center; align-items: center;` |
| Hide | `display: none;` |
| Rounded box | `border-radius: 8px;` |
| Circle | `border-radius: 50%;` |
| Remove default | `margin: 0; padding: 0;` |
| Full height | `min-height: 100vh;` |
| Box includes padding | `box-sizing: border-box;` |
| Shadow | `box-shadow: 0 2px 8px rgba(0,0,0,0.2);` |
