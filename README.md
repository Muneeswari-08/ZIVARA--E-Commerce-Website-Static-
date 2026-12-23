# ZIVARA — E-Commerce Fashion Accessories Website

A responsive frontend e-commerce storefront for a fashion accessories brand, built with **HTML5, CSS3, and Vanilla JavaScript**.

> **Live Demo:** *(Add your GitHub Pages link here once deployed)*

---

## Overview

ZIVARA simulates a complete online shopping experience directly in the browser without requiring a backend server, database, or external frameworks. All persistent state (shopping cart, wishlist, demo session, and simulated orders) is managed client-side using the **Web Storage API (`localStorage`)**.

---

## Features

- **Home Page** — Hero showcase, featured categories, best sellers, new arrivals, promotional banner, customer reviews, and newsletter form.
- **Shop Catalogue** — Product browsing with live search, category filtering, price-range slider, sorting (price, rating, alphabetical), filter chips, and quick view.
- **Dynamic Product Details** — Loaded via URL query parameters (`product.html?id=...`) with image gallery, color/finish variants, quantity selector, specifications, care guide, and related items.
- **Shopping Cart & Wishlist** — Persistent across page reloads via `localStorage`, dynamic navigation badges, quantity controls, promo codes (`ELEGANCE10`, `WELCOME20`), and automatic INR (`₹`) total and shipping calculations.
- **Checkout Flow** — Client-side form validation, shipping options, and simulated order placement with generated order confirmation receipts saved locally.
- **Account & Info Pages** — Demonstration login/registration forms (with show/hide password and validation), brand story page, and contact page with form validation and FAQ accordion.
- **Responsive Design** — Adapts smoothly across desktop, tablet, and mobile screens with a mobile navigation drawer and image error fallbacks.

---

## Tech Stack

- **HTML5**
- **CSS3** (Flexbox, Grid, Custom Properties)
- **Vanilla JavaScript (ES6+)**
- **LocalStorage** (browser-side persistence)

---

## Project Structure

```text
ZIVARA/
├── index.html
├── shop.html
├── product.html
├── wishlist.html
├── cart.html
├── checkout.html
├── login.html
├── register.html
├── about.html
├── contact.html
├── css/
│   └── style.css
├── js/
│   ├── products.js
│   ├── script.js
│   ├── cart.js
│   ├── wishlist.js
│   └── checkout.js
└── images/
    └── logo.svg
```

---

## Running Locally

No build tools or installations are required.

1. Clone or download this repository.
2. Open `index.html` directly in your browser.

---

## Note on Backend & Payments

This is a **frontend-only demonstration project**:
- Authentication (login/registration) and contact submissions are simulated client-side with form validation.
- No real payment gateway is connected, and no sensitive information is transmitted to a server.
- Cart, wishlist, and sample order records are stored locally in the user's browser via `localStorage`.

---

## License

This project is open for learning and portfolio demonstration purposes.
