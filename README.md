# Strokes Gained — Round Logger (installable web app)

Same logger, same strokes-gained math — but this version stores your rounds in
real browser storage, so closing it never loses data, and it works offline once
installed. Your bag, scratch offsets, and rounds all persist on the device.

## Files
- `index.html` – the app shell
- `app.js` – the whole app (React bundled in; no internet needed after first load)
- `sw.js` – service worker for offline use
- `manifest.webmanifest`, `icon-192.png`, `icon-512.png` – home-screen install

Keep all files together in one folder.

## Put it online (pick one — all free, all give HTTPS)

**Netlify Drop (easiest, ~1 min)**
1. Go to app.netlify.com/drop
2. Drag this whole folder onto the page.
3. It returns a URL like `your-site.netlify.app`. Open it on your phone.

**GitHub Pages**
1. Make a repo, upload these files to the root.
2. Settings → Pages → Source: `main` branch, `/root` → Save.
3. Open the `username.github.io/repo` URL it gives you.

**Vercel**
1. Drag the folder into a new project at vercel.com/new, or `npx vercel` from this folder.
2. Open the deployed URL.

## Install on your phone (Add to Home Screen)
- **iPhone (Safari):** open the URL → Share → Add to Home Screen.
- **Android (Chrome):** open the URL → menu (⋮) → Install app / Add to Home Screen.

It now opens full-screen like a normal app, works offline, and keeps your rounds.

## Good to know
- Data is stored **locally on that device/browser**. It is not synced across phones,
  and clearing browser data or "website data" for the site will erase it.
- For a permanent backup, use **Export CSV** in the app and paste into the
  Strokes Gained Tracker spreadsheet now and then.
- To update the app later, replace these files and bump the cache name in `sw.js`
  (e.g. `sg-logger-v2`) so phones pick up the new version.
