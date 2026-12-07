# FAQ

### Do I need keys to run it locally?

No, the committed snapshots are enough to build and run the site. To refresh EIPA and Open Charge Map yourself, set `EIPA_DATA_URL` and `OPEN_CHARGE_MAP_API_KEY` in a local `.env` (names in `.env.example`). Without them those two jobs are skipped and their snapshots stay unchanged.

### How do I get the EIPA address?

Register an end-user account at the EIPA reader (`eipa.udt.gov.pl/reader/register`). The confirmation e-mail contains the download address; put `{file}` where the file name goes. Treat it as a secret.

### The README says EIPA and Open Charge Map are "waiting". Are they?

The committed snapshots `data/eipa.json` and `data/open-charge-map.json` have `status: "connected"` (fetched 2026-12-05), so the README's data-source table is out of date on this point.

### How often does the data refresh?

Every three hours at minute 17 UTC (`cron: '17 */3 * * *'`). At the source, electricity prices are half-yearly and fuel prices weekly; a commit and redeploy happen only when a snapshot changed.

### What happens when one source fails?

The other jobs still run and commit. The failed source keeps its previous snapshot, and the workflow ends red so the failure is visible.

### Which port does it use?

`npm run dev`, `npm run preview` and `.tools/scripts/serve.mjs` all use 4321. The fixture test uses 4322.

### Which Node version?

`engines` requires >= 22.12.0; `.nvmrc` and CI use 24.

### `package.json` describes it as "Astro 5". Which version is it?

The `description` field in `package.json` says Astro 5, but the dependency is `astro` ^7.4.14, and the README badge says Astro 7.
