<div align="center">

# 🧱 BRICK HABITS

### One habit. 21 days. Then one more.

A deliberately minimal habit builder. You don't build ten habits today.<br>
You build **one**, keep showing up, and add the next brick every 21 days.

![Built with](https://img.shields.io/badge/built%20with-HTML%20%2F%20CSS%20%2F%20JS-1F2340?style=for-the-badge&labelColor=F7D257)
![No dependencies](https://img.shields.io/badge/dependencies-0-1F2340?style=for-the-badge&labelColor=6FE8B4)
![PWA](https://img.shields.io/badge/PWA-installable-1F2340?style=for-the-badge&labelColor=A8A4FF)
![No backend](https://img.shields.io/badge/backend-none-1F2340?style=for-the-badge&labelColor=FF8F7A)

<br>

<img src="docs/04-home.png" alt="Brick Habits home screen on desktop" width="760">

</div>

---

## The idea

Most habit trackers hand you a blank list and let you add twenty goals on day one. By day nine, most people are gone.

Brick Habits flips that. The rules are tiny and strict:

| Days | Habits you do every day |
|---|---|
| 1 – 21 | Habit 1 |
| 22 – 42 | Habit 1 + Habit 2 |
| 43 – 63 | Habit 1 + Habit 2 + Habit 3 |
| 64 – 84 | Habit 1 + Habit 2 + Habit 3 + Habit 4 |
| … | one more brick every 21 days, forever |

1. You start with **one** habit.
2. You can't add another until the 21 days are up.
3. When they are, adding the next habit is **mandatory**.
4. Old habits never expire. They keep going alongside the new one.

No streak penalties, no resets, no guilt. A missed day just stays empty.

---

## A tour of the UI

### 1. Intro

First-time visitors see four short steps and one button: **LET'S BUILD.** This screen only appears once. The **?** button in the header reopens the rules any time without touching your progress.

<div align="center">
<img src="docs/01-intro.png" alt="Intro screen" width="640">
</div>

### 2. Your first habit

One question, one field. No categories, no schedules, no settings. The button stays disabled until you type something.

<div align="center">
<img src="docs/02-first-habit.png" alt="Create first habit screen" width="640">
</div>

### 3. Day one

The home screen is the whole app.

<div align="center">
<img src="docs/03-day-one.png" alt="Home screen on day 1" width="640">
</div>

| Part | What it does |
|---|---|
| **DAY X OF 21** | Where you are in the current cycle, with today's date above it. |
| **Brick bar** | 21 blocks, one per day. Purple means every habit was done that day, empty means missed, yellow is today. |
| **Motivation line** | One short line that changes as the cycle moves along. |
| **Habit card** | Numbered badge, name, day count, and **Mark done**. |
| **↶ Undo** | After you mark a habit done, only this button remains. Tap it to take it back. |
| **✎** | Rename a habit if you made a typo. |
| **Heatmap** | 21 cells per habit, grouped in weeks. A ✓ means done, a dashed cell is upcoming, and a thick outline is today. |
| **Earlier blocks** | Past 21-day blocks collapse into compact rows with a score like `19/21`. |

### 4. Several habits, real history

Every habit has its own heatmap and its own 21-day blocks. Habit 2 starts on day 22 and has its own block, while Habit 1 moves on to its second block and keeps its history.

<div align="center">
<img src="docs/04-home.png" alt="Home with three habits and history" width="760">
</div>

### 5. The 21st day

Complete the 21st day and a dialog opens. You can't dismiss it. You add the next habit to continue, and every earlier habit carries on. A tiny "I tapped by mistake" link lets you undo.

<div align="center">
<img src="docs/05-next-habit.png" alt="Next habit dialog" width="640">
</div>

### 6. The rules, any time

The **?** button explains the whole system without affecting your data.

<div align="center">
<img src="docs/08-rules.png" alt="Rules dialog" width="640">
</div>

### 7. Mobile

The layout is built to feel as good on a phone as on a desktop. The 21 cells wrap into three rows of seven, buttons are thumb-sized, and the card header stays on one line.

<div align="center">
<img src="docs/06-mobile-home.png" alt="Mobile home" width="300">
&nbsp;&nbsp;&nbsp;
<img src="docs/07-mobile-intro.png" alt="Mobile intro" width="300">
</div>

---

## Features

**Core**
- Real calendar dates, so the cycle never waits for you to open the app.
- One completion per habit per day, with undo for today.
- Mandatory next-habit step after day 21.
- A missed day never resets or extends anything. You can add the next habit on calendar day 22 regardless.

**Quality of life**
- 🩹 **Fix a wrong tap:** tap *yesterday's* cell (dashed border) to mark or unmark it. Older days stay locked.
- ✎ **Rename** a habit.
- 🔇 **Sound toggle:** a soft chime on tap, with a mute button in the header (it remembers your choice).
- 🗂️ **Collapsible history:** old blocks stay tucked away so the page stays short.
- 🪟 **Two tabs open?** Changes sync between tabs instantly.
- 📱 **Installable PWA:** add it to your home screen and use it offline.

**Privacy**
- No login, no accounts, no backend, no tracking.
- Everything is stored in your browser's `localStorage`. It's not synced across devices.

---

## Design

Brick Habits shares its look with **Brickday** and **Brick Notes**: soft wave background, thick ink borders, hard offset shadows, and slightly lopsided corners.

| Token | Colour | Used for |
|---|---|---|
| Ink | `#1F2340` | Text, borders, shadows |
| Page | `#D3EAFF` | Background |
| Purple | `#A8A4FF` | Habit 1, completed days in the brick bar |
| Mint | `#6FE8B4` | Habit 2, the logo accent |
| Coral | `#FF8F7A` | Habit 3 |
| Yellow | `#F7D257` | Today, primary buttons, highlights |

Typeface: **Bricolage Grotesque** (400 / 600 / 800). Habit colours cycle purple → mint → coral → yellow.

Accessibility: keyboard-friendly controls, visible focus rings, ARIA labels on icon buttons and the progress bar, and `prefers-reduced-motion` support.

---

## How it works under the hood

Everything is derived from dates, so there are no counters that can drift out of sync.

```json
{
  "v": 1,
  "onboarded": true,
  "habits": [
    { "id": "k3f9a", "name": "Solve 5 DSA problems", "start": "2026-10-14" }
  ],
  "done": {
    "k3f9a": ["2026-10-14", "2026-10-15", "2026-10-17"]
  }
}
```

Stored under the key `brickhabits:v1`.

- **Current day:** `days between newest habit's start and today + 1`
- **Cycle finished:** day 21 completed (every started habit done), or day 22 or later with no habit queued
- **Blocks:** `floor(days since start / 21)`, and each block is exactly 21 cells
- **Dates:** plain `YYYY-MM-DD` strings, with day maths done in UTC so daylight-saving changes can't shift a day
- **Bad data:** malformed or missing storage is handled safely, and a corrupt copy is kept under `brickhabits:v1:corrupt`

---

## Run it

No build step, no install.

```bash
# any static server works
npx serve .
# or
python3 -m http.server 8000
```

Then open `http://localhost:8000`.

> Opening `index.html` directly from disk works for the app itself. The service worker (offline mode) needs `http://` or `https://`.

## Deploy to GitHub Pages

1. Put all the files below in your repo (root or a folder).
2. **Settings → Pages →** deploy from your branch.
3. Open `https://<you>.github.io/<repo>/`. All paths are relative, so project sub-paths work.
4. On your phone, choose **Add to Home Screen**.

```
.
├── index.html               # the entire app (HTML + CSS + JS)
├── manifest.webmanifest     # PWA manifest
├── sw.js                    # offline cache
├── icon-192.png
├── icon-512.png
├── icon-maskable-512.png
├── apple-touch-icon.png
├── docs/                    # README screenshots
└── README.md
```

To ship an update, change the `CACHE` version name in `sw.js` (for example `brick-habits-v2`).

---

## What it will never have

Categories, templates, XP, coins, streak penalties, leaderboards, reminders, accounts, cloud sync, analytics dashboards.

The simplicity is the product.

---

<div align="center">

**You don't need ten habits today. You need one, and to keep showing up.**

Part of the BRICK family · [Brickday & Brick Notes](https://sadique010.github.io/Brick) · **Brick Habits**

</div>
