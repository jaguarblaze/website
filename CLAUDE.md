# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

Calcbuddy.info: a static site of small, self-contained browser tools (calculators, weather, earthquakes, etc.). There is no build step, package manager, linter, or test suite. Each page is a single `.html` file with inline CSS and JS. To check a change, open the file in a browser (or serve the directory, e.g. `python3 -m http.server`) and exercise the page.

## Versioned-filename convention (important)

Every tool lives in a file named `<tool>-v<N>.html` (e.g. `weather-buddy-v13.html`, `bubble-level-v6.html`; the shared script is `qrcode-generator-v1.js`). The history shows a consistent workflow:

- A new version is a **new file** with `N+1`; the commit message names the version and the change (e.g. "Weather Buddy v13: sunset time, sun-based day and night").
- Superseded versions are removed in the same or a following commit ("...; remove v5"). Older versions currently still present (older `weather-buddy-*`, `quake-history-v2`..`v7`) are leftovers, not the live ones.
- **`index.html` is the only source of truth for which version is live.** Its `<a class="card" href="...">` entries (around lines 191-239) point at the current file for each tool. When you add or bump a version, update that `href` in the same change, or the home page keeps linking to the old file.
- Don't edit an old version in place when making a user-visible change; copy to the next version number, edit the copy, relink, and delete the one it replaces (unless told to keep it).

Current live tools (per `index.html`): heating cost calculator, tip calculator, quake history, quake feel, weather buddy, NFL rushing leaders, bubble level. Verify against `index.html` rather than trusting this list.

## Architecture notes

- **Home page** (`index.html`): card grid linking to each tool, plus a share section ("Text a link to a friend") that uses `qrcode-generator-v1.js` to render a QR code. The favicon is an inline data-URI SVG; the `/favicon_calcbuddy.svg` and `.png` link tags are commented out.
- **Tool pages** are independent: no shared CSS/JS modules, no bundler. Shared code between pages is copy-pasted, so a fix to something common (e.g. styling or a helper) must be applied to each live page that has it.
- **External data/services** are called directly from the browser (no backend, no API keys): `api.weather.gov` and `api.zippopotam.us` (Weather Buddy), USGS `earthquake.usgs.gov/fdsnws` and OpenStreetMap tiles via Leaflet (Quake History), Google Fonts (some pages). Pages therefore need network access and CORS-friendly endpoints.
- Several pages carry browser-specific workarounds (e.g. Safari-only error fixes in Quake Feel, Firefox/Chromium bug notes in Quake History). Check comments near such code before refactoring it; test in Safari-like conditions where possible.
- Quake History files are ~320 KB each (large inlined data/library code); avoid reading whole files, use grep/offset reads.
- Bubble Level uses device-orientation sensors and speech output, so it only behaves meaningfully on a phone over HTTPS.

## Workflow preferences

- Create the new versioned file for new work; keep filenames in the `name-vN.html` form.
- Work on the branch the session specifies; open a PR only when asked.
