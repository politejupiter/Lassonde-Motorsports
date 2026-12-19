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
- **Sponsor logos:** `assets/logos/`.
- **360° car viewer:** `assets/car/{v}_{h}.jpg`, with 10 × 10 KeyShotXR frames, each 1200px wide. To swap in a new render, replace these files and keep the same names.
- **Accent colour:** `--accent` in the `<style>` tag in `<head>`.
- **Countdown date:** `TARGET` in the script.

## Preview locally
```
python3 -m http.server 8000
```
Then open http://localhost:8000.
