# DailyDo 🌱

A premium, single-file habit tracker with a cozy "digital garden" twist. Grow plants and companions as you complete habits — with Google Sign-In.

## Features
- **Google Sign-In** — each Google account gets its own saved garden
- **Switch / Sign out** — swap Google accounts right from your profile card
- **Gardens** — habits grow through 6 stages (Seed → Rare Bloom) with 8 companions
- **"Press me to complete"** — big labeled button on each habit
- **Weekly report** — last-7-days summary (done days, completions, XP, coins)
- **Daily reward** — claim a growing 7-day coin reward
- **8 full-screen color themes** — darker, distinct palettes, each with its own **Light / Auto / Dark** toggle (Premium for colors, free light/dark)
- **Sounds & haptics** — Web Audio synth + vibration (toggleable)
- **Reminders** — browser notifications for due habits
- **Seasonal shop** — rotating items + weekly spotlight
- **Consistency heatmap** — your last 28 days
- **Share cards** — generate & download progress cards

## 🚀 Run it locally

This is a **single self-contained file** — no build step or dependencies. Because it uses **Google Sign-In and browser notifications**, you **must serve it over a local server** (or HTTPS) — opening it directly via `file://` will block Google OAuth.

### Option A — Python
```bash
cd DailyDo
python3 -m http.server 8000
```
Then open **http://localhost:8000**

### Option B — Node
```bash
cd DailyDo
npx serve .
```

### Option C — VS Code
Install the **Live Server** extension, right-click `index.html`, and choose *Open with Live Server*.

### Before it works, you need a Google Client ID
The app loads `index.html` with your Google OAuth **Client ID** embedded. If yours isn't in the file (it shows `__CLIENT_ID__`), replace it:
1. Create an **OAuth 2.0 Client ID** (Web app) in the Google Cloud Console (APIs & Services → Credentials).
2. In `index.html`, find `const CLIENT_ID='...'` and paste your Client ID inside the quotes.
3. Add your local server origin (`http://localhost:8000`) to the client's **Authorized JavaScript origins** — otherwise Google shows an "Access blocked / no registered origin" error.

## 💾 Data
Everything (habits, XP, coins, purchases, settings) is saved **locally in your browser** via `localStorage`, keyed per Google account. Nothing is uploaded anywhere.

## 📁 Project structure
```
DailyDo/
└── index.html   ← the entire app (HTML + CSS + JS, single file)
```
