# Surface Interio by Ganesh Group — website starter

## Open locally
1. Extract the ZIP.
2. Open `index.html` in Chrome, or preferably use VS Code + Live Server.
3. The website uses Google Fonts, Unsplash image URLs, Google Maps embed and Three.js CDN, so those parts need an internet connection.

## Publish on GitHub Pages
1. Create a GitHub repository (for example `surface-interio`).
2. Upload the contents of this folder to the repository root (not the containing folder itself).
3. Open Settings → Pages → Deploy from a branch → `main` → `/(root)` → Save.

## Before calling this production-ready
- Add verified products to `assets/products.js` using official catalogues and actual product photographs. Do not invent model codes, dimensions or product specifications.
- Replace inspiration images with licensed showroom / approved project photographs when available.
- The current quotation form opens a prefilled WhatsApp enquiry. It does not create a server-side quotation, calculate live prices or send a PDF.
- Wishlist and selected products are saved only in the current browser using localStorage.
- The 3D page is a basic interactive room preview with adjustable dimensions and illustrative colours. It is not yet the full product-texture visualiser with variations and finalised-design transfer.
- `admin.html` is a layout preview only. It has no authentication and must not be used to store private information or prices.
- Secure customer accounts, admin roles, product database, project sync, quotation approvals/PDFs and cross-device wishlist require a backend (e.g. Supabase or Firebase) and server-side security. GitHub Pages alone cannot provide these.

## Current catalogue status
Motto catalogue is pending upload. Add Motto items only after reviewing the actual catalogue. Jaguar, Essco and Leopard product entries are also empty until verified catalogue details and photographs are provided.
