# vibescore-website

Website for [VibeScore.studio](https://vibescore.studio) – talk to your score, stay in the music.

Plain static HTML, no build step. Hosted on GitHub Pages from the `main` branch; the custom domain is set in `CNAME`.

## Structure
- `index.html` – the landing page (hero score mosaic, product intro, waitlist, links).
- `scores/` – web-sized images of original score pages used in the mosaic.

## Score images
Add images (JPG or WebP, about 1600 px tall, under ~400 KB each) to `scores/` and list them in the `SCORES` array at the top of the script in `index.html`. While the list is empty, the page draws generated sample pages. Keep full-resolution originals out of this public repository.

## Waitlist
Set `WAITLIST_ENDPOINT` in `index.html` to a form backend URL (e.g. Formspree). While it is empty, the form says signups open soon and sends nothing.

## Local preview
Open `index.html` in a browser, or run `python3 -m http.server` in this folder and visit http://localhost:8000.
