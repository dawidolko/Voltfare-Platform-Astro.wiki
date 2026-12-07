# Deployment

Hosted on GitHub Pages at https://voltfare.dawidolko.pl (root `CNAME`; the build output is checked for `dist/CNAME`).

## Workflow: `deploy.yml`

File: [.github/workflows/deploy.yml](https://github.com/dawidolko/Voltfare-Platform-Astro/blob/main/.github/workflows/deploy.yml)

**Triggers:** `push` to `main`, `workflow_dispatch`, `workflow_call`, and `gh workflow run deploy.yml` from the data workflow.

**Job `verify`** (Node 24, 20 min): `npm ci`, `check:secrets`, `typecheck`, `lint`, `format:check`, `npm test`, `npm run build`, `test:crawl`, Chromium (cached), serves `dist/` on port 4321 and runs `test:browser`, then `test:fixture`; checks `dist/CNAME`, `dist/index.html`, `dist/404.html`; uploads `dist/`.

**Job `deploy`**: `actions/deploy-pages@v4`. Concurrency group `pages`.

## Workflow: `update-data.yml` ("Refresh data")

File: [.github/workflows/update-data.yml](https://github.com/dawidolko/Voltfare-Platform-Astro/blob/main/.github/workflows/update-data.yml)

**Triggers**

- `schedule`: `cron: '17 */3 * * *'` (every three hours at minute 17, UTC)
- `workflow_dispatch`

**Steps** (Node 24, 20 min, concurrency group `update-data`)

1. `npm run fetch:all` (`continue-on-error`), which runs:
   - `oil-bulletin`: EU Weekly Oil Bulletin download from `energy.ec.europa.eu`
   - `eurostat-electricity`: `ec.europa.eu/eurostat/api/dissemination/statistics/1.0/data/nrg_pc_204`
   - `eipa`: the EIPA (UDT) download address from `EIPA_DATA_URL`
   - `open-charge-map`: `api.openchargemap.io/v3` with `OPEN_CHARGE_MAP_API_KEY`
2. `npm run check:data`.
3. If `data/` changed: commit `chore(data): refresh snapshots [skip ci]`, rebase, push to `main`, `gh workflow run deploy.yml --ref main`.
4. If any fetch job failed, the run is marked failed after the commit.

### Secrets

| Name | Purpose |
| --- | --- |
| `OPEN_CHARGE_MAP_API_KEY` | Free Open Charge Map API key |
| `EIPA_DATA_URL` | EIPA download address from the end-user account's confirmation e-mail, with `{file}` where the file name goes; it carries account access, so it is a secret |

## Environment variables

| Name | Purpose |
| --- | --- |
| `OPEN_CHARGE_MAP_API_KEY` | See above; the job is skipped when empty |
| `EIPA_DATA_URL` | See above; the job is skipped when empty |
| `OCM_COUNTRY` | Country code for Open Charge Map (default `PL`) |
| `VOLTFARE_DATA_DIR` | Data folder for jobs, checks and the build (default `data`); the fixture test points it elsewhere |
| `SITE_URL` | Site URL for Astro (default `https://voltfare.dawidolko.pl`) |
| `SERVE_DIR` / `PORT` | Folder and port for `.tools/scripts/serve.mjs` (defaults `dist`, 4321) |
| `TEST_BASE_URL` | Base URL for the browser tests and screenshots (default `http://localhost:4321`) |
| `GH_TOKEN` | Set from `github.token` to trigger the deploy |
