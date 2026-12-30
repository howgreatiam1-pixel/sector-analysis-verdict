# Sector Verdict

Sector analysis for Indian markets: Excel import, scoring, charts and PDF reports. Works offline once installed.

## Publish on GitHub Pages
1. Create a repository, for example `sector-verdict`.
2. Upload everything inside this folder to the root of the `main` branch.
3. Go to Settings > Pages, choose "Deploy from a branch", then `main` and `/ (root)`.
4. Open the URL GitHub shows, and install the app from the browser menu.

## Run locally
    python3 -m http.server 8000

Then open http://localhost:8000. Service workers do not run from a double-clicked file.

## Data
Data stays in your browser's storage. Use **Back up data** before switching devices or clearing the browser.

## Third-party libraries (bundled)
SheetJS (Apache-2.0), jsPDF (MIT), jsPDF-AutoTable (MIT), Chart.js (MIT).

This is a research aid, not investment advice.
