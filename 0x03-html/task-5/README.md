# Task 5 Documentation

## Problems Found and Fixed

1. Added missing `<!DOCTYPE html>` declaration.
2. Added missing `lang="en"` attribute.
3. Added `<meta charset="UTF-8">`.
4. Added viewport meta tag.
5. Added a page title.
6. Replaced `<div class="header">` with a semantic `<header>` element.
7. Fixed heading hierarchy by changing the second `<h1>` to `<h2>`.
8. Replaced `<h4>` with `<h3>` to maintain proper heading order.
9. Added alternative text to the image.
10. Fixed invalid nesting of `<b>` and `<i>` tags.
11. Replaced `<b>` with `<strong>`.
12. Replaced `<i>` with `<em>`.
13. Closed all list items correctly.
14. Added a table caption.
15. Converted table header cells from `<td>` to `<th>`.
16. Added `scope="col"` attributes to table headers.
17. Changed link text from "Click here" to meaningful text.
18. Added `rel="noopener"` to the external link.
19. Added notice that the external link opens in a new tab.
20. Replaced a `<span>` with a proper `<label>`.
21. Added an `id` attribute to the input.
22. Added a `name` attribute to the input.
23. Replaced clickable `<div>` with a semantic `<button>`.
24. Added a skip link for keyboard users.
25. Added a main landmark element.

---

## Keyboard Testing

The page was tested using:

- Tab
- Shift + Tab
- Enter
- Space

All interactive elements were reachable and usable using only the keyboard.

---

## Tool-Detected Issue

The HTML validator detected structural issues including missing document metadata and missing image alternative text.

---

## Human-Detected Issue

The clickable `div` used as a button was not a validation error but was an accessibility and usability issue. It was replaced with a semantic button element.

---

## No ARIA Is Better Than Bad ARIA

Native HTML elements already provide accessibility features to assistive technologies. ARIA should only be used when native HTML cannot provide the required semantics.

---

## Why aria-expanded Should Not Be Added Prematurely

The `aria-expanded` attribute should only be added to controls that actually expand or collapse content. Adding it to unrelated elements can provide incorrect information to screen-reader users.
