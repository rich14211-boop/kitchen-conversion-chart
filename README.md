# Kitchen Conversion Chart

An offline-capable web app for US ↔ metric kitchen conversions: volume, weight, oven temperatures and per-ingredient cups ↔ grams, plus the full reference charts.

Plain HTML/CSS/JS, no build step. `sw.js` caches it for offline use and `manifest.webmanifest` makes it installable.

## Host it (GitHub Pages)
Settings → Pages → Deploy from a branch → `main` / `(root)`.
Then open the site on your phone and use Add to Home Screen (iPhone, Safari) or Install app (Android, Chrome).

## Run locally
`python3 -m http.server` and open http://localhost:8000
