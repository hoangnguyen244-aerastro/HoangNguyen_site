# Hoang Nguyen — Art, Graphics & Research

Personal portfolio combining game art, technical art, computer graphics and academic research. The site uses plain HTML, CSS and JavaScript with local WebP assets. No dependencies or build step are needed.

## Edit the site
- `index.html` — biography, research, timeline and contact information.
- `style.css` — layout, colors, typography and responsive design.
- `app.js` — project gallery, filters, artwork dialog and illustrative Haar wavelet visualization.
- `assets/` — optimized original portfolio artwork and portrait.

To preview locally:
```sh
python -m http.server 8000
```
Open `http://localhost:8000`.

## Free hosting
### GitHub Pages
In Settings → Pages, select **Deploy from a branch**, `main`, `/ (root)`, then Save. The expected project URL is `https://hoangnguyen244-aerastro.github.io/HoangNguyen_site/`. Subsequent changes to `main` are deployed automatically.

### Cloudflare Pages (optional short subdomain)
Connect this repository using Cloudflare Pages Git integration and choose a unique project name (e.g. `hoang-nguyen`, if available). Production branch: `main`. Framework preset: None. Build command: leave blank. Build output directory: `.`. Cloudflare assigns the project a free `pages.dev` subdomain; HTTPS and automatic updates are included.

## Content
The academic record and portfolio links refer to Hoang Nguyen's original work and public ORCID profile. The wavelet diagram is an illustrative demonstration, not experimental thesis results. Rights to artwork and project imagery remain with their respective owners; repository publication does not grant third-party reuse rights.
