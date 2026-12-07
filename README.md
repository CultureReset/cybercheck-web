# cybercheck-web

**What it is.** An earlier CyberCheck front end: a Vite + React 18 single-page app (`cybercheck-web` 0.1.0) with public business profiles, a directory, and an owner dashboard. Instead of one page per kind of business, every screen is drawn from data by 13 generic renderers. It is a client only; its only network target is the `gcr-api-clean` API.

**What it does.** It fetches a business record (`/api/gcr/entity/:slug`) or the owner's sections (`/api/business/sections`), works out which parts have content, guesses the "shape" of each set of rows (price list, gallery, hours, reviews, and so on) and renders it with the matching renderer. The owner view adds add/edit/delete controls built from the live database schema. A script (`npm run check`) fails if any business name, slug, industry, host or section list is hard-coded.

**Status.** Earlier front end, not deployed and not part of Ghost (the old README says the current owner dashboard is `Dashboards-users-`). It works as a prototype: I ran the repo's own checks without installing dependencies and they pass (hardwiring check on 22 files, 25 shape checks, 13 viewlet checks). I did not run the Vite build.

## Where it fits

The CyberCheck side of the product: public profiles for the Gulf Coast Radar visitor guide plus a business-owner dashboard, backed by `gcr-api-clean`. It has no Ghost, approval or SMS code. The sign-in is a phone-code flow, but the code and SMS belong to the API, not this repo.

## How it works

1. `src/config.js` is the only place a host is allowed: `API_BASE` (from `VITE_API_BASE`), plus optional `SINGLE_BUSINESS_SLUG` and `SITE_NAME`.
2. `src/lib/endpoints.js` lists every API path (session, owner data, app store connections, public listings). `src/lib/api.js` is the only `fetch`, holds the session and refreshes once on a 401.
3. `src/lib/discover.js` turns either payload into an ordered list of blocks. Order comes from the API's `entity_modules` rows (`module_key`, `enabled`, `sort_order`) or from shape weight.
4. `src/lib/shape.js` `roleOf(column)` and `shapeOf(rows)` detect what the data is. The fallback is a generic table.
5. `src/blocks/registry.jsx` maps shape to renderer (`rendererFor`, `registerBlock` lets a package replace one). `renderers.jsx` holds the 13 renderers. `Block.jsx` draws one heading plus its renderer. `Hero.jsx` builds the top of a public profile from the record's scalar fields.
6. Surfaces (`src/surfaces/`): `Directory`, `PublicProfile`, `OwnerDashboard`, `AppStore`, `SignIn`, `SignUp`. The owner dashboard uses `RowEditor.jsx`, which builds forms from `GET /api/business/schema`. `AppStore` talks to `/api/connections`.
7. `src/lib/viewlet.js` is "views as data", ported from Huly's view plugin (EPL-2.0 per its comment). It is tested but, per the old README, not yet used by any surface.
8. Two deployment modes from one build: with `VITE_SINGLE_BUSINESS_SLUG` set, the site is one business on its own domain; empty, it is a directory with `/b/:slug` pages.

## What's inside

| Path | Contents |
|---|---|
| `src/` | `App.jsx`, `main.jsx`, `config.js`; `blocks/` (5 files), `lib/` (7 files), `surfaces/` (6), `ui/`, `styles/theme.css` |
| `scripts/check-no-hardwiring.mjs` | the build gate: forbids URL literals, slug branches, industry branches, table-name branches, literal section lists, and requires a fallback renderer and a runtime override |
| `scripts/probe.mjs` | runs the real pipeline against a real API and prints each block's shape |
| `tests/shape.test.mjs`, `tests/viewlet.test.mjs` | 25 and 13 checks, no network |
| `docs/images/` | two screenshots: sign-in and an empty directory |
| `index.html`, `vite.config.js`, `vercel.json`, `package.json`, `package-lock.json`, `.env.example` | build and deploy config. `vercel.json` rewrites everything to `index.html` (SPA). In dev, `/api` is proxied to `VITE_API_BASE` |

## Run / deploy

```bash
cp .env.example .env     # set VITE_API_BASE
npm install
npm run dev              # Vite dev server
npm run verify           # check + tests + build
node scripts/probe.mjs https://your-api.example.com some-slug
```

Env var names: `VITE_API_BASE`, `VITE_SINGLE_BUSINESS_SLUG`, `VITE_SITE_NAME`. Deploys as a static SPA (Vercel config included). It needs a running `gcr-api-clean` backend.

## Last month

No commits since 2026-11-07. Two feature commits on 2026-08-28 (the new data-driven front end with one renderer set for both surfaces, then views as data from Huly's view plugin) and four README-only commits on 2026-09-29. The default branch is `claude/review-codebase-zips-hck9hd`. `main` and `claude/modular-web-app-store-32zh3e` are one commit ahead (2026-08-29, "Installed apps extend the dashboard's own nav"), which I did not read. Also `claude/repo-code-analysis-y4n1k7` and `docs/product-readme`.

## Gaps and risks

- The newest code (the app-store nav commit) is on `main`, not on the default branch, so this README does not cover it.
- `viewlet.js` is not wired into any surface.
- Shape detection is a heuristic over column names and sampled values; wrong guesses fall back to a table.
- Depends on `gcr-api-clean` endpoints that I did not check; a route change there breaks this app.
- Superseded by `Dashboards-users-` for the owner dashboard (per the old README).
- The session token is kept in browser localStorage (`src/lib/api.js`).
- No secrets committed; `.env.example` has names only.
