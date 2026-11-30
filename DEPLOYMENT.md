# Deployment

This site is a static GitHub Pages site. There is no server and no build step.

## Files

- `index.html` — the main page.
- `download.html` — the 5-second download page the Download buttons open.
- `public/macsploit-executor-hero.webp` — the hero image used by the README.
- `public/favicon.svg` — the browser tab icon.
- `README.md` — the full MacSploit article.
- `robots.txt`, `sitemap.xml` — search engine files.
- `LICENSE` — MIT licence.

## How to publish

1. Upload all files to the `main` branch of the repository, keeping the same folder layout (`public/` and `docs/` as folders, not flattened).
2. In the repository, go to Settings → Pages.
3. Under "Build and deployment", set Source to "Deploy from a branch", Branch to `main`, Folder to `/ (root)`, then Save.
4. The site goes live at `https://macspliot78.github.io/macsploit-executor.github.io/`. It can take a few minutes the first time.

## Updating

To update the page, replace `index.html` (and `README.md` if the article changed) on the `main` branch. GitHub Pages rebuilds automatically; the change is usually live within a minute or two. Do not rename `index.html` — GitHub Pages serves that file as the homepage.
