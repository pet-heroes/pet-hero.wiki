## Coding Style

>This document is a work in progress...

### General

* Two space, soft tab indentation.
* End all documents with a single new line.
* Put spaces before `{` in rule declarations.

### HTML and Markup

The following is a good HTML 5 starter template you can use for creating new HTML documents:

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta http-equiv="X-UA-Compatible" content="ie=11">
    <title>Pet Hero</title>

    <!-- Reference external css files here -->
  </head>
  <body>
    <header class="header">
      <!-- Header content here -->
    </header>

    <main class="main">
      <!-- Primary page content here -->
    </main>

    <footer class="footer">
      <!-- Footer content here -->
    </footer>

    <!-- Reference external scripts here -->
  </body>
</html>
```

* HTML documents should include the HTML5 Doctype formatted as: `<!DOCTYPE html>`.
* The root HTML element should always indicate the `lang` attribute.
* At a minimum, every page should include the following tags in the `<head>`:
  * `charset` meta tag
  * `viewport` meta tag (do not disallow user-scaling)
  * `http-equiv` meta tag
  * Page `<title>`
* For security, do not link to external CDN's. Pull necessary files in as local dependencies and reference them.
* Attribute values should be wrapped in double quotes.
* Paragraphs of text should always be placed in a `<p>` tag. Never use multiple `<br>` tags.
* List items should always be in `<ul>`, `<ol>`, or `<dl>`, Never a set of `<div>`'s.
* Every visible form input should use a `<label>` tag.
* HTML should describe document structure, not style.
* Whenever possible, utilize semantic markup instead of the generic `<div>` tag.
* Never use `<table>`'s to position page elements. Only use them for displaying tabular data.

### CSS / SCSS

* Class name selectors are faster than element and ID selectors, always use classes.
* Use `camelCase` for multi-word CSS class names.
* Use the `Block. Element. Modifier.` ([BEM](http://getbem.com/introduction/)) Methodology for defining class names.
* Use 6-digit hexadecimal color codes `#000000` unless using `rgba`. If you use an `rgba` rule, include a fallback color, i.e.

```css
.header__navLink--searchIcon {
  background-color: #eeeeee; /* Fallback */
  background-color: rgba(221, 221, 221, 0.75);
}
```

* Use the `rem` unit for element sizing and fonts. Use pixels for very small or granular sizing such as when defining a `1px` border.
* Property declarations should be listed in alphabetical order.

### JavaScript

Please refer to the [Airbnb JavaScript Style Guide](https://github.com/airbnb/javascript).

## Branding

### Color Scheme

| Name | RGB | HEX |
| ------ | ----- | ----- |
| Primary Light | `rgb(237, 245, 234)` | `#EDF5EA` |
| Primary Dark | `rgb(194, 216, 185)` | `#C2D8B9` |
| Accent Light | `rgb(162, 196, 201)` | `#A2C4C9` |
| Accent Dark | `rgb(51, 101, 138)` | `#33658A` |
| Logo Light | `rgb(254, 228, 152)` | `#FEE498` |
| Logo Dark | `rgb(255, 153, 0)` | `#FF9900` |
| Typography Light | `rgb(235, 235, 235)` | `#EBEBEB` | 
| Typography Dark | `rgb(33, 33, 33)` | `#333333` |

[![Color Scheme](https://user-images.githubusercontent.com/21190284/36241919-ecf32cb6-11cd-11e8-8e7b-eedb5164b369.png)](https://user-images.githubusercontent.com/21190284/36241919-ecf32cb6-11cd-11e8-8e7b-eedb5164b369.png)

### Typography

| Name | Font Family | Font |
| ------ | ------------- | ----- |
| Special (Logo) | `cursive` | `"Bangers", cursive` |
| Headings | `cursive` | `"Bangers", cursive` |
| Primary Text | `sans-serif` | `"Fira Sans", sans-serif` |
| Accent Text | `cursive` | `"Shadows Into Light", cursive` |