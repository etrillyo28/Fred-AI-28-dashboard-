# FRED AI 28 — DERIV INTELLIGENCE

A mobile-friendly browser dashboard prototype for educational DEMO simulation.

## Important limitation
**SIMULATION ONLY — NOT CONNECTED TO DERIV.** The scanner signal and trade outcomes are illustrative/random. No live market prices, real AI analysis, real account balance, orders, deposits, or withdrawals are connected.

## Files
- `index.html` — dashboard and demo controls
- `manifest.webmanifest` — installable web-app metadata
- `sw.js` — basic offline caching after first hosted visit
- `icon.svg` — app icon

## Hosting
Upload all four files plus this README to the root of a GitHub repository. Enable GitHub Pages from repository Settings → Pages → Deploy from a branch → `main` → `/ (root)`. Wait for the published HTTPS URL, then open it in Chrome on Android. Use Chrome menu → Add to Home screen / Install app.

Do not add Deriv API credentials or tokens to this public repository. A real-account version must be a separate, securely designed integration using official Deriv authorization and APIs.
