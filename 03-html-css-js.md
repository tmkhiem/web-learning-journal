# HTML, CSS, and JavaScript

## Introduction

Web pages are built using three core technologies, each serving a specific purpose:

- **HTML**: Structure and content (the skeleton)
- **CSS**: Style and layout (the appearance)
- **JavaScript**: Behavior and interactivity (the functionality)

Together, these form the foundation of modern web development.

## HTML - HyperText Markup Language

### What is HTML?

HTML is a **markup language** that defines the structure and content of web pages using **elements** and **tags**.

### Basic HTML Structure

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>My Web Page</title>
</head>
<body>
    <h1>Welcome to My Page</h1>
    <p>This is a paragraph of text.</p>
</body>
</html>
```

### Common HTML Elements

- **Headings**: `<h1>` to `<h6>` (h1 being the most important)
- **Paragraphs**: `<p>` for blocks of text
- **Links**: `<a href="url">Link text</a>`
- **Images**: `<img src="image.jpg" alt="Description">`
- **Lists**: `<ul>` (unordered), `<ol>` (ordered), `<li>` (list items)
- **Divisions**: `<div>` for grouping elements
- **Spans**: `<span>` for inline grouping

### Semantic HTML

Semantic elements clearly describe their meaning:

```html
<header>Site header</header>
<nav>Navigation menu</nav>
<main>
    <article>
        <h2>Article Title</h2>
        <p>Article content...</p>
    </article>
    <aside>Sidebar content</aside>
</main>
<footer>Site footer</footer>
```

Benefits:
- Better accessibility for screen readers
- Improved SEO (search engine optimization)
- More maintainable code

## CSS - Cascading Style Sheets

### What is CSS?

CSS controls the **visual presentation** of HTML elements, including colors, fonts, layouts, and responsive design.

### CSS Syntax

```css
selector {
    property: value;
    another-property: value;
}
```

### Ways to Add CSS

1. **Inline**: Directly in HTML elements
```html
<p style="color: blue;">Blue text</p>
```

2. **Internal**: In a `<style>` tag in the HTML `<head>`
```html
<style>
    p { color: blue; }
</style>
```

3. **External**: In a separate `.css` file (recommended)
```html
<link rel="stylesheet" href="styles.css">
```

### Common CSS Properties

```css
/* Text styling */
.text-example {
    color: #333;
    font-size: 16px;
    font-family: Arial, sans-serif;
    font-weight: bold;
    text-align: center;
}

/* Box model */
.box-example {
    width: 300px;
    height: 200px;
    padding: 20px;
    margin: 10px;
    border: 2px solid black;
    background-color: lightblue;
}

/* Layout */
.layout-example {
    display: flex;
    justify-content: center;
    align-items: center;
}
```

### CSS Selectors

```css
/* Element selector */
p { color: blue; }

/* Class selector */
.my-class { font-size: 18px; }

/* ID selector */
#my-id { background: yellow; }

/* Descendant selector */
div p { margin: 10px; }

/* Pseudo-classes */
a:hover { color: red; }
input:focus { border-color: blue; }
```

### Responsive Design

Using media queries for different screen sizes:

```css
/* Mobile first */
.container {
    width: 100%;
}

/* Tablet and up */
@media (min-width: 768px) {
    .container {
        width: 750px;
    }
}

/* Desktop and up */
@media (min-width: 1024px) {
    .container {
        width: 1000px;
    }
}
```

## JavaScript - Programming Language

### What is JavaScript?

JavaScript is a **programming language** that adds interactivity and dynamic behavior to web pages.

### Adding JavaScript

1. **Inline**: In HTML attributes (not recommended)
```html
<button onclick="alert('Clicked!')">Click me</button>
```

2. **Internal**: In a `<script>` tag
```html
<script>
    console.log('Hello, World!');
</script>
```

3. **External**: In a separate `.js` file (recommended)
```html
<script src="script.js"></script>
```

### Basic JavaScript Syntax

```javascript
// Variables
let name = 'John';
const age = 25;
var oldStyle = 'avoid using var';

// Functions
function greet(name) {
    return `Hello, ${name}!`;
}

// Arrow functions
const add = (a, b) => a + b;

// Conditionals
if (age >= 18) {
    console.log('Adult');
} else {
    console.log('Minor');
}

// Loops
for (let i = 0; i < 5; i++) {
    console.log(i);
}

// Arrays
const fruits = ['apple', 'banana', 'orange'];
fruits.forEach(fruit => console.log(fruit));

// Objects
const person = {
    name: 'John',
    age: 25,
    greet: function() {
        console.log(`Hi, I'm ${this.name}`);
    }
};
```

### DOM Manipulation

JavaScript can interact with HTML elements through the **Document Object Model (DOM)**:

```javascript
// Select elements
const element = document.getElementById('myId');
const elements = document.querySelectorAll('.myClass');

// Modify content
element.textContent = 'New text';
element.innerHTML = '<strong>Bold text</strong>';

// Modify styles
element.style.color = 'red';
element.style.fontSize = '20px';

// Add/remove classes
element.classList.add('active');
element.classList.remove('inactive');
element.classList.toggle('highlight');

// Event listeners
element.addEventListener('click', function() {
    alert('Element clicked!');
});
```

### Common Use Cases

```javascript
// Form validation
const form = document.querySelector('form');
form.addEventListener('submit', (e) => {
    e.preventDefault();
    const input = document.querySelector('input').value;
    if (input.length < 3) {
        alert('Input too short!');
    }
});

// Fetch data from API
fetch('https://api.example.com/data')
    .then(response => response.json())
    .then(data => console.log(data))
    .catch(error => console.error('Error:', error));

// Dynamic content
const button = document.querySelector('button');
button.addEventListener('click', () => {
    const newElement = document.createElement('p');
    newElement.textContent = 'Dynamically added!';
    document.body.appendChild(newElement);
});
```

## How They Work Together

HTML, CSS, and JavaScript complement each other:

```html
<!DOCTYPE html>
<html>
<head>
    <style>
        .highlight {
            background-color: yellow;
            padding: 10px;
        }
        .hidden {
            display: none;
        }
    </style>
</head>
<body>
    <h1 id="title">Hello World</h1>
    <button id="toggleBtn">Toggle Highlight</button>
    <button id="hideBtn">Hide Title</button>
    
    <script>
        const title = document.getElementById('title');
        const toggleBtn = document.getElementById('toggleBtn');
        const hideBtn = document.getElementById('hideBtn');
        
        toggleBtn.addEventListener('click', () => {
            title.classList.toggle('highlight');
        });
        
        hideBtn.addEventListener('click', () => {
            title.classList.toggle('hidden');
        });
    </script>
</body>
</html>
```

## Key Takeaways

- **HTML** provides structure and content
- **CSS** controls appearance and layout
- **JavaScript** adds interactivity and dynamic behavior
- These three technologies work together to create modern web pages
- Separation of concerns: keep HTML, CSS, and JS in separate files when possible
- The DOM allows JavaScript to interact with HTML elements

## Next Steps

Now that you understand the building blocks of web pages, learn about [Frontend and Backend](./04-frontend-backend.md) to understand how complete web applications are structured.
