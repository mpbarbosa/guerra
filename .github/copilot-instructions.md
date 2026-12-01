# Copilot Instructions

## Project Overview

Static HTML news website about war ("guerra" = war in Portuguese), built on the [Editorial template by HTML5 UP](https://html5up.net). No server-side code or build pipeline.

## Structure

All site files live under `src/`:
- `index.html` — homepage with banner, feature grid, and post cards
- `generic.html` — analysis page ("Análise")
- `elements.html` — UI component reference page
- `assets/css/main.css` — compiled CSS (do not edit; source is `assets/sass/`)
- `assets/sass/` — SASS source: `main.scss` imports from `base/`, `components/`, `layout/`, `libs/`
- `assets/js/main.js` — site JS (jQuery-based; handles sidebar, breakpoints, scroll behavior)
- `images/` — `pic01.jpg` through `pic11.jpg`

## Key Conventions

- **Edit SASS, not compiled CSS.** `assets/css/main.css` is generated from `assets/sass/main.scss`. Recompile with `sass assets/sass/main.scss assets/css/main.css` after changes.
- **All pages share the same sidebar and header structure.** When updating navigation links or sidebar content, apply the change to every HTML file to keep them consistent.
- **Breakpoints are defined in `main.js`**, not in CSS alone — `breakpoints({...})` sets named breakpoints (`xlarge`, `large`, `medium`, `small`, `xsmall`, `xxsmall`) consumed by both JS and SASS via the `breakpoints` library.
- **`is-preload` body class** is used to suppress transitions on initial page load; it is removed by JS after the page loads. Do not remove it from the HTML.
- **FontAwesome icons** are used via class names (e.g., `icon brands fa-twitter`, `icon solid fa-envelope`). The icon library is bundled in `assets/css/fontawesome-all.min.css` and `assets/webfonts/`.
- The project content is in **Portuguese** (page titles, menu labels such as "Análise"). New content should match this language.
