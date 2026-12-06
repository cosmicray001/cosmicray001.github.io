# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repository is

The personal site of Md Samiul Islam, served by GitHub Pages at `https://www.cosmicray001.com`
(see `CNAME`). It is a single self-contained resume page, and this repo is its only source:
edit the files here directly.

- `index.html` — the whole site: inline CSS and JS, Google Fonts (Nunito, Spectral) loaded from
  the CDN, a system/light/dark theme toggle saved in `localStorage`, and a PDF download button.
- `MD_Samiul_Islam_Resume.pdf` — the file the download button links to (relative link).
- `CNAME` — custom domain. `.nojekyll` — stops GitHub Pages running Jekyll; keep it.

There is no build step, no package manager and no tests.

## Previewing

```bash
python3 -m http.server 8765 --directory .
```

Avoid port 8000 — Docker Desktop commonly holds it on this machine.
