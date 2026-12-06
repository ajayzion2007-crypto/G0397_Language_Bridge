# Language Bridge (`G0397`)

> **LEARN WORDS. BUILD BRIDGES.**

**Genre:** Educational  
**Difficulty:** Easy  
**Live Game URL:** [https://ajayzion2007-crypto.github.io/G0397_Language_Bridge/](https://ajayzion2007-crypto.github.io/G0397_Language_Bridge/)  
**GitHub Repository:** [https://github.com/ajayzion2007-crypto/G0397_Language_Bridge](https://github.com/ajayzion2007-crypto/G0397_Language_Bridge)

---

## Description

Embark on an island-hopping English ↔ Tamil vocabulary adventure! Translate common words accurately across 10 themed stages to activate floating bridge planks and guide your explorer across shimmering rivers to the Golden Island.

---

## Screenshots

The welcome page features an interactive custom SVG preview and theme tailored to **Language Bridge**, transitioning directly into the 60 FPS HTML5 Canvas arena.

---

## Features

- 10 themed vocabulary stages (Greetings, Nature, Numbers, Family, Food, Animals, Colors, Actions, Places, Mastery)
- Bidirectional English-to-Tamil and Tamil-to-English questions
- Animated river & floating bridge construction with heart system
- Automatic localStorage stage progress & high score persistence

---

## Gameplay Instructions

Read the source word in English or Tamil and choose the matching translation. Each correct answer activates a floating bridge plank and advances your explorer across the river.

## Controls

| Input | Action |
|-------|--------|
| `Mouse Click / 1-4` | Select translation option |
| `Enter` | Submit selected answer |
| `Space` | Continue to next bridge plank |

---

## Technologies Used

- **HTML5 & HTML5 Canvas**
- **CSS3** (Custom theme, animations, responsive layout)
- **Vanilla JavaScript (ES6+)**
- **Web Audio API** (Procedural sound effects)
- **localStorage** (Persistent high scores and progress)

---

## Project Folder Structure

```text
G0397_Language_Bridge/
├── index.html
├── README.md
├── LICENSE
├── .gitignore
├── assets/
│   └── icons/
│       └── gamehub.svg
├── css/
│   ├── common.css
│   └── style.css
├── js/
│   ├── common.js
│   └── game.js
├── docs/
│   ├── GAMEPLAY.md
│   └── DEVELOPMENT.md
└── .github/
    └── workflows/
        └── deploy.yml
```

---

## Installation & Local Setup

1. Clone this repository:
   ```bash
   git clone https://github.com/ajayzion2007-crypto/G0397_Language_Bridge.git
   cd G0397_Language_Bridge
   ```
2. Start a local static server (or use **VS Code Live Server**):
   ```bash
   python -m http.server 5500
   ```
3. Open `http://localhost:5500/` in your browser.

---

## GitHub Pages Deployment

This repository deploys automatically via GitHub Actions (`.github/workflows/deploy.yml`) on every push to `main` (and supports manual `workflow_dispatch`).

---

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/improvement`)
3. Commit your changes and open a Pull Request

## Credits

Developed by **Team T113**. Licensed under the [MIT License](./LICENSE).

---

## Automated Smoke Test & Scripts

- Start local server: `npm start` (or `python -m http.server 5500`)
- Run standalone smoke test: `npm test`
- Press `Escape` or `P` anytime during gameplay to pause/resume (auto-pauses when switching browser tabs).
