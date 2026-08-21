# DailyDo 🌱

A premium, single-file habit tracker with a cozy "digital garden" twist. Grow plants and companions as you complete habits.

## Features
- **Gardens** — habits grow through 6 stages (Seed → Rare Bloom) with 8 companions
- **Gamification** — XP, levels, streaks, coins, achievements
- **Daily reward** — claim a growing 7-day coin reward
- **Sounds & haptics** — Web Audio synth + vibration (toggleable)
- **Reminders** — browser notifications for due habits
- **Seasonal shop** — rotating items + weekly spotlight
- **Consistency heatmap** — your last 28 days
- **Share cards** — generate & download progress cards
- **Premium** ($3.99/mo) — unlocks color themes, exclusive skins & plants

## 🚀 Run it locally

This is a **single self-contained file** — no build step, no dependencies, no server needed.

### Option A — just open it (easiest)
Double-click `index.html` (or right-click → Open With → your browser).

> ⚠️ Reminders may be restricted for `file://` pages in some browsers. For full functionality, use Option B or C.

### Option B — run a tiny local server (recommended)
With **Python**:
```bash
cd DailyDo
python3 -m http.server 8000
```
Then open http://localhost:8000

With **Node**:
```bash
cd DailyDo
npx serve .
```

### Option C — preview via VS Code
Install the **Live Server** extension, right-click `index.html`, and choose *Open with Live Server*.

## 💾 Data
Everything (habits, XP, coins, purchases, settings) is saved **locally in your browser** via `localStorage`. Nothing is uploaded anywhere. Clear your site data to reset.

## 📁 Project structure
```
DailyDo/
└── index.html   ← the entire app (HTML + CSS + JS, single file)
```