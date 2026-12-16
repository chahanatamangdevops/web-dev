# Web Development Notes

These are the HTML, CSS, Git, and web-development concepts practiced in this project.

## Git and GitHub

### Check repository status

```bash
git status
```

### Add and commit files

```bash
git add filename
# or add every changed file
git add .

git commit -m "commit message"
```

### Push and create branches

```bash
git push origin branchName
git checkout -b branchName
```

For an existing branch:

```bash
git checkout main
```

Examples:

```bash
git add css/style.css
```

## HTML Basics

The basic HTML document structure is:

```html
<!DOCTYPE html>
<html>
  <head>
    <!-- Page settings, title, CSS links, favicon, and metadata -->
  </head>
  <body>
    <!-- Visible page content -->
  </body>
</html>
```

- `<html>` contains the complete HTML document.
- `<head>` is the document's "mind" or metadata area.
- `<body>` contains all visible content.
- `<title>` changes the text shown in the browser tab.
- `lang="en"` specifies that the document language is English.

The `<head>` commonly contains the character set, viewport setting, title, favicon, and stylesheets:

```html
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
```

## HTML Elements

### Headings

HTML has six heading levels:

```html
<h1>Heading 1</h1>
<h2>Heading 2</h2>
<h3>Heading 3</h3>
<h4>Heading 4</h4>
<h5>Heading 5</h5>
<h6>Heading 6</h6>
```

Use `<h1>` for the main page heading and lower heading levels for sections and subsections.

### Paragraphs

```html
<p>This is a paragraph.</p>
```

Use `&nbsp;` to add an extra space:

```html
<p>This is &nbsp; web development class.</p>
```

### Links

```html
<a href="https://www.google.com/">Google</a>
```

Open a link in a new tab using `target="_blank"`:

```html
<a href="https://www.google.com/" target="_blank">Google</a>
```

Use relative links for files inside the project:

```html
<a href="./about-me.html" title="About Me">About Me</a>
<a href="./index.html" title="Homepage">Homepage</a>
```

The `title` attribute provides extra information about a link.

### Navigation

Use `<nav>` to group navigation links:

```html
<nav>
  <a href="./about-me.html">About Me</a>
</nav>
```

### Images

```html
<img src="./images/image1.webp" alt="Image 1">
```

- `src` provides the image location.
- `alt` describes the image and is useful for accessibility.
- `height` and `width` control image dimensions.
- `loading="lazy"` delays loading the image until it is needed.

```html
<img src="./images/image1.webp" height="100" width="100" alt="Image 1">
<img src="./images/image4.jpg" height="100" width="100" alt="Image 4" loading="lazy">
```

### Object fit

`object-fit` controls how an image fits inside a fixed width and height.

```html
<img src="./images/image3.jpg"
     height="200"
     width="100"
     style="object-fit: cover;"
     alt="Image with cover">

<img src="./images/image3.jpg"
     height="200"
     width="100"
     style="object-fit: contain;"
     alt="Image with contain">
```

- `cover` fills the area while cropping when needed.
- `contain` shows the complete image while leaving empty space when required.
- `contain` is useful for logos.

### Videos

```html
<video src="./video/video1.mp4" controls></video>
```

Common video attributes:

- `controls` shows play, pause, and volume controls.
- `autoplay` starts the video automatically.
- `muted` starts the video without sound.
- `loop` repeats the video.

```html
<video src="./video/video1.mp4" controls autoplay muted loop></video>
```

### Audio

```html
<audio src="audio-file.mp3" controls></audio>
```

### Iframes

Use `<iframe>` to embed another HTML document or media, such as a YouTube video:

```html
<iframe
  width="560"
  height="315"
  src="https://www.youtube.com/embed/video-id"
  title="YouTube video player"
  allowfullscreen>
</iframe>
```

### SVG

SVG is used for scalable vector graphics. It can be placed inside a link or used as an icon.

```html
<a href="https://www.facebook.com/" target="_blank">
  <svg xmlns="http://www.w3.org/2000/svg" width="100" height="100" viewBox="0 0 24 24">
    <!-- SVG path data -->
  </svg>
</a>
```

