# sofialobynicheva.com

Personal engineering portfolio for Sofia Lobynicheva — robotics, embedded hardware, thrust-vector rocketry, off-grid solar power, and CAD.

Live site: **[sofialobynicheva.com](https://sofialobynicheva.com)**

## Structure

- `index.html` — Single-file static site with interactive 3D hexapod wireframe hero (Canvas 2D), category filters, and keyboard/touch lightbox.
- `model/hexapod-wire.json` — Projected wireframe edges exported from the Fusion 360 hexapod assembly.
- `img/` — WebP project photos, lightweight thumbnails (`*-thumb.webp`), transcoded MP4 demos with posters, and Open Graph preview card (`og-card.png`).
- `404.html`, `favicon.svg`, `robots.txt`, `sitemap.xml`, `CNAME`, `.nojekyll` — GitHub Pages configuration and metadata.

## Local preview

```bash
python3 -m http.server 8000
```

Then open `http://127.0.0.1:8000/`.
