# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repository is

This is **not a source repository** — it is the published output of a Hugo static site
(`<meta name=generator content="Hugo 0.152.2">`), served by GitHub Pages at
`https://www.cosmicray001.com` (see `CNAME`; canonical URLs in the HTML still point at
`https://cosmicray001.github.io/`). It is the personal portfolio site of Md Samiul Islam.

There is no `hugo.toml`, no `content/`, no `layouts/`, no `themes/`, no package manager,
no build script, and no tests. Most of what is tracked here was generated: minified HTML,
RSS feeds, and `sitemap.xml`.

**The theme has since been hand-rewritten in this output repo and no longer matches the
Hugo source.** The site originally shipped `tomfran/typo` (780px grayscale serif column,
auto light/dark). It now uses a custom "blueprint" theme whose visual language was ported
from <https://twotimespi.dev>: navy ink on a 28px graph-paper grid drawn with two
`linear-gradient` background images on `body`, a single blue accent (`--accent:#1B3FA0`),
a 1080px column, and **light mode only**. See `assets/tau.css`.

Font stacks (`--serif` Spectral, `--grotesk` Space Grotesk, `--mono` JetBrains Mono,
`--hand` Caveat, `--math` STIX Two Text) are declared but deliberately **not loaded**,
matching twotimespi.dev — visitors fall back to Georgia / system-sans / (on macOS) Apple
Chancery. The `fonts/Literata` and `fonts/Monaspace` files are leftovers from the old theme
and are no longer referenced by anything.

## Where changes actually belong

Most commits here are `deploy: cosmicray001/<source-repo>@<sha>` — CI pushes built output
from a separate private source repo (historically `cosmicray001/portefeuille`, currently
`cosmicray001/new_project`). That source repo is **not checked out anywhere under
`~/Developer/cosmicray001/`**, but it *is* reachable over SSH
(`git ls-remote git@github.com-cosmicray001:cosmicray001/new_project.git`).

Consequences for any content or layout request:

- **The retheme is unported and at risk.** `assets/tau.css` and the rewritten page shells
  exist only in this output repo. The next CI push from `new_project` will silently revert
  all of it. Either port the theme into that repo's Hugo layouts or pause its deploy
  workflow. Raise this before doing further design work here.
- Editing the HTML/CSS here fixes the live site only until the next deploy overwrites it.
  Say so before making such an edit, and prefer asking where the Hugo source lives.
- `assets/tau.css` is hand-written and **not** content-hashed, so it can be edited in place
  freely. (Hugo's old hashed bundle was deleted; if a future deploy reintroduces a
  `combined.min.<hash>.css`, that means CI overwrote the retheme.)
- Non-generated assets are the exception and *can* be updated in place: `docs/resume.pdf`
  (see commits `d87081a`, `dbe5546`) and `CNAME`. Note `docs/resume.pdf` is also produced by
  the source repo's build, so it should be updated there too.

`.nojekyll` must stay — it stops GitHub Pages from running the files through Jekyll.

## Site structure

- `index.html` — home/bio. `about/`, `posts/`, `tags/` — section index pages.
- `posts/` currently contains **no published posts**; `posts/index.html` is an empty listing
  and `sitemap.xml` lists only the four section URLs.
- Every page shares one shell: `<body class=light>` → `<nav class=site-nav>` (brand + `#navlinks`
  + hamburger `#navToggle`) → `<div class=wrap>` → `<footer class=site-footer>`.
- `js/nav-toggle.js`, `js/copy-code.js` — loaded on every page (mobile nav drawer, code-block
  copy buttons). `js/theme-switch.js` was **deleted** when the site went light-only; don't
  reintroduce `<body class=auto>`.
- `js/mermaid.js` — loaded only by pages containing Mermaid diagrams, so it will not appear
  in any page until posts exist. It branches on `body.dark`, which now never matches.
- Google Analytics (`G-34186JPE4L`) is inlined in every page's `<head>` by the Hugo template,
  not by a file in this repo.

## Previewing

There is nothing to build. Serve the directory statically and open it in a browser:

```bash
python3 -m http.server 8765 --directory .
```

Root-relative links (`/about`, `/assets/...`) require serving from the repo root, not opening
files directly. Avoid port 8000 — Docker Desktop commonly holds it on this machine and will
answer with its own 404s, which looks like a broken site.
