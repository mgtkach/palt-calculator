# PALT Calculator

Interactive Procurement Action Lead Time calculator for MCC procurement methods
(QCBS, FBS, LCS, QPBS, QBS, CQS, ICS, Competitive/Limited Bidding, Shopping,
Direct Contracting). Enter an actual date against any step and every date below
it recalculates. Tracks public holidays, supports non-Mon–Fri working weeks,
and prints cleanly for a PIP file.

## Files

- **`index.html`** — the calculator. Self-contained HTML/CSS/JS, no build step,
  no dependencies. Also carries an embedded copy of the PALT data as a fallback
  in case `palts.json` can't be fetched (e.g. opened locally as a file instead
  of through the live site).
- **`palts.json`** — the procurement-method data (steps, ideal durations,
  labels, notes). Loaded automatically at page load.
- **`.nojekyll`** — tells GitHub Pages to serve the files as-is, skipping its
  default Jekyll processing step. Keep this file; don't remove it.

## Updating the data

To change an ideal duration, add a method, or fix a label: edit **`palts.json`**
only. `index.html` doesn't need to change for data updates. Commit and push —
GitHub Pages picks it up automatically, usually within a minute.

If you edit `palts.json` and the live page doesn't reflect the change, hard-
refresh (Cmd/Ctrl+Shift+R) — the calculator fetches with `cache: 'no-store'`
so this is rarely needed, but browser/CDN caching can occasionally lag.

## Updating the calculator itself

`index.html` is one file — all CSS is in a `<style>` block, all logic in a
`<script>` block, no build tooling. Edit directly and push.

## Local testing before you push

Open `index.html` directly in a browser (double-click, or `file://`). Because
browsers block `fetch()` on `file://` URLs, it'll silently fall back to the
embedded copy of the data inside `index.html` itself rather than reading
`palts.json` — so if you're testing a `palts.json` change, run a local server
instead:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

## License / attribution

Internal MCC/IPM tool. No external dependencies, no analytics, no tracking.
