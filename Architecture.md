# Architecture

Astro prerenders every page from the snapshots in `data/` at build time. Interactive parts (calculator, map, trip planner) are Svelte islands; the browser fetches only the site's own files and map tiles.

## Folder structure

```text
Voltfare-Platform-Astro/
├── .docs/               architecture, data sources, roadmap, TODO
├── .github/workflows/   deploy.yml, update-data.yml
├── .tools/scripts/      check-secrets, serve, screenshots, brand assets, photos
├── data/                oil-bulletin, electricity, eipa, eipa-history, open-charge-map (JSON)
├── lang/                pl.json, en.json
├── public/              icons, social image, a11y panel, llms.txt
├── scripts/
│   ├── fetch/           oil-bulletin.mjs, eurostat-electricity.mjs, eipa.mjs, open-charge-map.mjs, run-all.mjs, lib/
│   └── check-data.mjs
├── src/
│   ├── pages/           index, compare, trip, history, stations, cities/[slug], sources, support,
│   │                    accessibility, 404, [...legacy] redirects, en/, data/ JSON endpoints, sitemap, robots
│   ├── views/           one view per page, shared by both languages
│   ├── components/      Astro components + islands/ (Svelte)
│   ├── lib/             calc, connectors, data loading, geo, history, paging, seo, json-ld
│   └── i18n/, layouts/, scripts/, styles/
└── tests/               unit tests, Playwright specs, fixtures
```

## Data flow

```mermaid
flowchart LR
  OB[EU Weekly Oil Bulletin XLSX] --> R[scripts/fetch/run-all.mjs]
  ES[Eurostat nrg_pc_204] --> R
  EI[EIPA register, EIPA_DATA_URL] --> R
  OC[Open Charge Map API, OPEN_CHARGE_MAP_API_KEY] --> R
  R --> D[(data/*.json)]
  D --> C[check:data]
  C -->|commit + gh workflow run| B[deploy.yml: astro build]
  D -->|src/lib/data.ts at build time| B
  B --> P[GitHub Pages]
```

![Price history](https://raw.githubusercontent.com/dawidolko/Voltfare-Platform-Astro/main/docs/readme/history-desktop-dark.png)

## Notes

- `run-all.mjs` runs every job in turn. A failing source keeps its previous snapshot and the run exits with an error at the end, so the workflow still commits what did refresh.
- A job whose key is missing logs a skip; if no snapshot exists yet it writes one with `status: "not-connected"`, and the site shows a "waiting" state for that source.
- A snapshot older than three refresh intervals is labelled stale on the site.
- The CSP is set by a meta tag (`astro.config.mjs`) because GitHub Pages sends no headers.

More: [.docs/architecture.md](https://github.com/dawidolko/Voltfare-Platform-Astro/blob/main/.docs/architecture.md).
