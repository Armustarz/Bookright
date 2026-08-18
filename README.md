# Bookright Limited — Website

This folder is a ready-to-deploy static build of the Bookright Limited website
(React + Vite, pre-built to plain HTML/CSS/JS). No build step is required —
you can push these files straight to GitHub and turn on Pages.

## Deploy to GitHub Pages (user/org site)

Because this will be served at `https://<your-username>.github.io` (root
domain), the repository **must be named exactly**:

```
<your-username>.github.io
```

Steps:

1. Create a new GitHub repository named `<your-username>.github.io`
   (public, no README/gitignore needed — this folder already has everything).

2. From inside this folder, run:

   ```bash
   git init
   git add .
   git commit -m "Initial deploy: Bookright Limited site"
   git branch -M main
   git remote add origin https://github.com/<your-username>/<your-username>.github.io.git
   git push -u origin main
   ```

3. On GitHub: go to the repo → **Settings → Pages** → under "Build and
   deployment", set **Source** to `Deploy from a branch`, branch `main`,
   folder `/ (root)`. Save.

4. Wait 1–2 minutes, then visit `https://<your-username>.github.io`.

## What's included

- `index.html` — entry point, loads the compiled app bundle
- `assets/` — compiled JS and CSS bundle
- `logo.png`, `hero-image.jpg`, etc. — site images, referenced at the root
  path (e.g. `/logo.png`), which works because this is a root-domain site
- `404.html` — GitHub Pages fallback so that direct links/refreshes to
  `/about`, `/services`, `/contact` don't 404 (GitHub Pages has no
  server-side rewrites, so this redirects deep links back through
  `index.html` and React Router restores the correct page)

## Updating the site later

If you make changes to the original source project (the React/TypeScript
version with `src/`, `vite.config.ts`, etc.), rebuild it with:

```bash
npm install
npm run build
```

Then copy the contents of the generated `dist/` folder over these files
(keeping `404.html`, which isn't part of the Vite build) and push again.
