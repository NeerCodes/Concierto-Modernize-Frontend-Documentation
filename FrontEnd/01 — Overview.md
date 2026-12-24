# 01 — Overview

## What this frontend is

Concierto Modernize is a multi-tenant application-modernization platform. The frontend lets a user:

1. Sign in (username/password or Keycloak OAuth).
2. Select a tenant and portfolio.
3. Inventory applications and databases.
4. Launch code / mainframe scans.
5. Run assessments and read reports.
6. Review modernization recommendations and approvals.
7. Execute transformation in Modernize Studio.
8. Administer users, roles, rules, LLM configuration, and platform settings.

The UI is a **micro-frontend (MFE)** system. One shell application owns navigation, authentication, global state, and API clients. Feature areas ship as independently deployed remotes and are loaded at runtime with **Vite Module Federation** (`@originjs/vite-plugin-federation`).

## Workspace layout

```text
Modernize/
├── concierto-modernize-root-MFE/                 # Shell
├── concierto-modernize-common-Dashboard-MFE/     # Shared component library
├── concierto-modernize-applications-MFE/         # Inventory, scans, databases
├── concierto-modernize-assessment-MFE/           # Assessment + recommendations
├── concierto-modernize-administration-MFE/       # Admin console
├── concierto-modernize-studio-MFE/               # Transformation studio
├── docs/                                         # This documentation
└── README.md
```

Each `concierto-modernize-*-MFE` folder is its own git repo with its own `package.json`, lockfile, Dockerfile, Jest config, and `.env`.

There is **no root `package.json`** and no monorepo workspace that builds all six apps together.

## Technology stack

| Concern | Choice | Where it lives |
| --- | --- | --- |
| UI library | React 19 | All MFEs |
| Language | TypeScript ~5.6–5.8 | All MFEs |
| Bundler / dev server | Vite 6/7 | All MFEs |
| MFE runtime | `@originjs/vite-plugin-federation` | All MFEs |
| Routing | `react-router` v8 | All MFEs |
| Global state | Redux Toolkit + `react-redux` | Shell owns the store |
| Persistence | `redux-persist` (localStorage) | Shell `StoreProvider` |
| API layer | RTK Query (`createApi`) | Mostly shell `src/services` |
| Forms | Formik + Yup | Feature MFEs |
| Styling | Tailwind CSS 3 or 4 | All MFEs |
| i18n | i18next + react-i18next (`en`, `es`) | Catalogs owned by shell |
| Charts | Nivo, Highcharts, ECharts, D3 | Dashboard / reports |
| Reports | pptxgenjs, jsPDF, html2canvas | Shell exposes PPT generators |
| Unit tests | Jest + Testing Library + ts-jest | All MFEs |
| Component workshop | Storybook | Common, Studio (Assessment has Storybook deps) |
| Lint / format | ESLint 9 flat config, Prettier | All MFEs |
| Quality gate | SonarQube (`sonar-project.properties`) | All MFEs |
| Package manager | pnpm 10 | Docker and lockfiles |
| Runtime serve | nginx on Amazon Linux | Dockerfiles |

React, React DOM, React Redux, RTK, React Router, i18next, react-i18next, and react-inlinesvg are declared as **federation singletons**. That is required: two copies of React would break hooks, and two Redux packages would split the store.

## Ports and public paths

| MFE | Federation `name` | Dev / preview port | Production asset path | Shell route |
| --- | --- | --- | --- | --- |
| Root | `app` | 3000 | `/assets/remoteEntry.js` | `/`, `/login`, `/dashboard`, … |
| Common | `commonMFE` | 9001 | `/common/assets/remoteEntry.js` | (no page route; library) |
| Applications | `remote_app` | 9002 | `/app-scan/assets/remoteEntry.js` | `/application/*` |
| Assessment | `assessment` | 9003 | `/assm-recom/assets/remoteEntry.js` | `/assessment/*`, `/recommendations/*` |
| Administration | `administration_app` | 9004 | `/admin/assets/remoteEntry.js` | `/administration/*` |
| Studio | `studio` | 9005 | `/studio/assets/remoteEntry.js` | `/studio/*` |

In `development` mode, `vite.config.ts` resolves remotes to `http://localhost:<port>/assets/remoteEntry.js`. In other modes it concatenates `VITE_MODERNIZE_HOST` with the path env var (`VITE_COMMON_MFE`, `VITE_APPLICATION_MFE`, and so on).

## Backend services the UI talks to

The browser calls same-origin (or `VITE_MODERNIZE_HOST`) paths. Typical prefixes:

| Env var | Path | Used for |
| --- | --- | --- |
| `VITE_APP_AUTH_SERVICE_URL` / `VITE_AUTH_URL` | `/modernize-auth/auth/` | Login, refresh, password flows, Keycloak complete |
| `VITE_APP_ADMIN_SERVICE_URL` | `/modernize-admin/api/v1/` | Tenants, users, portfolios, admin config |
| `VITE_APP_SCANNING_SERVICE_URL` / `VITE_APP_SCANNING_URL` | `/modernize-scan-admin/api/v1/` | Applications, repos, scans |
| `VITE_APP_SCANNING_URL_V2` | `/modernize-scan-admin/api/v2/` | Newer scan APIs (Applications MFE) |
| `VITE_APP_ASSESSMENT_SERVICE_URL` | `/modernize-assessment/api/v1/` | Assessments, reports, recommendations |

The shell also proxies `/modernize-agentic-ai` to a local agent service (`VITE_AGENT_SERVICE_LOCAL`, default `http://localhost:8000`) during Vite dev.

Authenticated RTK Query calls send:

- `Authorization: Bearer <accessToken>` from `state.auth.accessToken`
- `Accept-Language: en|es` from localStorage

## Runtime modes

Each remote understands `VITE_STAND_ALONE`:

- `false` (normal): the remote is hosted by the shell. It lazy-loads `containerMFE/StoreProvider` and uses the shell store.
- `true`: the remote boots its own local Redux store and its own router. Useful for isolated UI work, but API hooks that come from the shell will not work unless the shell is also running.

The shell itself is always the container. Several remotes also treat any host containing `cmodernize.com` as federated production, regardless of the standalone flag.

## What “end-to-end workflow” means in this project

A typical change travels like this:

```text
Ticket
  → branch in the owning MFE repo (and shell repo if APIs / exposes / routes change)
  → implement UI in the feature MFE
  → if a new API is needed: add RTK Query endpoint in root-MFE, export it, declare it in the remote's vite-env.d.ts
  → if a new shared widget is needed: add it to common-Dashboard-MFE and expose it
  → Jest tests with federation mocks
  → pnpm test:coverage (thresholds are typically 90%, Studio 70%)
  → Vite production build → Docker image → nginx
  → shell loads the new remoteEntry.js (cached ~60s)
```

Because remotes import shell modules, **API and expose changes in the shell must be deployed in a compatible order** with the remotes that consume them.

## Related documents

- Architecture and federation: [02-architecture-and-mfe.md](02-architecture-and-mfe.md)
- Runtime communication: [03-runtime-communication.md](03-runtime-communication.md)
- Local setup: [05-local-development.md](05-local-development.md)
