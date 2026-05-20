# JavaScript Cheat Sheet — Practical Exam

> Vanilla JS, DOM-focused. Plug into HTML via `<script src="app.js"></script>` before `</body>`.

## Basics

```javascript
// variables
let x = 5;           // can be reassigned
const PI = 3.14;     // constant
var old = 1;         // avoid, but you might see it

// types: number, string, boolean, null, undefined, object, array
let n = 42;
let s = "hello";
let b = true;
let arr = [1, 2, 3];
let obj = { name: "Anna", age: 17 };

// output (for debugging — opens in F12 console)
console.log("hello", x, obj);
```

### Template strings
```javascript
let name = "Anna";
let msg = `Hello ${name}, you are ${2025 - 2008} years old.`;
```

---

## Conditionals & loops

```javascript
if (x > 0) { ... }
else if (x === 0) { ... }       // === checks type too, prefer over ==
else { ... }

// ternary
let label = (age >= 18) ? "adult" : "minor";

// for
for (let i = 0; i < 10; i++) { ... }

// for...of (values)
for (const item of arr) { ... }

// for...in (keys of object)
for (const key in obj) { console.log(key, obj[key]); }

// while
while (x < 10) { x++; }
```

---

## Functions

```javascript
function add(a, b) {
    return a + b;
}

// arrow function
const add2 = (a, b) => a + b;

// default param
function greet(name = "stranger") {
    return `Hi ${name}`;
}
```

---

## Arrays

```javascript
let arr = [1, 2, 3];
arr.length              // 3
arr.push(4);            // add to end → [1,2,3,4]
arr.pop();              // remove last
arr.unshift(0);         // add to start
arr.shift();            // remove first
arr.indexOf(2);         // 1
arr.includes(2);        // true
arr.join(", ");         // "1, 2, 3"
arr.reverse();
arr.sort();
arr.sort((a, b) => a - b);    // numeric sort

// functional
arr.forEach(x => console.log(x));
arr.map(x => x * 2);          // [2,4,6]
arr.filter(x => x > 1);       // [2,3]
arr.reduce((sum, x) => sum + x, 0);   // 6
arr.find(x => x > 1);         // 2 (first match)
```

---

## Objects

```javascript
let p = { name: "Anna", age: 17 };
p.name              // "Anna"
p["name"]           // same thing
p.city = "Pécs";    // add property
delete p.city;

Object.keys(p);     // ["name", "age"]
Object.values(p);   // ["Anna", 17]
```

---

## DOM — selecting elements ⭐

```javascript
document.getElementById("myId");
document.querySelector("#myId");      // CSS selector, single
document.querySelector(".myClass");
document.querySelector("button");
document.querySelectorAll(".item");   // NodeList, iterate with forEach
```

---

## DOM — reading & changing content

```javascript
let el = document.getElementById("title");

// read/write text
el.textContent = "New title";         // plain text, safe
el.innerHTML = "<b>Bold</b>";         // parses HTML

// attributes
el.getAttribute("href");
el.setAttribute("href", "page.html");
el.id = "newId";
el.className = "highlight";
el.classList.add("active");
el.classList.remove("hidden");
el.classList.toggle("open");

// inline style
el.style.color = "red";
el.style.backgroundColor = "yellow";   // camelCase
el.style.display = "none";             // hide
el.style.display = "block";            // show
```

---

## Form inputs

```html
<input type="text" id="nameInput">
<input type="number" id="ageInput">
<input type="checkbox" id="agreeChk">
<select id="citySel">...</select>
<textarea id="msgArea"></textarea>
```

```javascript
let name = document.getElementById("nameInput").value;
let age = parseInt(document.getElementById("ageInput").value);
let agreed = document.getElementById("agreeChk").checked;
let city = document.getElementById("citySel").value;
let msg = document.getElementById("msgArea").value;

// clear input
document.getElementById("nameInput").value = "";

// focus
document.getElementById("nameInput").focus();
```

### Radio buttons
```javascript
let selected = document.querySelector('input[name="gender"]:checked');
let value = selected ? selected.value : null;
```

---

## Events ⭐

```javascript
// click
document.getElementById("btn").addEventListener("click", function() {
    console.log("clicked");
});

// shorter with arrow
document.getElementById("btn").addEventListener("click", () => {
    alert("Hi");
});

// input changes
document.getElementById("nameInput").addEventListener("input", (e) => {
    console.log(e.target.value);
});

// form submit
document.getElementById("myForm").addEventListener("submit", (e) => {
    e.preventDefault();    // stop page reload!
    // ... handle data
});

// run code after page loads
document.addEventListener("DOMContentLoaded", () => {
    // safe to access DOM here
});

// or just put <script> at the end of <body>
```

