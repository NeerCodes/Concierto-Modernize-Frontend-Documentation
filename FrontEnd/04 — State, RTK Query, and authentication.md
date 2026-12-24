# 04 — State, RTK Query, and authentication

## Store ownership

Production state lives in the **root MFE**.

`configureAppStore()` in `src/redux/store.ts`:

- Uses `persistReducer` + `persistStore`.
- Turns off serializable checks for redux-persist actions (`FLUSH`, `REHYDRATE`, `PAUSE`, `PERSIST`, `PURGE`, `REGISTER`).
- Concatenates RTK Query middleware from `cutom-middleware.ts` (filename spelling is historical).

`root-reducer.ts` registers:

**Auth / session APIs:** `registerApi`, `loginApi`, `userApi`

**Domain APIs:** applications, assessment, assessment-report, tenant, portfolio, database, studio (application list/details, database list, build studio, transform), administration (modernize config, mainframe config, admin portfolio, repos, SDLC, rules, users, centralized logs), recommendation, agent, tco

**Slices:** `auth`, `logo`, `detailLogo`, `portfolio`, `tenant`, `applicationData`, `studio`, `dashboard`

Typed hooks are in `src/store/hooks.ts` and re-exported as `containerMFE/StoreHooks`.

## RTK Query pattern

Each service folder follows the same shape:

```text
src/services/<domain>/
  endpoints.ts    # path fragments
  types.ts        # request/response types
  index.ts        # createApi + exported hooks
```

`createApi` uses `baseQueryWithAuth` from `src/services/query-url.ts`.

Most read operations in this codebase are **mutations**, not queries (`useFetchAssessmentsMutation`, `useGetAppLevelReportsMutation`). Call sites typically:

```ts
const [fetchReports, { isLoading }] = useGetAppLevelReportsMutation();
const result = await fetchReports(payload).unwrap();
```

That means cache tags/`providesTags` are used less than in a textbook RTK Query app. Treat these hooks as typed request functions with loading/error flags, and re-fetch explicitly after writes.

Unauthenticated endpoints (login, set-password) use `baseQueryWithoutAuth`.

### `baseQueryWithAuth` behavior

1. `baseUrl` = `VITE_MODERNIZE_HOST`, or `window.location.origin` if the env var is empty.
2. `prepareHeaders` adds `Authorization: Bearer <accessToken>` when present.
3. Sets `Accept-Language` from localStorage.
4. Sets `Content-Type: application/json` unless the body is `FormData` (browser sets the multipart boundary) or a raw `File`/`Blob`.
5. On **401**:
   - If the failing URL is the refresh-token call → debounce redirect to `/login` and clear storage.
   - Else if a refresh token exists → throttled `refreshTokenFunction` (at most once per 5 seconds).
   - The original failed request is **returned as an error**; callers may need to retry after refresh.

`baseQueryWithoutAuth` on 401 clears storage and redirects to login, except for login / set-password URLs which return the error to the form.

## Authentication model

### Username / password

The live `/login` page is the shell’s local `src/component/Login/Login.tsx`.

1. `useGetKeycloakConfigMutation` calls realm-auth. If the realm is external, the browser redirects to Keycloak.
2. Otherwise the form hashes the password (SHA-256) and calls `useLoginMutation`.
3. On success, `loginSuccess` stores user + tokens; tenant and portfolio lists load; navigation goes to the first allowed sidebar route.

`jwt-decode` extracts `roles`, `permissions`, `exp`, `fullName`. Microsoft SSO is also wired (`microsoft-auth`) and returns through the same callback path.

### Keycloak

`/keycloak-callback` reads `code` and the realm from `iss`, completes external IAM auth, dispatches `loginSuccess`, then loads tenants and portfolios.

### Session lifetime

Three overlapping mechanisms keep the session alive:

1. **Proactive refresh** — `useAuthRefreshInterval` schedules refresh 60 seconds before JWT `exp`.
2. **Reactive refresh** — `baseQueryWithAuth` refreshes on 401.
3. **Post-refresh sync** — `TokenRefreshSync` / `useSyncAfterTokenRefresh` reloads portfolios and repairs the current route if permissions changed.

`RootApp` remounts the router tree when the token changes so stale in-memory UI cannot keep using an old identity. Login and callback paths skip remount so the post-login `navigate()` still runs.

Logout / hard 401 clears `localStorage` and sends the user to `/login`.

### Authorization

- **Route gate:** access token present.
- **Menu gate:** permission strings such as `PORTFOLIO_DASHBOARD_VIEW`.
- **Default role:** a user with only `Default role` cannot enter the product modules.
- Administration screens add finer checks (platform configuration, mainframe configuration).

Tokens are held in Redux (persisted). Treat persisted auth as sensitive: XSS in any MFE can read the same origin storage.

## Tenant and portfolio context

After login the shell loads:

- Tenant dropdown → `tenant` slice
- Portfolio list → `portfolio` slice (`selectedPortfolio`)

Header controls can switch tenant (`updateTenantId`) and portfolio. Feature APIs expect those IDs in request bodies. Agent chat reads `tenant_id` and `portfolio_id` from the store.

## How remotes consume APIs

Remotes should not invent a second HTTP stack for production. The Assessment MFE still contains a local `src/services` tree that mirrors the shell pattern. Most report pages import `containerMFE/assessment-services`, but some insight-explorer tag mutations still call the local assessment-report service. Treat the shell as the contract for new work.

When adding an endpoint:

1. Add path + types + `createApi` endpoint in the **shell**.
2. Register reducer + middleware in `root-reducer.ts` and `cutom-middleware.ts` if it is a new `createApi`.
3. Export the hook from the federated service barrel (`src/services/assessment/index.ts`, etc.).
4. Confirm `vite.config.ts` already exposes that barrel.
5. Add the TypeScript declaration in the consuming remote’s `vite-env.d.ts`.
6. Mock the hook in the remote’s `src/__mocks__/containerMFE/...`.

## Agentic / streaming APIs

Agent UI lives in the shell (`src/component/agent`). Chat streaming is **not** RTK Query. `src/services/agent/stream-chat.ts` uses `fetch` + Server-Sent Events, reads the token via `getAuthAccessTokenFromStore()`, and targets the Modernize host. Vite dev-proxies `/modernize-agentic-ai` to the local agent process.

## Local remote stores

Applications, Assessment, and Administration still ship `src/store` for `VITE_STAND_ALONE=true`. Those stores are incomplete compared with the shell (they will not have every RTK API). Prefer federated mode when testing real data.

## Related documents

- MFE imports: [03-runtime-communication.md](03-runtime-communication.md)
- Adding an API: [09-developer-handbook.md](09-developer-handbook.md)
