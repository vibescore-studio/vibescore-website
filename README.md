# vibescore-website

Website for [VibeScore.studio](https://vibescore.studio) – talk to your score, stay in the music.

Plain static HTML, no build step. Hosted on GitHub Pages from the `main` branch; the custom domain is set in `CNAME`.

## Structure
- `index.html` – the landing page (hero score mosaic, product intro, waitlist, links).
- `scores/` – web-sized images of original score pages used in the mosaic.

## Score images
`scores/01.jpg` … `scores/24.jpg` are web-sized copies (2000 px tall, no metadata) of the author's original scores. They are listed in the `SCORES` array in `index.html`; numbers in `DENSE` mark full orchestral pages, which the mosaic shows at a larger zoom. Five pages load first, the rest load one by one after the page has loaded. Full-resolution originals stay in `scores/originals/`, which is gitignored and never committed.

## Waitlist
Set `WAITLIST_ENDPOINT` in `index.html` to a form backend URL (e.g. Formspree). While it is empty, the form says signups open soon and sends nothing.

## Local preview
Open `index.html` in a browser, or run `python3 -m http.server` in this folder and visit http://localhost:8000.
