# VOID // 2K ARCHIVE

A fictional apparel storefront and POS demonstration. The two hero garments and the on-body editorial photograph were generated from the written garment specifications. The studio uses photo textures on shallow WebGL meshes with pointer-directed lighting, plus an image fallback for devices without WebGL and for reduced motion.

## Run locally

Use Node.js 24 and npm. From the extracted folder run the following commands.

```sh
npm ci
npm run build
npm start
```

Open http://localhost:3000. Set PORT to choose another port. Use npm run dev for local development with Vite. The server creates a local SQLite database under data/ on first run. DATA_DIR can point at another writable directory. The ZIP excludes customer data, sessions and orders.

## Explore the demo

- Switch between Menswear and Womenswear. Use Quick shop or go directly to Collection. Select a size and add to the bag. The sign-in prompt preserves your choice through registration.
- The initial archive campaign takes 20% off. Apply VOID10 at the bag to deduct a further 10% from eligible items. Prices are in THB. Sale markdowns apply first, then automatic campaigns in creation order, then one voucher. Fixed discounts apply once across eligible basket lines. The storefront shows prices for a single unit.
- Use Member → Demo admin access → Fill credentials → Sign in → Admin POS. The seeded administrator is admin@void.store with password Archive2K! on a new demo database. Use a separate browser profile for a simultaneous member session.
- New sale opens the collection for the signed-in cashier. Sales are recorded against the signed-in account. In-Store POS accepts cash or a simulated terminal confirmation.
- The QR contains a non-payable demo reference and amount. Transfer verification, card authorization and tender confirmation are simulated. Use test data only. A sample card number is 4242 4242 4242 4242 with any future expiry and 123 for CVV. Full card numbers and CVVs stay in browser memory.
- Receipts remain visible in order history and the sales ledger. Use Print receipt to print or save a PDF through the browser.

## Checks

npm test uses an isolated SQLite database and port 3412. It checks campaign allocation, price changes, permissions, quantity limits and concurrent purchases of the final unit.

The browser smoke tests require Chromium. Set CHROMIUM to its executable if it is not at /usr/bin/chromium. Launch a separate disposable database first, since these scripts create accounts, orders and a campaign.

```sh
PORT=3101 DATA_DIR=test-results/demo npm start
```

In another shell, run node tests/smoke.mjs and node tests/payments.mjs.

## Deployment limits

This is a single-server demo. Use a private environment. Set ADMIN_PASSWORD before initializing a fresh database to override the demo password and hide the credential helper. Changing the variable after initialization does not rotate the stored password. Before public use, remove demo access, add authentication throttling, replace simulated payments with a merchant integration and server-verified payment events, and configure secure hosting and database backups.
