# Var School — Application (Static Build)

A front-end **static web application** for Var School.

This repository contains a production build in the `dist/` directory, ready to serve on any static host (GitHub Pages, Netlify, Vercel, Nginx, Apache, S3). If you only see a `dist/` folder (no `src/`), this repo is the **built output**.

---

## Quick Start (run locally)

### Option A — Node (recommended)
```bash
# one-time
npm i -g serve

# from repo root (where the dist folder is)
serve -s dist -l 5173
# open http://localhost:5173
```

### Option B — Python (often preinstalled)
```bash
python -m http.server 5173 -d dist
# open http://localhost:5173
```

### Option C — VS Code Live Server
1. Install the **Live Server** extension.
2. Right-click `dist/index.html` → **Open with Live Server**.

> Windows tip (paths with spaces/Vietnamese): wrap the path in quotes, e.g.  
> `cd "C:\Users\...\dist - Phần mềm Var School\dist"`

---

## Deploy

### GitHub Pages (from `dist/`)
1. In GitHub: **Settings → Pages**.
2. **Source**: `GitHub Actions`.
3. Add the workflow below at `.github/workflows/pages.yml` and push to `main`.

```yaml
name: Deploy static site to Pages
on:
  push:
    branches: [ main ]
permissions:
  contents: read
  pages: write
  id-token: write
jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/configure-pages@v4
      - uses: actions/upload-pages-artifact@v3
        with:
          path: ./dist
      - uses: actions/deploy-pages@v4
```

After the workflow finishes, the site will be live at the URL shown in **Settings → Pages**.

### Netlify
- Drag-and-drop the `dist/` folder to Netlify, **or** connect the repo and set **Publish directory** = `dist`.

### Vercel
- Import the repo → **Framework Preset** = **Other**, **Output Directory** = `dist`.

---

## Updating the App
When you have a new build from your source project:
1. Replace this repo’s `dist/` with the new build.
2. Commit & push to `main`.
3. Hosting (Pages/Netlify/Vercel) will re-deploy automatically.

---

## Project Structure
```
repo-root/
├─ dist/                 # production build (deploy this)
│  ├─ assets/            # JS/CSS/images
│  └─ index.html
└─ README.md
```

---

## SPA Routing (optional)
If this is a single-page app with client-side routing:
- **GitHub Pages:** add a `404.html` that mirrors `index.html` (fallback).
- **Netlify:** add a `_redirects` file in `dist/` with:
  ```
  /*  /index.html  200
  ```
- **Vercel:** add `vercel.json` with rewrites to `/index.html` if needed.

---

## Large Files Note
GitHub blocks files **> 100 MB** on normal pushes. For big binaries (videos, archives, installers), use **Git LFS** or host them elsewhere and reference via CDN.
