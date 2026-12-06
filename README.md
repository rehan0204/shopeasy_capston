# ShopEase Complete — ready-to-run local ecommerce website

## Start the website
1. Install Node.js LTS on your computer (if not already installed).
2. Extract this ZIP.
3. Open the extracted `ShopEase_Complete` folder in VS Code.
4. Open Terminal → New Terminal.
5. Run `npm install` once.
6. Run `npm start`.
7. Open http://localhost:5000 in your browser.

## Included
- 120 sample products across Fashion, Electronics, Accessories and Home
- Customer registration and sign-in (passwords are salted and hashed)
- Cart, checkout, demo payment selection, saved orders, order history and printable invoice
- Admin panel with order status updates and adding products
- Local JSON storage, so accounts, products and orders remain on this computer
- Responsive mobile/desktop storefront

## Admin login
Email: `admin@shopease.local`
Password: `ShopEase@2026`

This is a starter/demo store. Change the default admin password and add proper production security before exposing it publicly.

## Important limitations
- Checkout is DEMO ONLY. It does not collect UPI/card payments or charge money.
- This runs on your computer at localhost. Customers on the public internet cannot access it until you deploy it to a hosting provider and configure a domain, HTTPS, persistent database, backups, and production security.
- Product photos load from Unsplash and therefore require an internet connection.
- The 120 catalog entries are sample listings; confirm product rights, actual stock, prices, shipping, returns, privacy policy and business details before selling.
- Local JSON files are suitable for a college/demo starter, not concurrent production orders.
