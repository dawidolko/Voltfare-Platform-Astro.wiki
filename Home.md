# Voltfare

![Voltfare: a picture of the project above a band with its logo, its name and voltfare.dawidolko.pl](https://raw.githubusercontent.com/wiki/dawidolko/Voltfare-Platform-Astro/images/banner.jpg)

Voltfare answers one question: how much does 100 km cost on electricity, and how much on petrol? It puts EU Weekly Oil Bulletin fuel prices next to the Eurostat household electricity price and the prices of public chargers in Poland from the EIPA register and Open Charge Map. Every number shows its source and the date of its data. Polish is at `/`, English at `/en/`.

It is a fully static Astro site with Svelte islands, served by GitHub Pages. A scheduled GitHub Actions job refreshes JSON snapshots in `data/` every three hours and redeploys.

**Live site:** https://voltfare.dawidolko.pl

## Features

- **Electric or petrol** (`/compare/`): cost of 100 km on home charging, public AC and DC charging and petrol, with your own consumption, price and yearly distance.
- **Trip cost** (`/trip/`): a long route split into charging stops with the cost of each.
- **Price history** (`/history/`): Polish and EU electricity price by half-year, fuel price by week.
- **Charger finder** (`/stations/`): cheapest kWh near you on a MapLibre map with a table alternative, filtered by city, connector and power.
- **City pages** (`/cities/<slug>/`): a prerendered page per city with its cheapest chargers.
- Petrol, diesel and LPG prices for every EU country in a ticker, in the national currency.
- WCAG 2.2 AA target in both themes, full keyboard use; old Polish paths redirect.

![Home page, light theme](https://raw.githubusercontent.com/dawidolko/Voltfare-Platform-Astro/main/docs/readme/home-desktop-light.png)

![The calculator](https://raw.githubusercontent.com/dawidolko/Voltfare-Platform-Astro/main/docs/readme/compare-desktop-light.png)

## Data sources

| Source | What it gives |
| --- | --- |
| EU Weekly Oil Bulletin | Petrol, diesel and LPG prices with taxes in every EU country |
| Eurostat `nrg_pc_204` | Household electricity price, half-yearly |
| EIPA (UDT) | Polish charging stations and ad hoc prices (needs an end-user account URL) |
| Open Charge Map | Charger locations and connectors (needs a free API key) |

Terms: [.docs/data-sources.md](https://github.com/dawidolko/Voltfare-Platform-Astro/blob/main/.docs/data-sources.md).

![Data sources](https://raw.githubusercontent.com/dawidolko/Voltfare-Platform-Astro/main/docs/readme/sources-desktop-light.png)

## Tech stack

From [package.json](https://github.com/dawidolko/Voltfare-Platform-Astro/blob/main/package.json):

- Astro ^7.4.14 (`output: 'static'`) with `@astrojs/svelte` and Svelte ^5.59.2 islands
- MapLibre GL ^5.24.0 on OpenFreeMap tiles
- TypeScript 5.9, `astro check`, ESLint 10, Prettier 3
- Node test runner, Playwright with `@axe-core/playwright`; `exceljs` for the Oil Bulletin workbook
- Archivo and Oxanium variable fonts via `@fontsource-variable`
- Node >= 22.12.0 (`engines`), `.nvmrc` = 24

## Pages

- [[Getting Started|Getting-Started]]
- [[Architecture]]
- [[Deployment]]
- [[FAQ]]
- [[Support]]

License: MIT. The data belongs to its sources.
