# Campus Cart

A simple, beginner-friendly static e-commerce website built using **only HTML and CSS** for a first-semester end-semester project.

> **Note:** This project does **not** use JavaScript, frameworks, databases, or login features. The cart shows sample items with a calculated static total, and the checkout form is a visual mockup only.

## Project Files

- `index.html` — Home page with the header, welcome message, 6 student products, and store highlights.
- `cart.html` — Sample cart page showing 3 sample products (4 items total), total price (`₹1,530`), and a visual checkout form mockup.
- `style.css` — Single stylesheet with color variables, Flexbox, CSS Grid, and responsive media queries for tablets and phones.
- `images/` — Local SVG product illustrations so every image works completely offline with zero broken links.

## How to Open the Website Locally

1. Open the `campus-cart` folder on your computer.
2. Double-click **`index.html`** to open it in any web browser (Chrome, Edge, Firefox, or Safari).
3. Click **Products**, **Add to Cart**, or **Cart** to move between pages.
4. To test the **responsive layout**, resize your browser window narrower or press `F12` and toggle the mobile device view.

## Quick Guide for a Class Presentation

- **HTML structure (`index.html`, `cart.html`)**: Uses semantic tags like `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<table>`, `<form>`, and `<footer>`.
- **Styling (`style.css`)**: Uses `:root` CSS variables for consistent colors, **Flexbox** for the navbar and card footers, and **CSS Grid** for the product gallery and cart/checkout layout.
- **Responsiveness**: Two `@media` breakpoints (`900px` for tablets and `600px` for phones) adapt the columns from 3 → 2 → 1 and stack the cart and checkout sections cleanly.
- **Static Demo Limitation**: Because there is no JavaScript or backend server, clicking "Add to Cart" opens the static sample cart page, and submitting the checkout form does not process real orders.
