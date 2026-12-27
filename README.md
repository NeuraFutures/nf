# NeuraFutures images and videos

Image and video assets for the NeuraFutures site, served by GitHub Pages at https://neurafutures.github.io/nf/.
The site itself (SvelteKit, deployed on Vercel) rewrites its image and video URLs to this host at build time.

Files are named after what they show; sizes are a suffix (none = full size, `-480` / `-1400` = responsive
copies, other numbers = smaller copies of that width):

- `prop/` — database records: `nf-100-neuromancer-meat-puppet-cover.webp`, `…-1-480.webp`, `…-2.webp`
- `video/`, `audio/` — clips for the records: `nf-155-avengers-infinity-war-mind-stone.mp4`
- `timeline/` — `1969-first-computers-are-connected-to-the-140.webp`
- `installations/`, `gallery/`, `categories/`, `links/`, `site/` — the other pages

Generated, do not edit by hand: run `node scripts/publish-assets.cjs` in the site workspace
(names: `scripts/asset-names.cjs`; mapping: `sveltekit/src/lib/data/asset-names.json`).
GitHub Pages sites must stay under 1 GB.
