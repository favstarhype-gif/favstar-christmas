---
name: favstar-christmas
description: Maintain and review the favstar-christmas (FREE FOREVER) static showcase site, its hosted MUKT app pages, and the preset fictional NODO demo.
license: MIT
---

# FREE FOREVER (`favstar-christmas`)

Guidance for ChatGPT and compatible coding agents working in `favstarhype-gif/favstar-christmas` (default branch: `main`).

## Repository map

- `index.html`, `404.html`, `styles.css`, `.nojekyll`: Static GitHub Pages site.
- `apps/`: Hosted static MUKT app pages (`index.html`, `album-shelf.html`, `founder-atlas.html`, `freedom-grants.html`, `knotmemo.html`, `knotmemo-chat.html`, `nodo.html`, `nodo-chat.html`) plus licences. Source lives in `mukt`.
- `nodo-demo/`: Hosted static NODO demo (`index.html`, `demo.js`, `style.css`, `icon.svg`, `fonts/`). Source lives in `knotmemo/demo`.
- `fonts/`: Self-hosted Ubuntu font files (`Ubuntu-B.ttf`, `Ubuntu-R.ttf`) and `UBUNTU-LICENCE.txt`.
- `img/`: Static brand SVGs (`favstar-logo-navy.svg`, `favstar-logo-white.svg`, `star-gold.svg`) and `share.png`.
- `README.md`, `LICENSE.txt`: Project overview, notices, and MIT licence.

## How to work here

1. Treat `apps/` and `nodo-demo/` as published copies. Check upstream sources (`mukt/apps` and `knotmemo/demo`) before editing them directly so copies do not drift.
2. Keep the site purely static with no cookies, no trackers, no analytics, and no forms.
3. Self-host all fonts under `fonts/`. Do not add external font CDN links.
4. Keep demo inputs strictly fictional and preset. Do not enable uploads or real contact data collection.
5. Check relative paths, mobile and desktop layout, and keyboard focus after HTML or CSS edits.

## Rules and style

- Preserve trade mark disclaimers (independent project, not affiliated with OpenAI or Anthropic) and regional notices.
- Keep `LICENSE.txt` and `UBUNTU-LICENCE.txt` intact.
- Never recreate missing brand marks or add personal data.
- Prose style: short sentences, no long dashes, no emojis, British spelling.

## Output expectations

- List which static pages or assets changed and whether corresponding source repos (`mukt` or `knotmemo`) also need updates.
- Flag any broken relative links, missing licences, or external network requests.
