# Rohith Thiruvalluru — Portfolio

Static site, ready for GitHub Pages. Everything is self-contained in this folder.

## Files
- `index.html` — the site
- `support.js`, `image-slot.js` — runtime (must stay next to index.html)
- `assets/logos/` — logos
- `.image-slots.state.json` — dropped images (portrait, etc.)
- `Rohith-Thiruvalluru-Resume.pdf` — linked from the Résumé button
- `.nojekyll` — tells GitHub Pages to serve every file as-is (keep it)

## Deploy to GitHub Pages

### Option A — user site (rhithnc.github.io)
1. Create a repo named exactly `rhithnc.github.io`.
2. Upload the **contents** of this folder (not the folder itself) to the repo root.
3. Repo → Settings → Pages → Source: **Deploy from a branch**, branch `main`, folder `/ (root)`.
4. Live in ~1 min at `https://rhithnc.github.io`.

### Option B — project site
1. Push these files to any repo (e.g. `portfolio`).
2. Settings → Pages → branch `main`, `/ (root)`.
3. Live at `https://<username>.github.io/portfolio/`.

## Notes
- Requires internet (loads Google Fonts). No build step, no server.
- Keep all files in the same folder relative to each other.
- The dropped portrait/logos load from `.image-slots.state.json`; the `.nojekyll` file is what lets GitHub Pages serve it.
