# FIRE STRIKE 3D — Game Package

## Package Contents
- `index.html` — Complete 3D Battle Royale (30 players) & 4v4 Clash Squad game
- `manifest.json` — App manifest for PWA / Android APK wrapping
- `package.json` — Project metadata & local serve script
- `assets/logo.png` — Game icon / logo
- `assets/feature_br.png` — Battle Royale feature banner
- `assets/feature_cs.png` — Clash Squad feature banner

## How to Run
1. Extract this ZIP folder.
2. Open `index.html` in Chrome/Edge, or run `npx serve .` in the folder.

## Convert to Android APK
- **PWABuilder**: Host the extracted folder on HTTPS (e.g. GitHub Pages / Netlify / Vercel) and paste the URL into pwabuilder.com to export an Android `.apk`/`.aab`.
- **Capacitor**: Run `npm init -y && npm i @capacitor/core @capacitor/cli @capacitor/android`, set `webDir: "."`, and run `npx cap add android && npx cap open android` in Android Studio.
