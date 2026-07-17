# 🏛️ Temple Dash — Infinite Runner Game

**Temple Dash** is a fast-paced, browser-based infinite runner game built entirely in a single HTML file. Navigate a daring adventurer through an endless ancient temple, dodging obstacles, collecting coins, and chasing the high score.

No frameworks. No build tools. No dependencies. Just vanilla HTML, CSS, and JavaScript — all in one file.

---

## 🎮 Gameplay

- **Run endlessly** through a procedurally generated temple corridor
- **Dodge obstacles** — stone pillars, flame traps, and crumbling blocks
- **Collect coins** to boost your score
- **Survive as long as you can** — the temple gets faster as you go
- **Compete on the leaderboard** — your high score is saved locally

**Controls:**

| Platform | Action |
|----------|--------|
| 🖥️ Desktop | ← → Arrow Keys or A / D to steer |
| 📱 Mobile | Tap left / right side of screen |
| ⌨️ Space / Up | Jump (where applicable) |

---

## ✨ Features

- **Single-file architecture** — zero dependencies, instant load
- **Procedural generation** — every run is unique
- **Responsive** — plays beautifully on desktop, tablet, and mobile
- **Touch-optimized** — tap controls with on-screen hint
- **Progressive difficulty** — speed ramps as your run extends
- **Local high-score persistence** via `localStorage`
- **Loading, Menu, and Game Over screens** with polished transitions
- **Vignette effect** and dynamic HUD for immersive feel
- **Accessibility** — respects `prefers-reduced-motion`

---

## 🚀 Quick Start

Just open the file in any modern browser:

```bash
# Clone the repo
git clone https://github.com/your-username/omniroute-demo.git

# Open the game
cd omniroute-demo
start temple-dash.html
```

Or serve locally for best performance:

```bash
# Using Python
python -m http.server 8000
# Then open http://localhost:8000 in your browser

# Using Node.js
npx serve .
```

---

## 🧱 Tech Stack

| Layer | Technology |
|-------|-----------|
| Markup | HTML5 |
| Styling | CSS3 (custom properties, gradients, animations) |
| Logic | Vanilla JavaScript (Canvas API) |
| Storage | `localStorage` for high scores |
| Rendering | 2D Canvas with smooth 60fps loop |

---

## 📁 Project Structure

```
omniroute-demo/
├── temple-dash.html   # The entire game (1808 lines)
└── README.md          # This file
```

That's it. One file, one game.

---

## 🧑‍💻 Development

This game was built with Claude Code (Anthropic's CLI engineering agent) as a demonstration of single-shot, single-file game development. The entire game — graphics, physics, game loop, UI, and audio — was generated from a single prompt.

---

## 📄 License

MIT — use it, learn from it, remix it, ship it.

---

## 🤖 AI Prompt: Clone This App

Want to recreate a game like this using an AI coding assistant? Use the prompt below:

```
Create a complete infinite runner game in a single HTML file. The game should feature:

1. A 3D-perspective endless runner set in an ancient temple (Temple Run style)
2. A player character that runs forward automatically — the player steers left/right
3. Procedurally generated obstacles: pillars, flame traps, gap zones
4. Collectible coins scattered along the path
5. A scoring system: distance + coins collected
6. Increasing difficulty: speed gradually gets faster
7. Three screens: Loading (with spinner), Menu (with Play button), Game Over (with stats and restart)
8. Responsive design that works on desktop (arrow keys) and mobile (tap left/right)
9. HUD showing current score, coins, and distance
10. High score saved to localStorage
11. Polished visual style: gold/amber temple palette, stone textures, glow effects
12. Smooth animations and transitions between screens
13. Performance optimized for 60fps on modern browsers

Make it all fit in ONE self-contained HTML file — no external assets, libraries, or CDN links.
Write clean, well-commented code. Use Canvas 2D for rendering.
```

Paste this into your favorite AI coding tool (Claude Code, ChatGPT, etc.) to generate your own version in seconds.