---

## Creating elements

```javascript
let li = document.createElement("li");
li.textContent = "New item";
li.classList.add("item");
document.getElementById("list").appendChild(li);

// remove
li.remove();

// clear all children
let list = document.getElementById("list");
list.innerHTML = "";
```

### Build a table from data
```javascript
const students = [
    { name: "Anna", grade: 5 },
    { name: "Béla", grade: 4 }
];

const tbody = document.querySelector("#myTable tbody");
tbody.innerHTML = "";
students.forEach(s => {
    const tr = document.createElement("tr");
    tr.innerHTML = `<td>${s.name}</td><td>${s.grade}</td>`;
    tbody.appendChild(tr);
});
```

---

## Common exam patterns

### Button changes text
```html
<p id="msg">Hello</p>
<button id="btn">Change</button>
<script>
document.getElementById("btn").addEventListener("click", () => {
    document.getElementById("msg").textContent = "Changed!";
});
</script>
```

### Live character counter
```javascript
const inp = document.getElementById("txt");
const cnt = document.getElementById("count");
inp.addEventListener("input", () => {
    cnt.textContent = inp.value.length;
});
```

### Form validation
```javascript
document.getElementById("myForm").addEventListener("submit", (e) => {
    e.preventDefault();
    const name = document.getElementById("name").value.trim();
    const age = parseInt(document.getElementById("age").value);

    if (name === "") {
        alert("Name required");
        return;
    }
    if (isNaN(age) || age < 0) {
        alert("Invalid age");
        return;
    }
    // OK — process
    console.log({ name, age });
});
```

### Calculator
```javascript
function calc() {
    const a = parseFloat(document.getElementById("a").value);
    const b = parseFloat(document.getElementById("b").value);
    const op = document.getElementById("op").value;
    let result;
    switch (op) {
        case "+": result = a + b; break;
        case "-": result = a - b; break;
        case "*": result = a * b; break;
        case "/": result = b !== 0 ? a / b : "Cannot divide by 0"; break;
    }
    document.getElementById("result").textContent = result;
}
```

### Toggle visibility
```javascript
document.getElementById("toggleBtn").addEventListener("click", () => {
    const box = document.getElementById("box");
    box.classList.toggle("hidden");
    // CSS: .hidden { display: none; }
});
```

### Filter a list as you type
```javascript
const search = document.getElementById("search");
const items = document.querySelectorAll(".item");
search.addEventListener("input", () => {
    const q = search.value.toLowerCase();
    items.forEach(it => {
        it.style.display = it.textContent.toLowerCase().includes(q) ? "" : "none";
    });
});
```

---

## Math & strings

```javascript
Math.floor(3.7)         // 3
Math.ceil(3.2)          // 4
Math.round(3.5)         // 4
Math.abs(-5)            // 5
Math.max(1, 5, 3)       // 5
Math.min(1, 5, 3)       // 1
Math.random()           // 0..1
Math.floor(Math.random() * 10)   // 0..9

"hello".length              // 5
"hello".toUpperCase()
"hello".includes("ell")     // true
"  x  ".trim()              // "x"
"a,b,c".split(",")          // ["a","b","c"]
[1,2,3].join("-")           // "1-2-3"

// to/from number
parseInt("42")           // 42
parseFloat("3.14")       // 3.14
Number("42")             // 42
(42).toString()          // "42"
(3.14159).toFixed(2)     // "3.14"
```

---

## Quick reference

| Task | Code |
|---|---|
| Get element | `document.getElementById("id")` |
| Get by selector | `document.querySelector(".cls")` |
| Set text | `el.textContent = "..."` |
| Set HTML | `el.innerHTML = "..."` |
| Input value | `el.value` |
| Checkbox state | `el.checked` |
| Click event | `el.addEventListener("click", fn)` |
| Add class | `el.classList.add("x")` |
| Hide | `el.style.display = "none"` |
| Prevent reload | `e.preventDefault()` |
| Parse number | `parseInt(s)` / `parseFloat(s)` |
| Loop array | `arr.forEach(x => ...)` |
| Filter | `arr.filter(x => cond)` |
| Map | `arr.map(x => ...)` |
