# vedntEdu

Static site: plain HTML, CSS and JavaScript, no build step. Serve the folder as-is.

- `index.html`: page shell (Google Analytics tag lives in `<head>`)
- `assets/js/catalog.js`: game list (GameDistribution IDs, blurbs, controls)
- `assets/js/app.js`: routing, catalog, course pages, preferences, panic key
- `assets/thumbs/`: thumbnails (`<slug>.jpg`, unless the entry sets `img`)
- `games/`: self-hosted open-source games, each folder keeps its own license (entry uses `src`)

To add a game, add an entry to `catalog.js` and drop its thumbnail in `assets/thumbs/`.

Local preview: `python -m http.server 8642` then open http://127.0.0.1:8642
