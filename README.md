# RideLoop Garage v0.3

A simple garage-first dirt bike assistant.

## What it does
- Active bike dashboard and ride-ready score
- Bikes and riders
- Ride logging with engine-hour updates
- Quick voice/text note parsing that can create tasks and setup memories
- Pre-ride checklist generator
- Routine service guide placeholders with manual-verification warnings
- Setup Brain
- Manual/source library placeholder
- Parts/supplies tracker
- MotoShop Flow board
- JSON export/import
- Local-first storage in the browser

## Use it locally

Open `index.html` directly in a browser, or serve the folder for PWA behavior:

```powershell
python -m http.server 5173
```

Then open:

```text
http://localhost:5173
```

For iPhone use, host the folder as a webpage/PWA. Local HTML often opens in preview mode and will not register the service worker.

## Publish for phone-anywhere testing

This app is static and can be hosted on GitHub Pages.

GitHub Pages will let the app open from any phone or computer without this local computer running. Current app data is still stored in each browser's local storage, so phone data and computer data will not sync with each other until a cloud backend such as Supabase is added.

Recommended first publish path:

1. Create a GitHub repository, for example `rideloop-garage`.
2. Upload these files to the repo root:
   - `index.html`
   - `manifest.json`
   - `sw.js`
   - `.nojekyll`
   - `README.md`
3. In GitHub, open Settings > Pages.
4. Set Source to `Deploy from a branch`.
5. Choose the default branch and `/root`.
6. Open the GitHub Pages URL from your phone.
