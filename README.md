# NEON ARROW 🎮

Fast-paced neon arcade shooter. Dodge, shoot, survive the waves!

**Play Online:** https://virendrabuilds.github.io/neon-arrow/ (after enabling GitHub Pages)

---

## 📱 PWA Features
**Installable** — "Add to Home Screen" on mobile/desktop

**Offline play** — Service worker caches everything

**Fullscreen** — No browser UI when installed

**Landscape lock** — Optimal for gameplay

---

## 🎮 Controls
| Key | Action |
|-----|--------|
| ← / A | Move Left |
| → / D | Move Right |
| Space | Shoot |
| P | Pause |

**Touch:** Drag to move, Auto shoot

---

## 🛠 Tech Stack
- Vanilla HTML5 Canvas + JS (no frameworks)
- Web Audio API (procedural sound effects)
- Service Worker + Manifest (PWA)
- GitHub Actions (auto-deploy)

---

## 📦 Project Structure
```
neon-arrow/
├── index.html        # Main game
├── manifest.json     # PWA manifest
├── sw.js             # Service worker
├── icon.svg          # Vector icon (source)
├── icon-*.png        # Generated PWA icons (72-512px)
├── .github/workflows/deploy.yml  # Auto-deploy
└── .gitignore
```

---

## 🎨 Generate Icons
Open `generate-icons.html` in browser → click button → downloads all PNG sizes → copy to repo root.

---

## 📄 License
MIT — Free to use, modify, distribute.

## 💬 Feedback & Comments
Got suggestions, bug reports, or want to see a feature? 
- 🌐 Open an [issue](https://github.com/virendrabuilds/neon-arrow/issues) on GitHub
- 💌 Or reply directly in the repo discussions
- ✏️ Want to help? Fork the repo, make changes, and submit a PR!

Your input helps make NEON ARROW better for everyone.
