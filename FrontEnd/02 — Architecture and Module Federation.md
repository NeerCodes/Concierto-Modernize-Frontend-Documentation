# 02 — Architecture and Module Federation

## Shell vs remotes

The **root MFE** is both:

1. The user-facing SPA (login, layout, dashboard, agent screens).
2. The **federation container** named `app`. Remotes import it as `containerMFE`.

Feature remotes expose a small surface (`./App`, sometimes a second app). The shell lazy-loads those exposes and mounts them inside `PrivateRoute` + `Layout`.

```text
                    ┌─────────────────────────────────────┐
                    │ Root MFE (containerMFE / name: app) │
                    │  StoreProvider, RTK APIs, i18n,     │
                    │  Loader, PPT reports, helpers       │
                    └──────────────┬──────────────────────┘
           remotes loaded by shell │ exposes consumed by remotes
     ┌─────────────┬───────────────┼──────────────┬──────────────┐
     ▼             ▼               ▼              ▼              ▼
 commonMFE    application     assessment      adminMFE      studioMFE
  UI kit      ./App           ./App           ./App         ./App
                              ./RecommendationApp
```

Every remote also lists `commonMFE` (and usually `containerMFE`) as a remote. The Common MFE is a **library remote**: it exposes atoms/molecules/organisms, not a product page that the shell routes to.

## How a remote URL is resolved

All six `vite.config.ts` files share the same helper shape:

