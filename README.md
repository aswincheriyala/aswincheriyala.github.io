# aswincheriyala.github.io

Developer hub, Play Store `app-ads.txt`, and per-app privacy policies for all mobile apps by **Aswin Cheriyala**.

## Files

- `app-ads.txt` — Root Authorized Sellers file checked by Google AdMob across all apps using `https://aswincheriyala.github.io` as their Google Play Developer Website.
- `apps.json` — Central list of apps rendered dynamically on `index.html`.
- `index.html` — Responsive developer landing page listing your apps.
- `privacy/chit-note.html` & `privacy/styles.css` — Shared styling and per-app privacy policy pages.

## Adding Another App

1. Add a new app entry object inside the `"apps"` array in `apps.json`:
   ```json
   {
     "id": "tic-tac-toe",
     "name": "Tic Tac Toe",
     "packageId": "com.aswin.tictactoe",
     "category": "Games",
     "platform": "Android",
     "accent": "#22D3EE",
     "description": "Short description of your app.",
     "storeUrl": "https://play.google.com/store/apps/details?id=com.aswin.tictactoe",
     "privacyUrl": "./privacy/tic-tac-toe.html"
   }
   ```
2. Copy `privacy/chit-note.html` to `privacy/<app-slug>.html` and update the app details.
3. In Google Play Console for every app, set **Website** to `https://aswincheriyala.github.io` (same root domain shares this single `app-ads.txt`).

## Adding More Ad Networks Later

If you add another ad network or publisher ID later, append its lines directly to `app-ads.txt` in the root of this repository.
