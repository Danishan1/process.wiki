## HTML Revision — **Solutions & Explanations**

### General HTML Concepts

1. **HTML (HyperText Markup Language)** is used to structure content on the web. It's called a *markup language* because it uses tags to "mark up" elements within a document.
2. A basic HTML structure:
   ```html
   <!DOCTYPE html>
   <html>
     <head>
       <title>Page Title</title>
     </head>
     <body>
       <h1>Hello, world!</h1>
     </body>
   </html>
   ```
3. **HTML vs XHTML**: XHTML is stricter with syntax (e.g., all tags must be closed, lowercase only). HTML5 is more lenient and preferred for modern web development.
4. Browsers parse HTML line by line, building the DOM (Document Object Model) to render the content visually.

---

### Headings & Document Structure

5. `<h1>` to `<h6>` define headings from most to least important. They help with accessibility and SEO.
6. Only one `<h1>` per page improves SEO by clearly defining the main topic.
7. Technically, headings can be used in any order, but semantic order is best practice.

---

### Containers & Layout

8. `<div>` is a block-level element used for layout; `<span>` is inline, often used for styling text.
9. `<section>` is for grouping related content; `<article>` is for standalone content like a blog post.
10. `<main>` contains the central content unique to a page, excluding headers, footers, and sidebars.
11. `<header>` often contains the logo, nav bar, and site title.
12. `<footer>` contains information like copyright, contact links, or disclaimers.

---

### Text Formatting & Inline Elements

13. `<strong>` gives strong importance (bold), while `<em>` emphasizes (italic); both are semantic.
14. `<mark>` highlights text for emphasis.
15. `<code>` displays inline code snippets in a monospaced font.
16. `<sub>` = subscript (e.g., H₂O); `<sup>` = superscript (e.g., x²).
17. `<abbr>` defines abbreviations with a tooltip on hover using the `title` attribute.
18. `<b>` and `<i>` are stylistic only; `<strong>` and `<em>` are semantic and preferred.

---

### Media & Embedding

19. `<img>` needs at least `src` and `alt`. Optional: `width`, `height`, `title`.
20. `<figure>` wraps an image and `<figcaption>` provides a caption.
21. Example usage of `<video>`:
   ```html
   <video controls>
     <source src="video.mp4" type="video/mp4">
   </video>
   ```
22. `<source>` lets you define multiple video or audio formats for fallback.
23. Use `<iframe>` with a YouTube embed URL:
   ```html
   <iframe src="https://www.youtube.com/embed/ID"></iframe>
   ```
24. `<iframe>` can be risky (e.g., XSS) if used with untrusted sources. Use the `sandbox` attribute.

---

### Navigation & Linking

25. `<nav>` contains major navigation links.
26. `<a href="url">Text</a>` links to external/internal pages or anchors.
27. `href="#"` scrolls to the top; `javascript:void(0)` does nothing.

---

### Tables

28. Basic table structure:
   ```html
   <table>
     <tr><th>Name</th><th>Age</th></tr>
     <tr><td>Alice</td><td>25</td></tr>
   </table>
   ```
29. `<thead>` for headers, `<tbody>` for main rows, `<tfoot>` for totals.
30. `<caption>` describes the table's purpose.
31. `<colgroup>` and `<col>` style specific columns, e.g.:
   ```html
   <colgroup>
     <col style="background-color:lightgray">
   </colgroup>
   ```

---

### Forms

32. Example:
   ```html
   <form>
     <input type="text" name="name">
     <button type="submit">Submit</button>
   </form>
   ```
33. `<label for="inputID">` links to an input field for better accessibility.
34. `<textarea>` is for multiline text. `<input type="password">` hides typed characters.
35. Dropdown:
   ```html
   <select>
     <option>Option 1</option>
   </select>
   ```
36. `<datalist>` gives autocomplete suggestions:
   ```html
   <input list="browsers">
   <datalist id="browsers">
     <option value="Chrome">
     <option value="Firefox">
   </datalist>
   ```
37. `GET` appends data to URL; `POST` sends data in the body (safer for sensitive info).

---

### Semantic Elements

38. Semantic tags improve readability and accessibility. Examples: `<article>`, `<nav>`, `<main>`.
39. `<aside>` holds tangentially related content like ads or tips.
40. `<details>` creates a toggleable content block with `<summary>` as the visible label.
41. `<dialog>` creates modal popups (still needs JS for full support).
42. `<time>` defines a specific time/date for use in machine-readable formats.

---

### Meta & Head Tags

43. `<meta>` provides metadata like charset, viewport, and SEO keywords.
44. External stylesheets:
   ```html
   <link rel="stylesheet" href="style.css">
   ```
45. `<title>` sets the browser tab title.

---

### Deprecated Tags

46. Deprecated tags: `<font>`, `<center>`, `<big>`, `<marquee>`. Use CSS instead.
47. Semantic and CSS-based design is preferred over legacy styling tags.

---

### Bonus Practice Solutions

48. Use `<header>`, `<main>`, `<section>`, `<article>`, `<footer>` for multi-section layout.
49. Gallery example:
   ```html
   <figure>
     <img src="img1.jpg" alt="..." />
     <figcaption>Caption</figcaption>
   </figure>
   ```
50. Block elements take up full width (e.g., `<div>`); inline fits only the content (e.g., `<span>`).
51. Using proper tags (`<nav>`, `<main>`, `<article>`) helps screen readers understand page layout.