## Lists

### Unordered list

```html
<ul>
  <li>Watching Series</li>
  <li>Playing Games</li>
</ul>
```

- `<ul>` creates an unordered or bulleted list.
- `<li>` creates each list item.

### Ordered list

```html
<ol>
  <li>Maxton Hall</li>
  <li>Campus Driver</li>
</ol>
```

- `<ol>` creates a numbered or ordered list.

## Buttons

```html
<button>Click me</button>
```

## Tables

Table elements:

- `<table>` creates a table.
- `<tr>` creates a table row.
- `<th>` creates a table header cell.
- `<td>` creates a normal table data cell.

```html
<table>
  <tr>
    <th>Sunday</th>
    <td>1</td>
    <td>12</td>
  </tr>
  <tr>
    <th>Monday</th>
    <td>2</td>
    <td>13</td>
  </tr>
</table>
```

### Table spans

`colspan` merges neighboring columns:

```html
<th colspan="2">Name</th>
```

`rowspan` merges neighboring rows:

```html
<th rowspan="2">SN</th>
```

Example:

```html
<tr>
  <th rowspan="2">SN</th>
  <th colspan="2">Name</th>
</tr>
<tr>
  <th>First Name</th>
  <th>Last Name</th>
</tr>
```

## HTML Attributes

Attributes provide additional information to an element.

```html
<a href="https://www.google.com/" target="_blank">Google</a>
<img src="./images/image1.webp" height="100" width="100" alt="Image 1">
```

Common attributes used include:

- `href`
- `target`
- `title`
- `src`
- `alt`
- `height`
- `width`
- `loading`
- `controls`
- `autoplay`
- `muted`
- `loop`
- `colspan`
- `rowspan`

## HTML IDs and Classes

### ID

An ID identifies one unique element on a page.

```html
<p id="para1">This is the first paragraph.</p>
```

In CSS, an ID is selected with `#`:

```css
#para1 {
  color: red;
}
```

Use an ID only once for a single element.

### Class

A class can be used by multiple elements. One element can have multiple classes.

```html
<p id="para2" class="text-bold italic">Rabbit</p>
```

In CSS, a class is selected with `.`:

```css
.text-bold {
  font-weight: bold;
}

.italic {
  font-style: italic;
}
```

## CSS Basics

CSS styles HTML elements. It can be added in three main ways.

### Inline CSS

Styles one element directly with the `style` attribute:

```html
<h1 style="color: blue; font-size: 50px;">First heading</h1>
```

### Internal CSS

Styles are placed inside a `<style>` element in `<head>`:

```html
<head>
  <style>
    h1 {
      color: blue;
    }
  </style>
</head>
```

### External CSS

Create a separate `.css` file and link it from HTML:

```html
<link rel="stylesheet" href="./css/style.css">
```

External CSS keeps HTML clean and allows styles to be shared by multiple pages.

## CSS Selectors

### Element selector

```css
body {
  font-family: monospace;
}
```

### Multiple element selector

```css
h1,
h2,
h3 {
  color: blueviolet;
}
```

### ID selector

```css
#para1 {
  color: red;
}
```

### Class selector

```css
.card {
  border: 1px solid red;
}
```

### Descendant selector

This selects `.card-name` elements that are inside `.card-animal`:

```css
.card-animal .card-name {
  color: aqua;
}
```

### Universal selector

The universal selector applies to every element:

```css
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}
```

## CSS Variables

CSS variables are reusable values. They are usually created inside `:root`:

```css
:root {
  --color-beige: #FBEBDA;
  --color-pink: #F8BED7;
  --color-thanos: #C092AD;
  --color-red: #bb2727;
}
```

Use a variable with `var()`:

```css
body {
  background-color: var(--color-beige);
}

.holiday {
  background-color: var(--color-red);
}
```

## Font Styling

### Font family

```css
body {
  font-family: Arial, Helvetica, sans-serif;
}
```

```css
h1,
h2,
h3,
h4,
h5,
h6 {
  font-family: cursive;
}
```

### Font size

