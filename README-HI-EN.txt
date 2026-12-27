# MIND TEST — Android-friendly PWA

## Included
- `index.html` — bilingual (Hindi/English) brain quiz game
- `manifest.webmanifest` — installable app metadata
- `sw.js` — offline caching service worker
- `icon-192.png`, `icon-512.png`, `icon.svg` — app icons

## Free launch steps
1. Upload all files in this folder to a static HTTPS host (for example, GitHub Pages).
2. Open the HTTPS website in Chrome on Android.
3. Use the **Install MIND TEST App** button if it appears, or Chrome menu → **Install app / Add to Home screen**.
4. After first successful load, the game can open offline using cached files.

## Important
- PWA installation requires HTTPS (or localhost during development). Opening `index.html` directly from a file manager will not install the PWA.
- This package does not yet include ads, accounts, global leaderboard, payments, or online multiplayer.
- The current score/best score is stored locally on the same device.
- The game is for free entertainment and brain practice; it does not offer cash prizes or paid entry.
