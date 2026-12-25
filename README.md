# InviteMagic

Static HTML/CSS/JavaScript invitation maker prototype.

## Files
- `index.html` — page structure and language content
- `style.css` — responsive styling
- `script.js` — catalog, language switching and editor interactions
- `wrangler.jsonc` — Cloudflare Workers static asset configuration

## Catalog
14 event categories. Each category contains generated sample cards:
- 3 FREE
- 5 PREMIUM
- 5 LUXURY
- 5 EXCLUSIVE

Prices: FREE €0.00, PREMIUM €4.99, LUXURY €6.99, EXCLUSIVE €9.99.

The cards are varied prototype layouts, not 252 individually illustrated finished designs.

## Cloudflare
The repository is configured as a Cloudflare Pages project with:
- Production branch: `main`
- Build command: none (plain static files)
- Build output directory: `.` (repository root)
- Automatic production deployments enabled

## Not yet implemented
Online payments, customer accounts, server-side paid-download entitlement, and finished unique invitation artwork. Do not treat the prototype's client-side preview or print flow as secure paid-content delivery.
