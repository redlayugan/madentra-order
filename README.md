# MADENTRA order page

The dentists' order request page for MADENTRA Dental Supplies: https://madentra.vercel.app
It holds no keys and no prices: items and prices come from MADENTRA's order-page server function.

- `index.html` the whole website, `og.jpg` the picture shown when the link is shared (`hero.webp` is the old banner)
- `cut/` cut-out photos of the chairs and X-ray machines, `fonts/` the letter styles (open licences)
- `catalog-backup.json` a copy of the items, without prices. The website shows it only when the connection to the items fails.
  "Items backup" refreshes it every Monday.
- "Website check" opens the live site like a client after every publish and every morning. It never sends a request.
  When something is wrong it opens an Issue here, and closes it when the site is fine again.
