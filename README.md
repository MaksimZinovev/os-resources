# Open Source Design Resources Explorer

A self-contained static site for browsing open-source design resources.

Live site: [https://maksimzinovev.github.io/os-resources/](https://maksimzinovev.github.io/os-resources/)

## Files

- `docs/index.html` — original inline-data version.
- `docs/index-fetch.html` — fetches `resources.json` at runtime (the active version).
- `docs/resources.json` — all resource cards.
- `tag-to-categories.json` — reverse lookup of tags to categories.
- `tagging-rubric.json` — rules used to categorize and tag resources.

## Local preview

```bash
cd docs
python3 -m http.server 8765
```

Then open `http://localhost:8765/index-fetch.html`.

## Deploy

GitHub Pages serves the `docs/` folder. Ensure both `index-fetch.html` and `resources.json` are committed.
