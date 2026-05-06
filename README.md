# MeasureLog PWA

On-site measurement logger for flooring professionals. Works offline, installs to your phone home screen.

## Files
- `index.html` — the full app
- `manifest.json` — PWA config
- `sw.js` — service worker (enables offline use)
- `icons/` — add icon-192.png and icon-512.png here

## How to deploy (free, 2 minutes)

### Option A — Netlify Drop (easiest, no account needed)
1. Go to https://app.netlify.com/drop
2. Drag the entire `measure-app` folder onto the page
3. Netlify gives you a live URL like `https://happy-name-123.netlify.app`
4. Open that URL on your phone

### Option B — GitHub Pages
1. Create a free GitHub account at github.com
2. New repo → upload all files → Settings → Pages → deploy from main branch
3. Your URL: `https://yourusername.github.io/measure-app`

## Install to iPhone home screen
1. Open your URL in Safari
2. Tap the Share button (box with arrow)
3. Tap "Add to Home Screen"
4. Tap "Add" — done! Opens fullscreen like a native app.

## Install to Android home screen
1. Open your URL in Chrome
2. Tap the 3-dot menu
3. Tap "Add to Home Screen" or "Install App"
4. Done!

## Works offline
Once installed, the app works with no internet connection.
