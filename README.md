# Libration Systems Management - Landing Page

A single-page static site for Libration Systems Management, Inc. Built as plain HTML, CSS, and JavaScript with no build step, so it deploys straight to GitHub Pages.

## Structure

```
lsm-site/
  index.html        the whole page (CSS and JS are inline)
  .nojekyll         tells GitHub Pages to serve files as-is
  assets/
    logo.png        navbar and footer logo
    favicon.png     browser tab icon
    hero.mp4        hero background video
    bob-all.jpg     Break-Out Boxes (capabilities)
    cables.jpg      flight harnesses (capabilities)
    board.jpg       PCB (capabilities)
    jwst.png        mission patch
    icesat2.png     mission patch
    pace.png        mission patch
```

All asset paths are relative (`assets/...`), so the page works locally and on any host.

## Deploy to GitHub Pages

1. Create a new repository on GitHub (for example `lsm-site`).
2. Upload everything in this folder to the repo root. Either:
   - Drag the files into the GitHub web uploader, or
   - Use git from this folder:
     ```bash
     git init
     git add .
     git commit -m "Initial landing page"
     git branch -M main
     git remote add origin https://github.com/YOUR-USERNAME/lsm-site.git
     git push -u origin main
     ```
3. In the repo: **Settings -> Pages**.
4. Under **Build and deployment**, set **Source** to *Deploy from a branch*, branch **main**, folder **/ (root)**, then **Save**.
5. Wait about a minute. Your site is live at `https://YOUR-USERNAME.github.io/lsm-site/`.

## Custom domain (optional)

In **Settings -> Pages -> Custom domain**, enter your domain (for example `librationsystems.com`), then add the DNS records GitHub shows you at your registrar. GitHub will create a `CNAME` file in the repo automatically.

## Notes

- Fonts (Google Fonts) and icons (Font Awesome) load from public CDNs, so the live site needs an internet connection to render them. The layout still works if a CDN is blocked; only the icon glyphs and exact fonts would fall back.
- The hero video is about 4 MB. GitHub Pages serves it fine. If you want faster first paint, compress it or add a poster image.
- To edit text or images, open `index.html` or swap files in `assets/` keeping the same names.
