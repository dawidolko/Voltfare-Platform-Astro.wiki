# Getting Started

## Prerequisites

- Node.js 22.12 or newer (`engines`); `.nvmrc` and CI use Node 24
- npm

## Clone and install

```bash
git clone https://github.com/dawidolko/Voltfare-Platform-Astro.git
cd Voltfare-Platform-Astro
nvm use
npm ci
```

## Run and build

```bash
npm run dev        # astro dev, http://localhost:4321
npm run build      # astro build into dist/
npm run preview    # astro preview on port 4321
node .tools/scripts/serve.mjs   # serve dist/ on port 4321 (used by the browser tests)
```

## Data

```bash
npm run fetch:all    # scripts/fetch/run-all.mjs: oil bulletin, Eurostat, EIPA, Open Charge Map
npm run check:data   # shape check of data/*.json
```

The Oil Bulletin and Eurostat jobs need no key. EIPA and Open Charge Map are skipped unless their variables are set, and their committed snapshots stay as they are. To run them locally, copy `.env.example` to `.env` and fill in the names listed there (see [[Deployment]]).

## Quality checks

```bash
npm run check:secrets
npm run typecheck      # astro check
npm run lint
npm run lint:fix
npm run format
npm run format:check
npm test               # test:unit (node --test tests/unit/*.test.mjs) + check:data
npm run verify         # check:secrets, typecheck, lint, format:check, test, build, test:crawl
npm run check          # same as verify
```

## Browser tests

```bash
npm run build
npx playwright install chromium
node .tools/scripts/serve.mjs &   # dist/ on 4321
npm run test:browser              # test:theme, test:e2e (flows), test:a11y, test:inner
npm run test:crawl
npm run test:fixture              # builds from synthetic EIPA data into .tmp/dist-fixture, serves on 4322
```

## Other scripts

`npm run screenshots`, `npm run brand:assets`.
