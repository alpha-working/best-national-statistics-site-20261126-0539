# NusaStats — Indonesia in Numbers

An independent national statistics site for Indonesia: headline indicators,
economy and people charts, a searchable table of all 38 provinces, and an
indicator explorer covering 2015–2024. Every figure names its source
(BPS, World Bank or Bank Indonesia) and year.

## Layout

- `app/index.html` — the whole site: inline CSS and JavaScript, no network
  requests, works on desktop and phone. Sections are hash routes
  (`#/overview`, `#/economy`, `#/people`, `#/regions`, `#/indicators`,
  `#/sources`); `?view=…&year=…` staging parameters select the first view.
- `screenshots/` — four browser renders of the site (see `shots.json`).
- `main.ts` — copies `app/` and `screenshots/` to the output directory and
  writes `dossier.json` with the kit library in `vendor/`.

## Run

Open `app/index.html` in a browser, or serve `app/` with any static server.
To produce the hand-in output:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

Figures are rounded from published releases; the Sources section of the site
explains definitions and coverage. NusaStats is not an official publication.
