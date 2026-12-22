# La Chiave · La Serena Hotel — prototype

- `index.html` : the prototype page, key-shaped opening (desktop and mobile, responsive below 640 px). Self-contained except the libraries loaded from CDN (GSAP 3.12.5, ScrollTrigger, Lenis 1.1.13) and Google Fonts (EB Garamond, Jost).
- `plante.html` : the same page with the plant-shaped opening.
- `mobile/index.html` and `mobile/plante.html` : mobile preview of each version in a phone frame. `mobile/app.html` is an older copy, no longer used.
- `assets/` : videos (`v-*.mp4`, `v-*-poster.jpg`), video thumbnails (`t-*.jpg`), card and chapter pictures (`c-*.jpg`, `ed-*.jpg`), logos (`logo.svg`, `lc.svg`, `key.svg`). Some older files from earlier versions are kept but no longer used.

Serve the folder over HTTP (e.g. `npx serve .`), videos do not play from file://.