```css
h1 {
  font-size: 50px;
}
```

### Font weight

```css
.text-bold {
  font-weight: bold;
}

th {
  font-weight: lighter;
}
```

### Font style

```css
.italic {
  font-style: italic;
}
```

### Text decoration

```css
h2 {
  text-decoration: underline dotted;
}
```

### Text color and alignment

```css
h1 {
  color: #8B5E83;
}

body {
  text-align: center;
}

td {
  text-align: center;
}
```

## CSS Units

### Pixels

`px` is a fixed absolute unit:

```css
width: 200px;
font-size: 16px;
```

### Rem

`rem` is relative to the root element's font size.

- `16px = 1rem`
- `32px = 2rem`

Using `rem` helps keep spacing and typography consistent while respecting the user's browser font settings.

A common accessibility-friendly root conversion trick is:

```css
html {
  font-size: 62.5%;
}
```

This makes `1rem` approximately `10px`, since `16px` becomes `10px` with the default 62.5% setting. It does not remove the user's ability to scale text.

### Em

`em` is relative to the font size of the element or its parent.

## CSS Box Model

The CSS box model is made of content, padding, border, and margin.

From inside to outside:

1. Content
2. Padding
3. Border
4. Margin

```css
.card {
  border: 1px solid red;
  border-radius: 4px;
  width: 200px;
  text-align: center;
}
```

### Margin

Margin is the space outside the border:

```css
margin: 30px 40px;
```

When two values are used:

- First value: top and bottom
- Second value: right and left

The box-model direction order is top, right, bottom, left.

### Padding

Padding is the space between the content and the border:

```css
padding: 15px;
```

### Border

```css
border: 1px solid saddlebrown;
border-radius: 4px;
```

### Border box

`box-sizing: border-box` includes padding and border inside the declared width and height:

```css
* {
  box-sizing: border-box;
}
```

## Borders and Table Styling

```css
table,
th,
tr,
td {
  border: 1px solid saddlebrown;
  border-collapse: collapse;
}

th,
td {
  padding: 4px;
}

th {
  background-color: aquamarine;
  color: rgb(18, 19, 19);
  font-weight: lighter;
}

td {
  text-align: center;
}
```

- `border-collapse: collapse` combines adjacent table borders.
- `padding` adds space inside table cells.
- `background-color` styles a table heading or data area.

## Lists in CSS

```css
ul,
ol {
  padding-left: 28px;
}

ul {
  list-style-type: armenian;
}
```

Style the first letter of an ordered-list item:

```css
ol li::first-letter {
  text-transform: lowercase;
  font-size: medium;
  font-weight: bolder;
  color: var(--color-pink);
}
```

## Colors

Colors can be written with:

### Hexadecimal

```css
color: #8B5E83;
```

### Named colors

```css
color: blueviolet;
color: red;
color: aqua;
```

### RGB

```css
color: rgb(232, 190, 139);
color: rgb(18, 19, 19);
```

## Paths

### Relative path

A relative path starts from the current file or project location.

```html
<img src="./images/image1.webp" alt="Image 1">
<link rel="stylesheet" href="./css/style.css">
```

- `.` refers to the current folder.
- `..` moves to the parent folder.

Example:

```text
./images/image1.webp
../css/style.css
```

### Absolute path

An absolute path points to a fixed location. It can be a complete web address or a path starting from the website root:

```text
https://www.google.com/
/images/image1.webp
```

## Favicon

A favicon is the small icon shown in a browser tab.

```html
<link rel="stylesheet" href="./css/style.css">
<link rel="icon" href="./images/spy.jpg" type="image/x-icon">
```

Favicon-generator tools can create icons in different sizes.

## Calendar Example

A calendar can be created with HTML tables and CSS classes.

```html
<table>
  <tr>
    <th>Sunday</th>
    <th>Monday</th>
  </tr>
  <tr>
    <td class="empty"></td>
    <td class="holiday">25</td>
  </tr>
</table>
```

```css
.empty {
  background-color: var(--color-beige);
}

.holiday {
  background-color: var(--color-red);
  font-weight: bold;
}
```