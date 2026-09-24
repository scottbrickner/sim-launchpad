# sim-launchpad

A one-page launchpad for browser-based critical care device simulators. It's meant to be pinned as a Website tab in a Microsoft Teams channel.

Published at `https://scottbrickner.github.io/sim-launchpad/` (GitHub Pages, deployed from `main`, root).

- `index.html`: the whole page (no build step)
- `robots.txt` / `.nojekyll`: keep it out of search, and serve the files as-is

The page is deliberately institution-neutral because it sits on a public URL. Team names and site identity belong in Teams.

To add a simulator, copy one `<article class="sim">` block, change `--c` to a category color, and update the links.

Training simulation only. Not for clinical use.
