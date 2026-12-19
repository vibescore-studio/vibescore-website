# vibescore-website

Website for [VibeScore.studio](https://vibescore.studio) (VIBESCORE P.S.A.): talk to your score – stay in the music!

Plain static HTML, no build step. Hosted on GitHub Pages from the `main` branch; the custom domain is set in `CNAME`.

## Structure
- `index.html` – the landing page (hero score mosaic, product intro, example commands, contact, links).
- `logo.svg`, `logo-light.svg` – the VibeScore logo (navy for light backgrounds, paper-coloured strokes for the navy title card). Source: `brand/VibeScore-v2-navy-transparent.svg` in the private `vibescore-docs` repository, cropped to the artwork.
- `favicon.svg`, `apple-touch-icon.png`, `og-image.png` – site icon and link preview image.
- `scores/` – web-sized images of original score pages used in the mosaic.

## Score images
`scores/01.jpg` … `scores/24.jpg` are web-sized copies (2000 px tall, no metadata) of the author's original scores. In `index.html`, the `SPACE` array holds the staff-line spacing of each page (in order), which sets how far the mosaic zooms in on it. Five pages load first, the rest load one by one after the page has loaded. Full-resolution originals stay outside this repository and are never committed.

## Local preview
Open `index.html` in a browser, or run `python3 -m http.server` in this folder and visit http://localhost:8000.
