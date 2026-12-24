# 09 — Developer handbook

Recipes for the changes this codebase actually requires. Always identify **which repo owns the UI** and **whether the shell contract changes**.

## Decide the owning repo

| Change | Repo |
| --- | --- |
| Login, layout, dashboard, agent, PPT, RTK APIs, i18n catalogs | Root |
| Button, table, breadcrumb, shared hook | Common |
| Inventory, scan, database CRUD | Applications |
| Assessment reports, recommendations, approvals | Assessment |
| Users, tenants, rules, LLM config | Administration |
| Transform, containerize, DB studio, build agent | Studio |

A single ticket often needs **two PRs**: shell (API/expose/i18n) and feature remote (screen).

## Add a screen in a feature remote

1. Create the page component under `src/pages` or `src/routes`.
2. Register a `<Route>` in that remote’s router. Remember federated paths are usually prefixed (`/assessment/...`) while standalone paths may be relative — read the existing `STAND_ALONE` branch.
3. Wrap with the remote `PrivateRoute` like neighboring pages.
4. Use `useAppTranslation` / `translate` for copy; add keys to **root** locale JSON (`en` and `es`).
5. Use Common components for tables, breadcrumbs, loaders.
6. Fetch data with shell RTK hooks.
7. Add Jest tests and federation mocks.
8. Smoke-test through `http://localhost:3000/...`.

## Add a shell route that mounts a remote

1. Add a constant in `src/constant/route.ts`.
2. Add a lazy wrapper under `src/component/mfe/` if needed.
3. Register the path in `src/App.tsx` inside `PrivateRoute`.
4. Add a sidebar entry in `src/component/layout` with the permission string.
5. If it is a new remote, add it to `vite.config.ts` `remotes` and to `.env` path vars.
6. Mock the remote in `jest.config.js` `moduleNameMapper`.

## Add an RTK Query endpoint

In **root**:

1. `endpoints.ts` — add the path.
2. `types.ts` — request/response types.
3. `index.ts` — `mutation` or `query`, export the hook.
4. If this is a new `createApi`, register reducer + middleware.
5. If this is a new barrel file, add `exposes` in `vite.config.ts`.

In the **remote**:

1. Declare the hook in `src/vite-env.d.ts`.
2. Import from `containerMFE/<expose>`.
3. Extend `src/__mocks__/containerMFE/...`.

Prefer mutations if neighboring endpoints are mutations; consistency matters more than REST purity in this codebase.

## Add a shared UI component

1. Implement it in Common under atoms / molecules / organisms.
2. Export it from the layer `index.ts`.
3. Confirm `vite.config.ts` exposes that layer (`./components/atoms`, etc.).
4. Add a Storybook story if the folder already uses stories.
5. Add Jest tests.
6. In consumers: `import { X } from 'commonMFE/components/atoms'` (match existing import style).
7. Update consumer mocks.

## Add a translation

1. Find the category file in `root-MFE/src/i18n/locales/en/` (applications, assessment-routes, studio-…, administration, common-labels-…).
2. Add the **English sentence as the key** and the same English value.
3. Add the Spanish value in the matching `es` file.
4. Keep each JSON file under 800 lines; split by category if needed and register in `en/index.ts` and `es/index.ts`.
5. In UI: `translate('Save changes')` or `t('Save changes')`.
6. Do not add a second catalog inside a remote. Applications, Assessment, Administration, and Common re-export `containerMFE/i18n`. Studio still has a local i18n bootstrap; keep its language keys and event names aligned with the shell.

## Expose a new shell module

1. Implement the module.
2. Add `'./my-module': './src/...'` to root `federation.exposes`.
3. Document it in `docs/02-architecture-and-mfe.md` if you maintain these docs.
4. Add `declare module 'containerMFE/my-module'` in each consuming remote.
5. Deploy shell before remotes that import it.

## Write a test for a federated page

1. Rely on `moduleNameMapper`; do not import real remotes.
2. Mock RTK hooks with `unwrap`.
3. Wrap with Redux `Provider` and `MemoryRouter` when the component uses store or routes.
4. Cover loading, success, empty, and error.
5. Run `pnpm run test:coverage` for the repo; thresholds fail the suite even if tests pass.

## Change a federation port or path

Update all of:

- Remote `vite.config.ts` / `VITE_PORT`
- Shell `resolveRemote(..., devPort)`
- `.env` `VITE_*_MFE` paths
- Dockerfile copy destination
- nginx `alias` and listen port
- This documentation

## Local federated debug routine

```text
1. Start remotes (devstart) then shell
2. Open localhost:3000, log in
3. Network: remoteEntry.js 200 for each MFE
4. Console: no shared-module errors
5. Redux: auth.accessToken, tenant, portfolio
6. Reproduce the screen
```

## Git / PR notes

- Each folder is a separate Azure DevOps repo. `git status` at the `Modernize/` root is meaningless.
- Observed integration branch: `deploy_dev`.
- Do not commit `.env`, `coverage/`, or `dist/`.
- Coordinate shell + remote PRs in the description so reviewers deploy them together.

## Related documents

- Architecture: [02-architecture-and-mfe.md](02-architecture-and-mfe.md)
- Testing: [07-testing-and-quality.md](07-testing-and-quality.md)
