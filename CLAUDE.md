# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repository is

The personal site of Md Samiul Islam, served by GitHub Pages at `https://www.cosmicray001.com`
(see `CNAME`). It is a single self-contained resume page, copied from
`~/Documents/resume/site/` — edit it there and copy it over, or edit it here and copy it back,
so the two stay in step.

- `index.html` — the whole site: inline CSS and JS, Google Fonts (Nunito, Spectral) loaded from
  the CDN, a system/light/dark theme toggle saved in `localStorage`, and a PDF download button.
- `MD_Samiul_Islam_Resume.pdf` — the file the download button links to (relative link).
- `CNAME` — custom domain. `.nojekyll` — stops GitHub Pages running Jekyll; keep it.

There is no build step, no package manager and no tests.

## Deploy risk

Older commits are `deploy: cosmicray001/<source-repo>@<sha>` — CI in a separate private Hugo
repo (`cosmicray001/new_project`, earlier `cosmicray001/portefeuille`) used to push built output
here. If that workflow runs again it will overwrite this resume page with the old Hugo site.
Disable or delete that deploy workflow.

## Previewing

```bash
python3 -m http.server 8765 --directory .
```

Avoid port 8000 — Docker Desktop commonly holds it on this machine.
