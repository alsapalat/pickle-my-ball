# 🥒 Pickle My Ball

A phone-first pickleball scoreboard with guided rules for beginners. One HTML file. No build step.

**Live demo:** https://alsapalat.github.io/pickle-my-ball/

## Features

- Singles (1v1) and Doubles (2v2)
- Single-elimination Tournament mode (4/8/16 players, single game or best-of-3, manual or random seeding) with a visual bracket, auto-advancing winners, forfeit/withdraw, and a declared champion
- Side-out scoring (traditional) or Rally scoring
- Named-player serve coaching (who serves, from which side, what to call)
- Server-swap "switch sides!" hint
- Big tappable score panels, score-flip animation, confetti on win
- Sound effects + haptic vibration (toggleable)
- Light / dark theme
- Optimized landscape layout
- Match history (last 30 games) — all stored in `localStorage`
- Auto-resume in-progress games

## Run locally

Just open `index.html` in a browser, or serve it:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Deploy

Push to `main` and enable GitHub Pages (Settings → Pages → Source: `main` / `/ (root)`).
