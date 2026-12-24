# 11 — File map, glossary, and troubleshooting

## Key files by repo

### Root / shell — `concierto-modernize-root-MFE`

| Path | Purpose |
| --- | --- |
| `vite.config.ts` | Federation host + exposes + remotes + agent proxy |
| `src/main.tsx` | Boot: i18n, StoreProvider, RootApp |
| `src/root-app.tsx` | Remount on token/language change |
| `src/App.tsx` | Router and top-level routes |
| `src/routes/PrivateRoute.tsx` | Auth gate + Layout |
| `src/component/mfe/*.tsx` | Lazy remote mounts + preload helpers |
| `src/utils/mfe-preload.ts` | Warm remotes after login |
| `src/component/layout/` | Sidebar, header, permissions navigation |
| `src/redux/store.ts` | configureStore + persist |
| `src/redux/root-reducer.ts` | Slices + RTK reducers |
| `src/redux/cutom-middleware.ts` | RTK middlewares |
| `src/redux/store-provider.tsx` | Provider + PersistGate (federated) |
| `src/redux/slices/authSlice.ts` | Login, refresh, JWT decode |
| `src/services/query-url.ts` | baseQuery with/without auth |
| `src/services/**` | RTK Query APIs |
| `src/i18n/` | Shared catalogs and language sync |
| `src/store/hooks.ts` | Typed Redux hooks |
| `src/store/store-accessor.ts` | Store access outside React |
| `src/component/agent/` | Agentic UI |
| `src/component/ppt-report/` and sibling PPT folders | Report generation |
| `jest.config.js` | Tests + remote mocks |
| `default.conf` | nginx for the shell |
| `Dockerfile` | Build + serve on 3000 |
| `sonar-project.properties` | Sonar |

### Common — `concierto-modernize-common-Dashboard-MFE`

| Path | Purpose |
| --- | --- |
| `vite.config.ts` | Exposes design-system layers |
| `src/components/atoms\|molecules\|organisms\|templates` | Shared UI |
| `src/Hooks/useBreadcrumb.tsx` | Federated breadcrumb hook |
| `src/Hooks/useHeaderTitle.tsx` | Federated header title |
| `src/main.tsx` | Standalone workshop boot |

### Applications — `concierto-modernize-applications-MFE`

| Path | Purpose |
| --- | --- |
| `vite.config.ts` | Exposes `./App` |
| `src/main.tsx` | Standalone vs federated store |
| `src/App.tsx` | Inventory, scan, database routes |
| `src/component/Application/` | Application CRUD / details |
| `src/component/Scan/` | Scan flows |
| `src/component/Database/` | Database inventory |
| `src/__mocks__/containerMFE.js` | Jest stand-in for shell APIs |

### Assessment — `concierto-modernize-assessment-MFE`

| Path | Purpose |
| --- | --- |
| `vite.config.ts` | Exposes App, RecommendationApp, tableActions |
| `src/App.tsx` | Assessment shell |
| `src/RecommendationApp.tsx` | Recommendations / approvals |
| `src/routes/Assessment/` | Assessment pages and reports |
| `src/pages/Assesment-report-page/` | Newer report UI (folder spelling is historical) |
| `src/pages/recommendations/` | Recommendation pages |
| `src/vite-env.d.ts` | Federated module TypeScript contracts |

### Administration — `concierto-modernize-administration-MFE`

| Path | Purpose |
| --- | --- |
| `src/App.tsx` | Admin boot, toasts, error context |
| `src/routes/` | Users, tenants, rules, LLM, SDLC, logs, … |

### Studio — `concierto-modernize-studio-MFE`

| Path | Purpose |
| --- | --- |
| `src/App.tsx` | Studio boot |
| `src/routes/index.tsx` | Studio routes |
| `src/routes/studio/details/transform-stage/` | Upgrade / containerize / basic flows |
| `src/routes/modernize-db*` | Database modernization |
| `src/routes/build-studio/` | Build agent |
| `src/shims/dompurify-stub.ts` | Avoid shipping MPL `dompurify` via jsPDF |

## Glossary

| Term | Meaning in this project |
| --- | --- |
| Shell / container / root / `containerMFE` | The host app on port 3000 |
| Remote | A separately built MFE loaded via `remoteEntry.js` |
| Expose | A module a remote publishes (`./App`, `./i18n`, …) |
| Singleton | Federation shares one copy of a library across MFEs |
| `devstart` | Build in development mode, then `vite preview` |
| RTK Query | Redux Toolkit API layer (`createApi`) |
| Mutation-as-read | Local pattern of using mutations for fetches |
| Standalone | Remote running without the shell layout |
| Portfolio | Tenant-scoped grouping of applications; selected in the header |
| Pathway | Recommended modernization strategy |
| Studio | Execution environment for upgrade / containerize / DB transform |
| Common MFE | Shared UI kit, not the product dashboard |
| `deploy_dev` | Integration branch seen on all six repos |

## Known implementation quirks

These are real behaviors in the current `deploy_dev` trees. They are useful during handover and code review.

- Shell `ErrorBoundary` exists but is commented out in `App.tsx` and `DynamicLoader`. A failed remote load surfaces as a Suspense/runtime error.
- `dashboardApi` middleware is registered, but `dashboardApi.reducer` is not in `rootReducer`.
- `assessment-slice` is federated as `./assessment-slice` but is not combined into the live root reducer.
- `StoreHooks` slice-loading helpers read `state._loadingStatus`, which the live store does not populate.
- `/assessment-agent` is not wrapped in `PrivateRoute`.
- Applications and Studio `pnpm run dev` use `--mode dev-local`, so federation URLs follow `VITE_MODERNIZE_HOST` instead of localhost.
- Studio nginx `default.conf` proxies `/studio/` to port 95, unlike the other remotes that proxy to 3000.
- Studio has no Sonar properties file in this checkout.
- Assessment `build:fix` points at a missing script. Root `update:coverage-branch-collect` also points at a missing file.
- Root `TESTING.md` still mentions Vitest; the scripts run Jest.

## Troubleshooting

| Symptom | Checks |
| --- | --- |
| Feature tab blank | Remote process, `remoteEntry.js` status, shell remote config |
| `Invalid hook call` | Duplicate React; singleton config; mismatched versions |
| `Shared module not available for eager consumption` | Shared config drift between host and remote |
| API 404 | `VITE_MODERNIZE_HOST` and service path env vars; rebuild after env change |
| API 401 loop | Refresh token, clock, `query-url.ts` |
| i18n shows English keys | Missing `es` entry; remote not using `containerMFE/i18n` |
| Jest cannot find federated module | `moduleNameMapper` + mock file |
| Coverage failed, tests passed | Thresholds; new untested file |
| Docker UI old | Image not rebuilt; `remoteEntry` cache; wrong env baked at build |
| Upload fails | nginx `client_max_body_size`; timeout |
| Studio timeout | 1800s proxy timeouts; job poll errors |

## Documentation maintenance

When the federation contract changes, update:

1. [02-architecture-and-mfe.md](02-architecture-and-mfe.md) expose/remote tables  
2. [03-runtime-communication.md](03-runtime-communication.md) if a new channel appears  
3. [11-file-map-and-glossary.md](11-file-map-and-glossary.md) file map  
4. Root `README.md` port/path table if deploy paths change  

Source of truth remains the six repos. These documents are the map.
