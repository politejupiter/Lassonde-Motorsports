# Lassonde Motorsports website

York University's Formula SAE team site. Plain HTML, CSS and JavaScript, no build step. It's hosted with GitHub Pages.

## Pages
- `index.html` is the main site (red/black design).
- `lassonde.html` is the alternate version in Lassonde brand colours (navy, red, gold, purple).

## Editing
- **Text and sections:** edit the HTML in `index.html` directly. Placeholders are in `[square brackets]`.
- **Subteams, season log, sponsors:** these are lists near the bottom of the file, in the `<script>` tag:
  - `SUBTEAMS` holds name, description and current projects.
  - `LOG` holds the season log cards.
  - `TIERS` holds the sponsors by tier. Each sponsor has a `name`, a `site` (the label shown), a `url` (the link) and a `logo` (an image path; `''` shows the name instead).
- **Gallery:** one tab per event, set in the `GALLERY` list in the script. To add photos:
  1. Put the photo files in the event's folder: `assets/gallery/fsae-michigan-2026/`, `assets/gallery/honda-indy/` or `assets/gallery/redbull-x-lm/`.
  2. Add a line per photo to that event's `photos` list: `{ src: 'assets/gallery/honda-indy/01.jpg', alt: 'Car in the paddock' }`.
  3. Clicking a photo opens it full screen, with arrows to move between photos.
  4. To add a new event, copy one of the event blocks in `GALLERY`.
  5. Keep photos at around 2000px wide or smaller so the page loads fast.
- **Sponsor logos:** `assets/logos/`.
- **360° car viewer:** `assets/car/{v}_{h}.jpg`, with 10 × 10 KeyShotXR frames, each 1200px wide. To swap in a new render, replace these files and keep the same names.
- **Accent colour:** `--accent` in the `<style>` tag in `<head>`.
- **Countdown date:** `TARGET` in the script.

## Preview locally
```
python3 -m http.server 8000
```
Then open http://localhost:8000.