```ts
function resolveRemote(mode, env, pathKey, devPort) {
  if (mode === 'development') {
    return `http://localhost:${devPort}/assets/remoteEntry.js`;
  }
  return `${env.VITE_MODERNIZE_HOST}${env[pathKey]}`;
}
```

Implications:

- `pnpm run dev` (Vite mode `development`) always talks to localhost remotes.
- `pnpm run build --mode production` (and `devstart`, which builds with `--mode development` then previews) uses the env file for that mode.
- `devstart` is `vite build --mode development && vite preview`. Preview is **not** Vite `development` mode, so remotes resolve through `VITE_MODERNIZE_HOST` + path, **unless** the preview process is still considered development. Check the mode: root `devstart` uses `--mode development` for both build and preview, so remotes stay on localhost. Other remotes do the same.

`origin` is set on the Vite server so federated asset URLs stay fully qualified back to that MFE’s dev server. Production builds set `experimental.renderBuiltUrl` to `{ relative: true }` because a chunk loaded by the shell must resolve assets against the remote that emitted them, not against the shell origin.

## Shared singleton list

```ts
const FEDERATION_SHARED = {
  react: { singleton: true },
  'react-dom': { singleton: true },
  'react-redux': { singleton: true },
  '@reduxjs/toolkit': { singleton: true },
  'react-router': { singleton: true },
  'react-inlinesvg': { singleton: true },
  i18next: { singleton: true },
  'react-i18next': { singleton: true },
};
```

If a remote bundles its own React, you will see invalid hook calls or a blank federated page. Keep versions aligned across the six `package.json` files.

## What the shell exposes

Defined in `concierto-modernize-root-MFE/vite.config.ts`:

| Expose | Consumers use it for |
| --- | --- |
| `./StoreProvider` | Wrap remote trees with the persisted shell store |
| `./redux-slices` | Shared slice actions/selectors |
| `./application-slices` | Application wizard / questionnaire state |
| `./assessment-slice` | Selected assessment |
| `./StoreHooks` | Typed `useAppDispatch` / `useAppSelector` |
| `./administration-services` | Admin RTK Query hooks |
| `./application-services` | Inventory / scan RTK Query hooks |
| `./assessment-services` | Assessment / report RTK Query hooks |
| `./recommendation-services` | Pathway, approval, TCO-related recommendation hooks |
| `./common-services` | Tenant / portfolio hooks |
| `./studio-services` | Studio RTK Query hooks |
| `./studio-actions` | Studio slice actions |
| `./studio-services-types` | Studio TypeScript types |
| `./database-services` | Database RTK Query hooks |
| `./tco-services` | TCO session / generation hooks |
| `./download-ppt-report` and related PPT exposes | Assessment report downloads |
| `./utils/helpers` | Shared helpers (`toCamelCase`, …) |
| `./loader` | Shared loader |
| `./i18n` | Shared i18n instance and `translate` / `useAppTranslation` |

Remotes declare these modules in `src/vite-env.d.ts` so TypeScript accepts `import { … } from 'containerMFE/assessment-services'`.

## What each remote exposes

| Remote | Federation name | Exposes |
| --- | --- | --- |
| Common | `commonMFE` | `./components`, atoms, molecules, organisms, templates, breadcrumb/header hooks, utils |
| Applications | `remote_app` | `./App`, `./component/Application` |
| Assessment | `assessment` | `./App`, `./RecommendationApp`, `./tableActions` |
| Administration | `administration_app` | `./App`, `./mspsSlice` |
| Studio | `studio` | `./App` |

Shell import names (the keys in `remotes`) are **not** always the same as the federation `name`:

| Shell remote key | Points at | Loaded expose |
| --- | --- | --- |
| `commonMFE` | Common | UI modules |
| `application` | Applications (`remote_app`) | `application/App` |
| `assessment` | Assessment | `assessment/App`, `assessment/RecommendationApp` |
| `adminMFE` | Administration (`administration_app`) | `adminMFE/App` |
| `studioMFE` | Studio (`studio`) | `studioMFE/App` |

## Shell bootstrap

`concierto-modernize-root-MFE/src/main.tsx`:

1. Import global CSS and initialize i18n.
2. Render `StoreProvider` → `RootApp`.

`StoreProvider` (`src/redux/store-provider.tsx`) asynchronously calls `configureAppStore()`, registers the store in `store-accessor`, then wraps children in React Redux `Provider` + `PersistGate`. Until rehydration finishes, users see the shared `Loader`.

`RootApp` remounts `<App />` when the access token or language changes (except during login/callback). Token refresh sets a flag so agent conversations can be restored after remount.

`App.tsx` owns `BrowserRouter` and the top-level route table.

## Shell route table

Public / auth:

- `/login`, `/register`, password create/reset/forgot flows
- `/keycloak-callback`

Authenticated (wrapped in `PrivateRoute`):

| Path | Shell wrapper | Remote / local UI |
| --- | --- | --- |
| `/`, `/dashboard` | `Dashboard` | Local dashboard components in the shell |
| `/application/*` | `Application` | `application/App` |
| `/assessment/*` | `Assessment` | `assessment/App` |
| `/recommendations/*` | `Recommendation` | `assessment/RecommendationApp` |
| `/administration/*` | `Administration` | `adminMFE/App` |
| `/studio/*` | `Studio` | `studioMFE/App` |
| `/modernize-report` | `ModernizeReport` | Shell report UI |
| `/agentic`, `/agentic/create-inventory`, `/tco-agent` | lazy agent views | Shell (`PrivateRoute`, `isLayout={false}`) |
| `/assessment-agent` | lazy assessment agent | Shell — currently **not** wrapped in `PrivateRoute` |

`PrivateRoute` reads `state.auth.accessToken`. Missing token → `/login`. Authenticated users get `Layout` (sidebar + header) unless `isLayout={false}` (agent screens).

Users whose only role is `Default role` see `NoRuleAssigned` instead of the main routes.

## How the shell mounts a remote

Example: Applications.

```text
/application/* 
  → PrivateRoute
    → routes/Application.tsx
      → DynamicLoader (Suspense + Loader)
        → component/mfe/Application.tsx
          → lazy(() => import('application/App'))
            → Applications MFE App + its nested Routes
```

`component/mfe/Application.tsx` also exports `preloadApplicationMFE()`, which starts the same dynamic import early. After login, `preloadAllMfes()` warms every remote.

Assessment is split: `/assessment/*` loads `assessment/App`; `/recommendations/*` loads `assessment/RecommendationApp`. Both live in the Assessment MFE repo.

## Remote bootstrap (federated vs standalone)

Pattern used by Applications, Assessment, Administration:

```text
main.tsx
  if STAND_ALONE === 'true'
    Provider(localStore) + App
  else
    lazy import containerMFE/StoreProvider
    StoreProvider + App
```

When the remote is loaded **inside the shell**, the shell already rendered `StoreProvider`. The remote `./App` expose is the component the shell mounts — the remote’s `main.tsx` does **not** run. `main.tsx` only runs when someone opens the remote’s own origin (`localhost:9002`, `/app-scan/`, and so on).

That is why remotes still contain standalone boot logic: they can be opened directly for development.

Studio’s `main.tsx` always lazy-loads `containerMFE/StoreProvider` (no standalone branch in the entry file). Common MFE boots its own local store because it is also a standalone component workshop.

## Nested routing

The shell uses splat routes (`/application/*`). The remote’s `App` renders `<Routes>` for the remainder.

Important detail: when Assessment detects `window.location.origin` includes `cmodernize.com`, it renders `routerComponent` **without** creating another `BrowserRouter`, because the shell already created one. Standalone mode creates its own `BrowserRouter`. Nested routers would fight over history.

Applications `App.tsx` likewise renders route tables; standalone vs hosted layout is handled by its `PrivateRoute`.

## Cross-origin and asset loading

Production puts every MFE behind one public host with different path prefixes (`/common`, `/app-scan`, `/assm-recom`, `/admin`, `/studio`). nginx on each remote container:

- Serves hashed assets under `/<prefix>/assets/`
- Serves `remoteEntry.js` with a short cache (`max-age=60` or `no-store`)
- Proxies SPA navigations (`/application/`, `/assessment/`, …) to the shell on port 3000 so a hard refresh still returns `index.html`

Hashed JS/CSS can be cached for a year (`immutable`). `remoteEntry.js` must stay fresh so the shell discovers new chunk names after a remote deploy.

## Bidirectional federation

This is not a one-way host → remote graph.

- Shell → remotes: load feature UIs.
- Remotes → shell: load store, APIs, i18n, loaders, PPT helpers.
- Remotes → common: load design-system components.
- Common → shell (and some remotes): Common’s Vite config also lists `containerMFE`, `application`, `adminMFE`, `assessment` as remotes.

A circular runtime dependency is normal in this architecture: the shell loads Assessment, and Assessment loads `containerMFE/StoreProvider`. Federation handles that by loading `remoteEntry.js` first, then the requested expose.

## Failure modes worth remembering

| Symptom | Likely cause |
| --- | --- |
| Blank page, console 404 for `remoteEntry.js` | Remote not running, wrong port, or wrong `VITE_*_MFE` path |
| `Shared module react is not available` / invalid hooks | Duplicate React; singleton sharing broken |
| Remote UI renders but API hooks are undefined | Shell not exposing the module, or Jest/dev mock mismatch |
| Hard refresh on `/assessment/...` 404s | nginx SPA fallback / proxy to shell missing |
| Stale UI after deploy | `remoteEntry.js` cached too aggressively |
| Works on `:3000` but not on `:9003` | Remote opened standalone without shell store / APIs |

## Related documents

- Communication patterns: [03-runtime-communication.md](03-runtime-communication.md)
- Deploy / nginx: [06-build-and-deploy.md](06-build-and-deploy.md)
