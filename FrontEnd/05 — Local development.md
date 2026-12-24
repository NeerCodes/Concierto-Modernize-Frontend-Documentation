# 05 — Local development

## Prerequisites

- Node.js 20 (Dockerfiles install `nodejs20`)
- pnpm 10 (`packageManager` / Docker `pnpm@10.34.5`)
- Git access to the six Azure DevOps repos
- Optional: local agent service on port 8000 if you work on `/agentic`

Each MFE is installed separately:

```bash
cd concierto-modernize-root-MFE
pnpm install
```

Repeat for the other five folders. Use the lockfile (`pnpm-lock.yaml`); Docker runs `pnpm install --frozen-lockfile`.

npm also works for many scripts (`npm run devstart` is in use on some machines) because `package.json` scripts are package-manager agnostic. Prefer pnpm so native optional dependencies and overrides match CI.

## Environment files

Each repo has a local `.env` (Vite loads `.env`, `.env.local`, `.env.[mode]`). **Do not commit secrets.** Typical keys:

| Variable | Meaning |
| --- | --- |
| `VITE_MODERNIZE_HOST` | Public origin used as API base and, outside `development` mode, as the prefix for remoteEntry URLs |
| `VITE_PORT` | Dev server port |
| `VITE_STAND_ALONE` | `true` = remote boots alone; `false` = federated |
| `VITE_ROUTE_APPEND` | Route prefix used by some remotes (`/assessment`, `/application`, …) |
| `VITE_CONTAINER_MFE` | Path to shell `remoteEntry.js` (usually `/assets/remoteEntry.js`) |
| `VITE_COMMON_MFE` | `/common/assets/remoteEntry.js` |
| `VITE_APPLICATION_MFE` | `/app-scan/assets/remoteEntry.js` |
| `VITE_ASSESSMENT_MFE` | `/assm-recom/assets/remoteEntry.js` |
| `VITE_ADMIN_MFE` | `/admin/assets/remoteEntry.js` |
| `VITE_STUDIO_MFE` | `/studio/assets/remoteEntry.js` |
| `VITE_APP_*_SERVICE_URL` | Backend path prefixes |
| `VITE_BASE_URL` | Vite `base` (default `/`) |
| `VITE_DEV_ORIGIN` | Optional override for the Vite `server.origin` |

Only variables prefixed with `VITE_` are exposed to client code (`import.meta.env`).

Point `VITE_MODERNIZE_HOST` at the environment whose APIs you are allowed to use (dev / QA). This checkout only contains `.env` in each repo; mode-specific files such as `.env.production` are not present, so Vite falls back to `.env` for every mode.

Federation URL resolution depends on Vite **mode**, not on the script name:

- `mode === 'development'` → remotes load from `http://localhost:<port>/assets/remoteEntry.js`
- any other mode (`dev-local`, `production`, `qa`, …) → remotes load from `VITE_MODERNIZE_HOST` + path

Applications `dev` runs `--mode dev-local`. Studio `dev` also uses `--mode dev-local`. Those two remotes therefore resolve **other** remotes through the deployed host unless you change the mode. Root, Common, Assessment, and Administration `dev` use the default `development` mode and talk to localhost remotes.

`devstart` builds and previews with `--mode development`, so it is the reliable way to federate all six apps on localhost.

## Scripts that matter

| Script | What it does |
| --- | --- |
| `pnpm run dev` | Vite dev server + HMR |
| `pnpm run devstart` | Production-like federation: `vite build --mode development` then `vite preview` on the MFE port |
| `pnpm run preview` | Serve an existing `dist/` |
| `pnpm run build` | Production bundle to `dist/` |
| `pnpm run build:dev` / `build:qa` / `build:private` | Alternate Vite modes |
| `pnpm test` | Jest |
| `pnpm run test:coverage` | Jest with coverage thresholds |
| `pnpm run format` | Prettier write |
| `pnpm run lint` | Only Common MFE defines this script; others still have `eslint.config.js` |

`devstart` exists because `@originjs/vite-plugin-federation` is more reliable when remotes are **built** and served as `remoteEntry.js` rather than consumed from a raw Vite dev server. If federated imports fail under `dev`, switch that remote to `devstart`.

Default ports:

```text
root            3000
common          9001
applications    9002
assessment      9003
administration  9004
studio          9005
```

## Recommended full-stack UI session

Open six terminals (or a process manager) and start every MFE. Minimum set for a given page:

| You want to test | Must be running |
| --- | --- |
| Login + dashboard | Root (+ Common if dashboard widgets import it) |
| Inventory / scans | Root, Common, Applications |
| Assessment / recommendations | Root, Common, Assessment |
| Administration | Root, Common, Administration |
| Studio | Root, Common, Studio |
| Everything | All six |

Then browse **`http://localhost:3000`**, not the remote ports. Remote ports are for standalone debugging.

After login, the shell preloads remotes. First navigation is faster if those builds/servers are already up.

## Standalone remote work

1. Set `VITE_STAND_ALONE=true` in that remote’s `.env`.
2. `pnpm run dev` in the remote.
3. Open `http://localhost:<remote-port>`.

Limitations:

- Local store ≠ shell store.
- Federated API hooks need the shell `remoteEntry.js` unless the screen uses only local code.
- Layout/sidebar will not match production.

Use standalone mode for component work; use the shell for workflow testing.

## CORS and hosts

Vite servers set `host: true` and `cors: true` so the shell origin can load remote entries from other localhost ports. If you open the UI via a LAN IP, set `VITE_DEV_ORIGIN` accordingly or asset URLs will still point at localhost.

## Formatting and TypeScript

- Prettier: single quotes, semicolons, print width 100, tab width 4, sorted imports.
- Path alias `@/` → `src/` in several MFEs.
- SVG as React components via `vite-plugin-svgr` (`import Icon from './icon.svg?react'`).

## Common local failures

| Problem | Fix |
| --- | --- |
| `Failed to fetch dynamically imported module` | Start the missing remote; confirm port; hard-refresh |
| Remote loads but store error | Shell `StoreProvider` failed; check shell console |
| 401 loop | Token expired and refresh failed; log in again; check `VITE_MODERNIZE_HOST` |
| API calls go to the wrong host | `.env` not loaded; restart Vite after env edits |
| `devstart` serves stale UI | Rebuild; preview does not HMR |
| Port already in use | Another `devstart`/`preview` is still running (`strictPort`) |

## Related documents

- Build and Docker: [06-build-and-deploy.md](06-build-and-deploy.md)
- Testing: [07-testing-and-quality.md](07-testing-and-quality.md)
