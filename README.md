# Concierto Modernize — Frontend Documentation

End-to-end documentation for the Concierto Modernize React frontend: micro-frontends, Module Federation, Redux Toolkit / RTK Query, Vite builds, testing, and deployment.

This workspace is **not a single git repository**. It is a folder of six independently versioned Azure DevOps repos. Each MFE is built, tested, and deployed on its own.

## Start here

| Document | What it covers |
| --- | --- |
| [01 — Overview](01%20%E2%80%94%20Overview.md) | Product purpose, repo map, tech stack, ports, deploy paths |
| [docs/02-architecture-and-mfe.md](docs/02-architecture-and-mfe.md) | Shell vs remotes, federation exposes/remotes, bootstrap, routing |
| [docs/03-runtime-communication.md](docs/03-runtime-communication.md) | How MFEs talk: shared Redux, federated modules, URL, i18n events |
| [docs/04-state-api-auth.md](docs/04-state-api-auth.md) | Store, RTK Query, JWT/Keycloak, token refresh, backend services |
| [docs/05-local-development.md](docs/05-local-development.md) | Install, env vars, `dev` vs `devstart`, running the full shell locally |
| [docs/06-build-and-deploy.md](docs/06-build-and-deploy.md) | Vite production build, Docker, nginx, cache headers, health checks |
| [docs/07-testing-and-quality.md](docs/07-testing-and-quality.md) | Jest, Testing Library, federation mocks, coverage, ESLint, Prettier, Sonar |
| [docs/08-domain-workflows.md](docs/08-domain-workflows.md) | Inventory → scan → assess → recommend → studio, plus admin and agents |
| [docs/09-developer-handbook.md](docs/09-developer-handbook.md) | Day-to-day recipes: add a route, API, translation, test, or exposed module |
| [docs/10-interview-questions.md](docs/10-interview-questions.md) | Interview questions and expected answers for this frontend |
| [docs/11-file-map-and-glossary.md](docs/11-file-map-and-glossary.md) | Key files, terms, and troubleshooting |

## One-minute mental model

```text
Browser
  └── Root / Shell MFE  (port 3000, served at /)
        ├── Layout, login, dashboard, agentic views
        ├── Owns Redux store, RTK Query APIs, i18n catalogs
        └── Lazy-loads remotes via remoteEntry.js
              ├── Common MFE          /common      UI kit
              ├── Applications MFE    /app-scan    inventory, scans, databases
              ├── Assessment MFE      /assm-recom  assessment + recommendations
              ├── Administration MFE  /admin       users, tenants, rules, LLM
              └── Studio MFE          /studio      transform / containerize / DB
```

Remotes do **not** own the production API layer. They import hooks such as `containerMFE/assessment-services` and UI such as `commonMFE/components/atoms`. Shared libraries (`react`, `react-redux`, `react-router`, `i18next`) are federation singletons so every remote uses the same runtime instance as the shell.

## Repositories

| Folder | Azure DevOps repo | Role | Local port |
| --- | --- | --- | --- |
| `concierto-modernize-root-MFE` | `concierto-modernize-root-MFE` | Shell / container | 3000 |
| `concierto-modernize-common-Dashboard-MFE` | `concierto-modernize-common-Dashboard-MFE` | Shared UI | 9001 |
| `concierto-modernize-applications-MFE` | `concierto-modernize-applications-MFE` | Inventory and scans | 9002 |
| `concierto-modernize-assessment-MFE` | `concierto-modernize-assessment-MFE` | Assessment and recommendations | 9003 |
| `concierto-modernize-administration-MFE` | `concierto-modernize-administration-MFE` | Administration | 9004 |
| `concierto-modernize-studio-MFE` | `concierto-modernize-studio-MFE` | Modernize Studio | 9005 |

Typical working branch observed in this workspace: `deploy_dev`.

## Quick local run

Install once per MFE (`pnpm` is the package manager used by Docker builds):

```bash
cd concierto-modernize-root-MFE && pnpm install
# repeat for the other five folders
```

For a federated local session, remotes must serve `assets/remoteEntry.js`. The team commonly uses:

```bash
# in each remote
pnpm run devstart

# in the shell
pnpm run devstart
# or: pnpm run dev   # Vite HMR on port 3000
```

Then open `http://localhost:3000`. Details, env vars, and standalone mode are in [docs/05-local-development.md](docs/05-local-development.md).

## Notes for publishing

- Do not commit `.env` files, tokens, or internal hostnames into a public GitHub repo.
- These documents describe architecture and workflow. They are not a substitute for the source in each MFE repo.
- Existing per-repo `README.md` files are still the Vite starter templates; this `docs/` set is the real project documentation.
