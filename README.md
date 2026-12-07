# STYLE BY SYED - Men's fashion store

Static site (HTML/CSS/JS, no build step). Works on Netlify as-is.

## Deploy
1. Go to app.netlify.com/drop and drag this whole folder in. Or connect it to a Git repo (publish directory: `.`).

## Before you go live
- `js/config.js`: put your real WhatsApp number (digits only, with country code, e.g. 923XXXXXXXXX), and adjust delivery charge / free-delivery limit.
- `js/products.js`: edit products, prices (PKR), colours and sizes.
- Product pictures are drawn as SVG placeholders. To use real photos, add an `images` field to a product and swap the `svg(...)` call in `card()` and `prod()` in `js/app.js` for an `<img>` tag.
- Add your real address / phone on the Contact and footer sections only when you have them.

## How orders work
No server or database. Checkout builds the order text and opens WhatsApp so you confirm it there; payment is Cash on Delivery. Cart is saved in the visitor's browser.

## Files
index.html, css/style.css, js/config.js, js/products.js, js/app.js, netlify.toml
