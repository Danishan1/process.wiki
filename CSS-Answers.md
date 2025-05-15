## **Basic CSS Questions – Answers**

1. **What is CSS?**

   * CSS (Cascading Style Sheets) is a stylesheet language used to describe the presentation of HTML elements.

2. **Types of CSS:**

   * **Inline CSS:** style attribute within an HTML element.
   * **Internal CSS:** within a `<style>` tag in the `<head>`.
   * **External CSS:** linked via a `.css` file using `<link>`.

3. **Class vs ID selectors:**

   * `class`: reusable across elements, defined with `.` (e.g., `.button`).
   * `id`: unique per element, defined with `#` (e.g., `#mainHeader`).

4. **Box Model parts:**

   * `Content` → `Padding` → `Border` → `Margin`.

5. **CSS Positioning:**

   * `static`: default.
   * `relative`: positioned relative to itself.
   * `absolute`: relative to nearest positioned ancestor.
   * `fixed`: relative to viewport.
   * `sticky`: switches between relative and fixed based on scroll.

6. **Padding vs Margin vs Border:**

   * Padding: space inside the element (before border).
   * Margin: space outside the element.
   * Border: between margin and padding.

7. **CSS Specificity:**

   * Determines which rules apply when multiple selectors match.
   * Inline > ID > Class/Pseudo-class > Element.

8. **Inheritance:**

   * Some properties like `color`, `font-family` inherit by default; others don’t.

9. **CSS Units:**

   * `px`: fixed size.
   * `%`: relative to parent.
   * `em`: relative to parent’s font-size.
   * `rem`: relative to root’s font-size.

10. **Responsive Design:**

* Use media queries, relative units (`%`, `em`), and flexible layouts (Flexbox/Grid).

## **Intermediate CSS Questions – Answers**

11. **`visibility: hidden` vs `display: none`:**

* `visibility: hidden` hides element but keeps space.
* `display: none` removes it from layout.

12. **z-index:**

* Controls stacking of elements. Higher `z-index` appears on top.
* Only works on positioned elements (`relative`, `absolute`, `fixed`, `sticky`).

13. **Flexbox Properties:**

* `display: flex`, `justify-content`, `align-items`, `flex-wrap`, `flex-direction`.

14. **Flexbox vs Grid:**

* Flexbox: 1D (row or column).
* Grid: 2D (rows and columns).

15. **Media Queries:**

```css
@media (max-width: 768px) {
  body { font-size: 14px; }
}
```

16. **`min-width`, `max-width`, `width`:**

* `width`: fixed or percentage width.
* `min-width`: minimum width before it stops shrinking.
* `max-width`: maximum width before it stops growing.

17. **`calc()` Example:**

```css
width: calc(100% - 100px);
```

18. **Centering a Div:**

```css
position: absolute;
top: 50%;
left: 50%;
transform: translate(-50%, -50%);
```

19. **Pseudo-classes vs Pseudo-elements:**

* `:hover`, `:focus`: pseudo-classes.
* `::before`, `::after`: pseudo-elements (insert content).

20. **auto, inherit, initial:**

* `auto`: default behavior (depends on element).
* `inherit`: gets value from parent.
* `initial`: resets to browser default.

## **Advanced CSS Questions – Answers**

21. **CSS Variables:**

```css
:root { --main-color: #333; }
body { color: var(--main-color); }
```

22. **CSS Performance Issues:**

* Too many universal selectors (`*`).
* Deep nesting.
* Large, unused stylesheets.

23. **Organizing CSS Projects:**

* Use BEM, modular CSS, or utility-first CSS (like Tailwind).
* Component-scoped CSS (e.g., `.module.css` in React).

24. **Dark Mode CSS:**

```css
@media (prefers-color-scheme: dark) {
  body { background: #000; color: #fff; }
}
```

25. **`inline-block` vs `block`:**

* `block`: full width, starts on new line.
* `inline-block`: respects content size, allows inline positioning.

26. **Handling Cross-browser Issues:**

* Use reset or normalize.css.
* Test in multiple browsers.
* Use prefixes (`-webkit-`, `-moz-`) if needed.

27. **Transitions & Animations:**

* `transition`: smooth change between states.
* `animation`: keyframes-based sequence of changes.

28. **`object-fit`:**

```css
img {
  width: 100px;
  height: 100px;
  object-fit: cover; /* or contain */
}
```

29. **`clip-path` vs `mask`:**

* `clip-path`: clips the visible area (e.g., shapes).
* `mask`: uses image to define visibility.

30. **CSS Frameworks:**

* Bootstrap, Tailwind, Materialize.
* Methodologies: BEM, SMACSS, OOCSS.
