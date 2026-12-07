# Nix and rix for R

A five-minute talk about reproducible R environments with Nix and rix.

The talk was presented at the joined CompLifeSci and Finnish Society for
Bioinformatics Gala event on 2026-12-07 in Turku, Finland.

## View the slides

```bash
npm install
npm run dev
```

Then open the local URL printed by Slidev. Press `p` for presenter mode.
Speaker notes with timings are in `slides.md` as HTML comments.

## Build / export

```bash
npm run build
npm run export
```

`npm run export` writes a PDF using Playwright. If the browser is not installed:

```bash
npx playwright install chromium
```
