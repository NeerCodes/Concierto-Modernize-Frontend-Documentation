# Concierto Modernize — Frontend Documentation

End-to-end documentation for the Concierto Modernize React frontend: micro-frontends, Module Federation, Redux Toolkit / RTK Query, Vite builds, testing, and deployment.

This workspace is **not a single git repository**. It is a folder of six independently versioned Azure DevOps repos. Each MFE is built, tested, and deployed on its own.

## Start here

| Document | What it covers |
| --- | --- |
| [01 — Overview](FrontEnd/01%20%E2%80%94%20Overview.md) | Product purpose, repo map, tech stack, ports, deploy paths |
| [02 — Architecture and Module Federation](FrontEnd/02%20%E2%80%94%20Architecture%20and%20Module%20Federation.md) | Shell vs remotes, federation exposes/remotes, bootstrap, routing |
| [03 — Runtime communication between MFEs](FrontEnd/03%20%E2%80%94%20Runtime%20communication%20between%20MFEs.md) | Shared Redux, federated modules, URL, i18n events |
| [04 — State, RTK Query, and authentication](FrontEnd/04%20%E2%80%94%20State%2C%20RTK%20Query%2C%20and%20authentication.md) | Store, RTK Query, JWT/Keycloak, token refresh, backend services |
| [05 — Local development](FrontEnd/05%20%E2%80%94%20Local%20development.md) | Install, env vars, running the full shell locally |
| [06 — Build and deploy](FrontEnd/06%20%E2%80%94%20Build%20and%20deploy.md) | Vite production build, Docker, nginx, health checks |
| [07 — Testing and quality](FrontEnd/07%20%E2%80%94%20Testing%20and%20quality.md) | Jest, Testing Library, coverage, ESLint, Prettier, Sonar |
| [08 — Domain workflows](FrontEnd/08%20%E2%80%94%20Domain%20workflows.md) | Inventory, scan, assess, recommend, studio |
| [09 — Developer handbook](FrontEnd/09%20%E2%80%94%20Developer%20handbook.md) | Adding routes, APIs, translations, tests, exposed modules |
| [10 — Interview questions](FrontEnd/10%20%E2%80%94%20Interview%20questions.md) | Interview questions and expected answers |
| [11 — File map, glossary, and troubleshooting](FrontEnd/11%20%E2%80%94%20File%20map%2C%20glossary%2C%20and%20troubleshooting.md) | Key files, terminology, troubleshooting |
| [~ Project in One Shot](FrontEnd/Project-in-one-shot.md) | Consolidated project documentation |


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

Then open `http://localhost:3000`. Details, env vars, and standalone mode are in [docs/05-local-development.md](FrontEnd/05%20%E2%80%94%20Local%20development.md).


## Notes for publishing

- Do not commit `.env` files, tokens, or internal hostnames into a public GitHub repo.
- These documents describe architecture and workflow. They are not a substitute for the source in each MFE repo.
- Existing per-repo `README.md` files are still the Vite starter templates; the documentation files inside `FrontEnd/` provide the real project documentation.
