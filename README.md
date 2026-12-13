# Seamlesstitch

Homepage prototype for Seamlesstitch, a Hyderabad designer label for lehengas, sarees and dresses.

## Files
- `index.html` — final homepage (single file, no build step). Scroll-driven three-pink stitch line ending in an embroidered lotus hoop.
- `content/*.json` — all page text, collections, pieces and contact details (edit these, not the HTML).
- `admin/` and `.pages.yml` — optional form-based editors. See `GUIDE.md`.
- `images/` — put photos here.
- `archive/` — earlier design versions and an alternative corporate storefront layout.
- `content/` — also holds the atelier journal entry templates and the Instagram voice guide (markdown).

## View locally
Run `python3 -m http.server` in this folder and open http://localhost:8000 (the page loads its content with `fetch`, so double-clicking the file will not work). Fonts load from Google Fonts, so an internet connection is needed.

## Publish with GitHub Pages
Repo Settings > Pages > Deploy from a branch > `main` / `(root)`.

## To do before launch
- Replace gradient placeholders with product photography.
- Replace sample names, editions and artisan details with real ones.
- Link the "Request Access" and "Book a Fabric Call" buttons.
- Add cart, payments, shipping and a booking calendar.
