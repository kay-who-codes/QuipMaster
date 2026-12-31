# 💬 QuipMaster

A party game for 2–8 players. A prompt appears, everyone shouts out a funny answer, and one person picks the winner. Play on one shared phone, or online with everyone on their own device.

> **▶️ Play it live:** click the **Pages** link in this repo's description — no install, no build, works in any modern browser.

## How a round works

1. **Read the prompt** — e.g. *"The worst thing to hear from your barber"*
2. **Everyone answers out loud**
3. **The judge taps the winner** — the judge rotates each round in seat order

Most points after the last round wins. 🏆

## Features

- **2–8 players**, custom names, 1–50 rounds
- **Selectable prompt packs** — loaded from `Assets/prompts.json`, with a small built-in fallback if the file is missing
- **Two play modes**
  - 📱 **One phone** — pass the device around the table (works fully offline, including from the hosted page)
  - 🌐 **Online** — everyone on their own phone, synced live via Firebase Realtime Database
- **Online rooms** with short room codes, shareable invite links, and QR codes
- **Rotating judge** — seat order determines who judges each round
- **Live scores** synced across all connected devices
- **No-winner / skip / undo** controls (undo and finish are host-only online)
- **Dark/light theme** with system-preference detection and manual toggle
- **Sound effects** (toggleable)
- **Hold-to-repeat steppers** for player/round counts
- **Animated depth-of-field background** that respects `prefers-reduced-motion`
- **Accessible** — live regions for status and prompts, ARIA labels on controls, keyboard-operable steppers

## Playing the hosted app

The app is deployed via **GitHub Pages**. The **Pages** link in the repo description opens the live version directly — nothing to download.

- **One-phone mode** works immediately on the hosted page, offline included (the page and its assets are served over HTTPS, so caching works).
- **Online mode** works too, *provided* the Firebase config below has been filled in. The hosted page is already on HTTPS, which is exactly what Firebase anonymous auth and Realtime Database expect — no extra hosting setup needed.

### Files in this repo

| File | Purpose |
| --- | --- |
| `index.html` | The entire app — markup, styles, and logic (this is what GitHub Pages serves) |
| `Assets/prompts.json` | Prompt packs: `{ "Pack Name": ["prompt 1", ...] }` |
| `Assets/click.mp3` | Click sound effect |
| `qrcode.js` | QR code library (must sit beside `index.html` in the repo root) |

If `Assets/prompts.json` can't be loaded, the app falls back to a small built-in pack and shows a status message. If `qrcode.js` is missing, the QR area is hidden and you can still copy the invite link.

## Online play setup (Firebase)

Online mode uses **Firebase Realtime Database** (free Spark plan). One-phone mode never touches Firebase.

1. Go to [console.firebase.google.com](https://console.firebase.google.com) → **Add project** → **Build → Realtime Database → Create database**.
2. **Build → Authentication → Sign-in method** → enable **Anonymous**.
3. **Project settings → Your apps → Web (</>)** → copy the config values into the `FIREBASE_CONFIG` object near the bottom of the `<script>` in `index.html`:

   ```js
   const FIREBASE_CONFIG = {
     apiKey: 'YOUR_API_KEY',
     authDomain: 'YOUR_PROJECT.firebaseapp.com',
     databaseURL: 'https://YOUR_PROJECT-default-rtdb.firebaseio.com',
     projectId: 'YOUR_PROJECT',
     appId: 'YOUR_APP_ID'
   };
