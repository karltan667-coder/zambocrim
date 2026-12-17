Zamboanga Peninsula Criminological Research Repository — iPad & Cross-Device PWA
=================================================================================

Included files:
- index.html                      Main offline-capable Progressive Web App (IndexedDB + JSON/CSV + OpenAlex Sync)
- manifest.json                   Web App Manifest (standalone mode for iPadOS, iOS, Android, and Desktop)
- sw.js                           Service Worker for offline app-shell caching
- icons/apple-touch-icon-152.png  iPad / iPad Air / iPad mini Home Screen icon
- icons/apple-touch-icon-167.png  iPad Pro Home Screen icon
- icons/apple-touch-icon-180.png  iOS / iPadOS default Home Screen icon
- icons/icon-192.png              Android / Desktop PWA icon
- icons/icon-512.png              High-resolution PWA icon

Step 1: Host on HTTPS (Free, 1 minute — required for iPad Home Screen install)
------------------------------------------------------------------------------
Option A — Netlify Drop (fastest, no coding):
  1. Unzip this folder on your computer or iPad (Files app).
  2. Open https://app.netlify.com/drop in a browser.
  3. Drag and drop the unzipped folder onto the page to get a permanent HTTPS URL.

Option B — GitHub Pages (free):
  1. Create a GitHub repository and upload all files (keeping the icons/ folder).
  2. Go to Settings > Pages > Deploy from branch (main / root).

Step 2: Install on your iPad (iPadOS Safari)
--------------------------------------------
1. Open your hosted HTTPS link in Safari on your iPad.
2. Tap the Share icon (square with an upward arrow) in the top-right address bar.
3. Scroll down the menu and tap "Add to Home Screen".
4. Confirm the name ("ZamboCrim") and tap "Add".
5. Launch the ZamboCrim icon from your iPad Home Screen — it opens full-screen,
   works offline, and keeps its own persistent IndexedDB database on your iPad.

Tip: Use the Export JSON or Export CSV buttons periodically to back up your
additions and notes to iPad Files / iCloud Drive, and Import JSON/CSV to restore
or sync across devices.
