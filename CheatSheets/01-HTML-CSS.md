# HTML & CSS Cheat Sheet

## HTML Basics

### Basic HTML Structure

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>My Portfolio</title>

    <link rel="stylesheet" href="style.css">
</head>

<body>

    <header></header>

    <main></main>

</body>
</html>
```

---

## Common HTML Elements

### Headings

```html
<h1>Main Title</h1>
<h2>Section Heading</h2>
<h3>Subheading</h3>
```

* Use **one** `<h1>` per page.
* Use `<h2>` for sections.
* Use `<h3>` for subsections.

---

### Paragraph

```html
<p>This is a paragraph.</p>
```

---

### Div

```html
<div>
    Content goes here.
</div>
```

A `<div>` groups elements together so you can style them with CSS.

---

### Section

```html
<section id="about">

</section>
```

A `<section>` represents a major part of your webpage.

Examples:

* Home
* About
* Projects
* Contact

---

### Image

```html
<img src="images/profile.jpg" alt="Profile picture">
```

* `src` = image location
* `alt` = description of the image

---

### Links

```html
<a href="#projects">Projects</a>
```

Jump to another section on the same page.

```html
<a href="https://github.com">
    GitHub
</a>
```

Open another website.

---

### Lists

Unordered list:

```html
<ul>
    <li>Python</li>
    <li>SQL</li>
    <li>Java</li>
</ul>
```

Ordered list:

```html
<ol>
    <li>First</li>
    <li>Second</li>
</ol>
```

---

# IDs vs Classes

## ID

```html
<section id="about">
```

```css
#about {
    background-color: white;
}
```

* Unique
* Only one element should use an ID
* Used for navigation and styling

---

## Class

```html
<div class="hero-buttons">
```

```css
.hero-buttons {
    margin-top: 20px;
}
```

* Reusable
* Multiple elements can share the same class

---

# CSS Basics

Basic syntax:

```css
selector {

    property: value;

}
```

Example:

```css
h1 {

    color: navy;

}
```

---

# Common Selectors

All paragraphs

```css
p {

}
```

Specific ID

```css
#about {

}
```

Specific class

```css
.button {

}
```

Elements inside another element

```css
#home h1 {

}
```

Meaning:

> Select the h1 inside the Home section.

---

# Colors

Named colors

```css
color: white;
background-color: navy;
```

Hex colors

```css
color: #1f2937;
background-color: #f4f6f8;
```

---

# Fonts

```css
font-family: Arial, sans-serif;
```

Change text size

```css
font-size: 2rem;
```

---

# Text

Center text

```css
text-align: center;
```

Bold

```css
font-weight: bold;
```

Line spacing

```css
line-height: 1.6;
```

Remove link underline

```css
text-decoration: none;
```

---

# Background

```css
background-color: white;
```

---

# Width

Limit content width

```css
max-width: 900px;
```

Center it

```css
margin: auto;
```

---

# Margin vs Padding

## Margin

Space **outside** an element.

```css
margin: 20px;
```

```
Outside Space

+-----------+
| Element   |
+-----------+

Outside Space
```

---

## Padding

Space **inside** an element.

```css
padding: 20px;
```

```
+----------------------+
|                      |
|   Content            |
|                      |
+----------------------+
```

---

# Borders

Simple border

```css
border: 1px solid #ddd;
```

Rounded corners

```css
border-radius: 10px;
```

---

# Images

Resize

```css
img {

    width: 220px;

}
```

Circle

```css
border-radius: 50%;
```

Border

```css
border: 4px solid #1f2937;
```

---

# Links as Buttons

HTML

```html
<a class="button" href="#projects">
    View Projects
</a>
```

CSS

```css
.button {

    background-color: #1f2937;
    color: white;
    padding: 10px 20px;
    text-decoration: none;
    border-radius: 6px;

}
```

---

# Hover Effects

```css
.button:hover {

    background-color: #374151;

}
```

The style changes when the mouse is over the element.

---

# Transitions

```css
transition: background-color 0.3s;
```

Makes property changes smooth instead of instant.

---

# Hero Section Example

```html
<section id="home">

    <img src="images/profile.jpg" alt="Profile picture">

    <div>

        <h1>Your Name</h1>

        <h2>Computer Science Student</h2>

        <p>Short introduction.</p>

    </div>

</section>
```

---

# Folder Structure

```
portfolio/

│── index.html
│── style.css
│── images/
│     └── profile.jpg
│── html-css.md
│── flexbox.md
```

---

# HTML vs CSS

## HTML

Defines the content.

Examples:

* Headings
* Paragraphs
* Images
* Links
* Lists

Think:

> "What is on the page?"

---

## CSS

Controls appearance.

Examples:

* Colors
* Fonts
* Spacing
* Layout
* Borders

Think:

> "What should it look like?"

---

# Beginner Workflow

1. Build the structure with HTML.
2. Add IDs and classes where needed.
3. Style with CSS.
4. Preview in your browser.
5. Adjust spacing, colors, and layout.
6. Repeat until the page looks the way you want.

---

# Remember

* HTML = Structure
* CSS = Style
* `id` = One unique element (`#`)
* `class` = Reusable style (`.`)
* Margin = Outside space
* Padding = Inside space
* `max-width` keeps content readable
* `margin: auto` centers block elements
* Always include `alt` text for images
* Keep your CSS organized into sections (General, Navigation, Hero, Content, Footer)

