# Midterm Review

## Mistake 1: Linking Google Fonts before external CSS
- **My answer:** Placed the Google Fonts `<link>` tag after `<link rel="stylesheet" href="css/style.css">`, or forgot fallback fonts in `font-family`.
- **Correct answer:** Place the Google Fonts `<link>` inside `<head>` before `css/style.css`, and list fallback fonts like `font-family: 'Poppins', Verdana, sans-serif;`.
- **Why:** The browser needs to load the web font before applying styles, and fallback fonts keep the text readable if the network fails or CDN is slow.
- **Where to review:** ebook/ chapter 7 (Typography / Google Fonts section)

## Mistake 2: Using generic `<div>` instead of semantic HTML tags
- **My answer:** Wrapped the navigation bar, main content, and bottom info all inside `<div>` tags.
- **Correct answer:** Use `<header>`, `<nav>`, `<main>`, and `<footer>` for the corresponding layout regions.
- **Why:** Semantic elements clearly describe the purpose of each section to browsers, screen readers, and search engines, making the code easier to read and maintain.
- **Where to review:** ebook/ chapter 5 (Semantic HTML layout section)

## Mistake 3: Forgetting `border-collapse` or mixing up `<th>` and `<td>`
- **My answer:** Used `border="1"` directly on the `<table>` tag and used `<td>` for column headers instead of `<th>`.
- **Correct answer:** Use `<th>` inside `<thead>` for header cells, and style borders in CSS with `border-collapse: collapse;` on `table` plus `border` on `th, td`.
- **Why:** The `border` HTML attribute is outdated presentation markup, while `border-collapse: collapse` merges double borders into clean single lines and `<th>` properly marks headers for accessibility.
- **Where to review:** ebook/ chapter 4 (External CSS styling section) & Session 8 table practice