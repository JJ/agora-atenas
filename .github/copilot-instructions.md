# Copilot instructions

## Run and deploy

This is a dependency-free browser site with no build step. Serve the repository root over HTTP because the pages load JSON with `fetch`:

```bash
python3 -m http.server
```

Then open `http://localhost:8000/index.html`, `/tipos.html`, or `/atenas-150-dc.html`.

Pushes to `main` deploy the entire repository to GitHub Pages through `.github/workflows/static.yml`. Keep paths relative to the repository root and preserve the expected static files when changing asset names.

## Architecture

- `index.html` is the fifth-century BCE name quiz. It combines `agora.png`, generated SVG region geometry from its embedded `<script id="regions">`, and runtime text/names from `buildings.json`.
- `tipos.html` is the building-classification game on the same map. It shares `buildings.json` and must keep an identical copy of the `regions` JSON embedded in `index.html`. Its category membership is defined by `STOAS` and `TEMPLES`; all other IDs present in `buildings.json` form the final category.
- `atenas-150-dc.html` is a separate c. AD 150 marker quiz. It uses `agora-150-dc.webp`, the embedded `<script id="places">` geometry, and `buildings-150-dc.json`.
- `babilonia.html` is a 10-item random marker quiz based on `babilonia-recortada.png`. Its 20 place names come from `buildings-babilonia.json`, and its accumulated score is stored in `localStorage` under `babilonia-running-score`.
- All four pages are self-contained HTML: styles, UI markup, and game logic intentionally live together. There is no shared JavaScript module; when changing common behavior or styling, check the equivalent implementation in the other games.
- The name quizzes use three tries per item. IDs in `names` are the participation list, so removing a name removes it from the game. The marker quizzes additionally filter IDs against the embedded `PLACES`.
- The Babylon quiz samples 10 unique IDs per round. Removing an entry from `buildings-babilonia.json` removes it from both the round pool and answer bank.
- SVG coordinates are source-image pixel coordinates, not CSS dimensions. Keep each image's intrinsic `width`/`height` and SVG `viewBox` aligned with its generated geometry.

## Data and localization

- `buildings.json` and `buildings-150-dc.json` have three top-level sections: `lang`, `ui`, and `names`.
- Keep UI placeholders such as `{n}`, `{total}`, `{points}`, `{left}`, `{score}`, `{max}`, `{count}`, and `{name}` intact. The page code replaces them by name.
- `names`, geometry-path/place keys, and DOM `data-id` values are string IDs. Preserve the link between a JSON name and the corresponding image region/marker.
- `index.html` and `atenas-150-dc.html` populate `[data-ui]` elements from JSON and sort answer buttons using `lang`. `tipos.html` has Spanish game copy hard-coded in its HTML/JavaScript; only its building names and credit come from `buildings.json`.

## Generated map data

The Python tools require NumPy and Pillow. Run generators from the repository root.

Regenerate the fifth-century BCE geometry with:

```bash
python3 tools/regions.py > regions.json
```

`regions.py` reads `agora.png` and emits `width`, `height`, `paths`, and `labels`. Replace the JSON inside the `regions` script block in `index.html`, then keep the same block in `tipos.html` byte-for-byte equivalent. The special point ID `9`, label nudges, and the separated hill layer are handled in page code rather than generated paths.

Regenerate the AD 150 asset and label metadata with:

```bash
python3 tools/erase-labels-150.py > places.json
```

This overwrites `agora-150-dc.webp` and prints the geometry for the `places` script block to stdout; it prints the corresponding `names` mapping to stderr. Update `PLACES` or text-erasure centerlines in the tool itself, then copy the emitted geometry into `atenas-150-dc.html` and reconcile active names in `buildings-150-dc.json`.

Do not hand-edit generated SVG path strings or `places` coordinates unless intentionally correcting the generation source as well. Generator seeds, source image dimensions, marker positions, and text-erasure line positions are historically image-specific.

## Repository-specific checks

- Before finishing map changes, verify that every active `names` ID has geometry in the relevant embedded JSON and that `index.html` and `tipos.html` still have equal `regions` data.
- Validate the browser behavior through the local HTTP server; opening pages as `file://` cannot load the JSON.
- Keep accessible SVG interaction in `tipos.html`: selectable regions use keyboard handlers, `role="button"`, labels, focus behavior, and reduced-motion styling.
