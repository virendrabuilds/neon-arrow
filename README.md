# NEON ARROW 🎮

Fast-paced neon arcade shooter. Dodge, shoot, survive the waves!

**Play Online:** https://virendrabuilds.github.io/neon-arrow/
**Author:** [@virendrabuilds](https://github.com/virendrabuilds)

---

## 🚀 Quick Deploy to GitHub Pages

### Option 1: Web Upload (Easiest)
1. Create new repo at **github.com/new** → name it `neon-arrow` → Public
2. Go to repo → **Add file → Upload files** → drag entire `neon-arrow-deploy` folder contents
3. Commit → **Settings → Pages** → Source: "Deploy from a branch" → Branch: `main` → `/ (root)`
4. Wait ~1 minute → Live at `https://virendrabuilds.github.io/neon-arrow/`

### Option 2: Command Line
```bash
# In the neon-arrow-deploy folder
git init
git add .
git commit -m "Initial commit: NEON ARROW"
git branch -M main
git remote add origin https://github.com/virendrabuilds/neon-arrow.git
git push -u origin main
```
Then enable Pages in Settings (same as step 3 above).

---

## 📱 PWA Features
- **Installable** — "Add to Home Screen" on mobile/desktop
- **Offline play** — Service worker caches everything
- **Fullscreen** — No browser UI when installed
- **Landscape lock** — Optimal for gameplay

---

## 🎮 Controls
| Key | Action |
|-----|--------|
| ← / A | Move Left |
| → / D | Move Right |
| Space | Shoot |
| P | Pause |

**Touch:** Drag to move — auto-shoots while touching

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

---

## 💬 Feedback & Comments
Got suggestions, bug reports, or want to see a feature? 
- 🌐 Open an [issue](https://github.com/virendrabuilds/neon-arrow/issues) on GitHub
- 💌 Or reply directly in the repo discussions
- ✏️ Want to help? Fork the repo, make changes, and submit a PR!

Your input helps make NEON ARROW better for everyone.


Got suggestions, bug reports, or want to see a feature? 
- 🌐 Open an [issue](https://github.com/virendrabuilds/neon-arrow/issues) on GitHub
- 💌 Or reply directly in the repo discussions
- ✏️ Want to help? Fork the repo, make changes, and submit a PR!

Your input helps make NEON ARROW better for everyone.
