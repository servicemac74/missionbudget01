# missionbudget01

Bills — a weekly/monthly bill-tracker PWA for the McDonald family budget, built from a reconciled Excel workbook and deployed as a static dashboard, with two Cloud Functions providing bill-paid notifications and a weekly summary. Dual-hosted (see **Hosting** below).

**This repo had no `README.md`/`AGENTS.md` until 2026-12-06** — it predates the documentation convention the rest of this app family follows. These two files were created fresh on that date, alongside the Firebase Hosting migration; there is no earlier version to reference or archive. If you are an AI coding assistant picking this repo up with no memory of prior sessions, this file plus [`AGENTS.md`](AGENTS.md) are what's available. The one thing that *is* already well-documented here is the build process — see `build/BUILD_AND_DEPLOY.md`, which this file defers to rather than duplicates.

## Architecture — read this before touching `index.html`

- **`index.html` is generated, not hand-edited.** It's the output of `build/build_budget_tracker.js`, which merges a reconciled Excel workbook (from the separate `_budget_ingest_analysis` project) into a raw HTML template (`budget_bill_tracker_template_v17.html`, lives outside this repo — see `build/BUILD_AND_DEPLOY.md`). The real deploy flow is: build → review the validation report → `cp build/<out.html> index.html` → commit → push. Editing `index.html` directly will be silently overwritten the next time a real build runs — if a fix needs to persist, it belongs in the *template*, not in this repo's `index.html`.
- **The repo root has ~20 decommissioned backup files** (`index-decomm*.html`, `index-dcom*.html`, `index.-bak*`) left over from earlier manual iterations, sitting next to the one real `index.html`. **None of them are live, served, or should ever be edited** — Firebase Hosting's `firebase.json` explicitly ignores them (`index-d*.html`, `index.-bak*`) so they can't be accidentally deployed. They exist only as a manual, informal history; don't treat any of them as a current or alternate version of the app.
- **Two Cloud Functions** (`functions/index.js`, 2nd gen, Blaze plan required): `billPaidNotification` (`onValueWritten` — fires on a Realtime Database write when a bill's paid status changes) and `weeklyBillSummary` (`onSchedule` — runs on a fixed weekly schedule). Both live in the shared `mcdonald-budget-01` project.
- **Firebase Realtime Database for sync** — shared project `mcdonald-budget-01` (same project `budget-ingest-app` uses, different path). `firebase.json` also configures Hosting (added 2026-12-06) and the Functions above — deploying one with `--only` never touches the others.
- **PWA assets** (`manifest.json`, `firebase-messaging-sw.js`, `icons/`) support "Add to Home Screen" and push notifications — these are real, in-use files, not clutter; don't exclude them from a Hosting deploy.
- **`build/`** holds the Node build script and its own `node_modules` — excluded from the Hosting deploy (`build/**` in `firebase.json`'s ignore list), since it's a build tool, not part of the served app.

## Hosting

This app is dual-hosted as of 2026-12-06 (same fleet-wide migration as the rest of this app family — Chris's call, one unified hosting system, getting away from needing public repos just to run Pages):

- **Firebase Hosting (`https://mcdonald-budget-01.web.app`) is the official live platform** — this is the *default* Hosting site of the shared `mcdonald-budget-01` project (the sibling app `budget-ingest-app` uses a second site in the same project). Deploy with `firebase deploy --only hosting --project mcdonald-budget-01` from this checkout. Treat this as required after any real build-and-copy to `index.html`, not optional — see `build/BUILD_AND_DEPLOY.md`'s **Deploy** section, now updated to include this step.
- **GitHub Pages (`https://servicemac74.github.io/missionbudget01/`) stays live**, at Chris's explicit instruction, kept available during the migration period. It auto-redeploys from `git push` to `main` as a side effect of normal version control — no separate action needed, but it is no longer the platform these instructions are written around.
- See `APP TEMPLATES/family-web-app/TEMPLATE_PROCESS.md` in the vault for the dual-hosting process shared across the fleet, including the full registry of every app's URLs.

## Where things live

- **The actual build and deploy process** — `build/BUILD_AND_DEPLOY.md` in this repo. Thorough and current as of 2026-11-16; this file doesn't repeat it.
- **The reconciliation pipeline this app's input workbook comes from** — `_budget_ingest_analysis`, a separate project. Not in this repo.
- **The reusable build pattern this app resembles** — the vault's `APP TEMPLATES/family-web-app/TEMPLATE_PROCESS.md`. This app predates it and wasn't built from it.

## Authoritative checkout

GitHub (`servicemac74/missionbudget01`, branch `main`) is the source of truth. The local clone used for editing is `C:\Users\dad\Documents\GitHub\missionbudget01`.
