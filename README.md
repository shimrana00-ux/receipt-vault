# Receipt & Warranty Vault

I kept losing track of when warranties expired, usually right after something broke. This is a small page for logging purchases — what you bought, where, what it cost, and how long the warranty runs — so you can see at a glance what is still covered and what is about to run out.

**Play:** https://shimrana00-ux.github.io/receipt-vault/

![Receipt & Warranty Vault demo](demo.svg)

## What it does

- Add purchases with store, price, category, purchase date, warranty length, and notes (serial numbers, order numbers, where the paper receipt lives)
- Warranty status badges: covered, expiring within 60 days, or expired
- Dashboard totals: purchases tracked, total value, still covered, expiring soon
- Search, filter by warranty status, and sort by expiry, date, or price
- Export and import your vault as JSON, so you can back it up or move browsers

Everything is stored in your browser's localStorage. Nothing is uploaded anywhere.

## Run it locally

Open `index.html` in any browser. That is the whole setup — no build step, no dependencies.

## Built with

Plain HTML, CSS, and JavaScript in a single file.

Built by Shimran Alam.
