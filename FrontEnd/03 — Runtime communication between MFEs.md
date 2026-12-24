# 03 — Runtime communication between MFEs

Micro-frontends in this product do **not** use a custom event bus as the primary integration. They share a browser runtime and communicate through the channels below.

## 1. Shared Redux store (primary)

The shell creates one store in `configureAppStore()`:

- `rootReducer` combines auth, tenant, portfolio, application, studio, dashboard slices **and** every RTK Query API reducer.
- `redux-persist` writes the store to `localStorage` under key `root`, blacklisting some API caches (`registerApi`, `loginApi`, `userApi`, `tcoApi`).
- Custom middleware is the list of RTK Query middlewares (`src/redux/cutom-middleware.ts`).

Remotes read and write that store by importing shell modules:

```ts
import { useAppSelector } from 'containerMFE/StoreHooks';
import type { RootState } from 'containerMFE/StoreProvider';
import { setLoading, setQuestionnaire } from 'containerMFE/application-slices';
```

Because `react-redux` is a singleton, `useSelector` inside a remote sees the same Provider the shell mounted.

Standalone remotes create a **local** store (`src/store`). That store is only for isolated boots. Production federated pages use the shell store.

`store-accessor` (`registerAppStore`, `getAuthAccessTokenFromStore`) lets non-React code (SSE chat, helpers) read the token without a hook.

## 2. Federated module imports (primary for APIs and UI)

This is the compile-time contract. Examples from real screens:

```ts
// Assessment report calling shell APIs and PPT export
import { useGetVersionUpgradeDashboardDataMutation } from 'containerMFE/assessment-services';
import { DownloadReport } from 'containerMFE/download-ppt-report';
import { translate } from 'containerMFE/i18n';

// Applications database screen using shared chrome + DB APIs
import { useBreadcrumb } from 'commonMFE/components/molecules';
import { useGetDatabaseByIdMutation } from 'containerMFE/database-services';

// Studio transform flow
import Loader from 'containerMFE/loader';
import { useAllApplicationsQuery } from 'containerMFE/studio-services';
```

Rules of thumb:

- **Data fetching** → shell RTK Query exposes.
- **Design system** → `commonMFE/components/...`.
- **Cross-cutting** → `containerMFE/i18n`, `containerMFE/loader`, `containerMFE/utils/helpers`.

If a remote needs a new hook, add the endpoint in the shell service, export the hook, add the expose if the service file is new, then declare the module in the remote `vite-env.d.ts`.

## 3. URL and React Router

The shell owns the address bar. Deep links are the integration API between product areas:

| User action | URL | Who renders |
| --- | --- | --- |
| Open inventory | `/application` | Applications MFE |
| Open a scan | `/application/scanning/...` | Applications MFE |
| Open assessment | `/assessment` | Assessment MFE |
| Open recommendation | `/recommendations/...` | Assessment `RecommendationApp` |
| Open studio | `/studio/m-upgrade` | Studio MFE |
| Open admin users | `/administration/...` | Administration MFE |

Sidebar clicks `navigate()` to those paths. Remotes also `navigate()` internally for detail pages. Query strings and path params (`:uuid`, `:appId`, `:assessmentId`) carry entity identity. There is no separate “MFE props bus” for the main flows; Applications and Recommendation wrappers do pass `basePath` / `subPath` into the remote component.

`PrivateRoute` in the shell and in each remote both check auth. In federated mode the shell already gated the route; remotes still wrap pages so standalone mode stays protected.

Handoffs between product areas also use React Router `location.state` and query strings (`?appId=&assessmentId=`). When that state would be lost on refresh, screens write **sessionStorage** keys such as:

| Key | Used for |
| --- | --- |
| `studioDbNavigationRow` | Assessment DB report → `/studio/modernize-db/overview` |
| `studioAppMeta` | Studio application context |
| `studioAppPlusDbV2` | Combined app + DB upgrade session |
| `appId_<uuid>`, `assessmentId_<uuid>` | Assessment deep-link fallbacks |
| portfolio draft key | Administration portfolio wizard across language remounts |

## 4. Browser storage and window events

Used for concerns that must survive remounts and cross MFE boundaries without Redux:

| Key / event | Purpose |
| --- | --- |
| redux-persist `root` | Rehydrate auth, tenant, portfolio, feature slices |
| `modernize.language` / `languageSelected` | UI language (`en` / `es`) |
| `modernize:language-changed` | `CustomEvent` so every i18n instance switches together |
| Agent session helpers in the shell | Preserve agent conversation across token-refresh remounts |

i18n bootstrap (shell `src/i18n/index.ts`):

1. Read language from localStorage.
2. Init i18next once.
3. On `languageChanged`, write localStorage and dispatch `modernize:language-changed`.
4. Other listeners call `i18n.changeLanguage`.

Most remotes re-export the shell instance:

```ts
import i18n, { translate, useAppTranslation } from 'containerMFE/i18n';
```

Applications, Assessment, Administration, and Common follow that re-export. Studio still bootstraps a local i18next instance, but it uses the same localStorage keys and the same `modernize:language-changed` event, so a language switch in the shell header still reaches Studio.

Translation **keys are the English source strings**. Catalogs live only in `concierto-modernize-root-MFE/src/i18n/locales/{en,es}/`. See that folder’s README: JSON files stay under 800 lines; a key lives in exactly one category file.

`baseQueryWithAuth` reads the same language keys and sets `Accept-Language` on every API call.

## 5. Shell chrome: layout, breadcrumbs, permissions

`Layout` in the shell renders Sidebar + Header around remote content. Remotes do not draw the product sidebar in federated mode.

Breadcrumbs and header titles are shared through Common MFE hooks (`useBreadcrumb`, `useHeaderTitle`). `useBreadcrumb` is backed by a process-wide `BreadcrumbManager` singleton, so a remote can update shell chrome without Redux. A remote detail page calls `setBreadcrumb([...])`; the shell header displays them.

Sidebar visibility is permission-driven (`sidebar-navigation.ts`). JWT payload is decoded into `roles` and `permissions` on the auth slice. Missing permission hides the tab; `getFirstAvailableSidebarRoute` picks a landing page after login or token refresh.

## What is *not* used as the main bus

- No single-spa parcel props for feature data.
- No iframe embedding of remotes (CSP is `frame-ancestors 'none'`).
- No required `window.postMessage` protocol between remotes.
- Remotes generally do not import each other’s `./App`. They go through the shell URL or shared store.

## Sequence: open an assessment report

```text
1. User clicks Assessment in the shell sidebar
2. Shell navigates to /assessment
3. PrivateRoute confirms accessToken
4. Layout renders; Assessment wrapper lazy-imports assessment/App
5. Browser fetches assessment remoteEntry.js (localhost:9003 or /assm-recom/...)
6. Assessment App renders nested routes (shell Router already exists)
7. Report page calls useGetAppLevelReportsMutation from containerMFE/assessment-services
8. RTK Query uses baseQueryWithAuth → Bearer token from shared store
9. Page imports tables/breadcrumbs from commonMFE
10. Download PPT uses containerMFE/download-ppt-report
```

## Sequence: login then land on first allowed route

```text
1. /login submits credentials (or Keycloak redirect → /keycloak-callback)
2. Auth API returns access + refresh tokens
3. Tokens stored in auth slice (and persisted)
4. JWT decoded → roles, permissions, fullName
5. Tenant and portfolio lists fetched; selections stored
6. preloadAllMfes() starts remote imports
7. Navigate to getFirstAvailableSidebarRoute(permissions)
8. RootApp may remount App when the token appears; login path is excluded so navigate() is not lost
```

## Practical debugging checklist

1. Is the shell on `:3000` and is the needed remote serving ` /assets/remoteEntry.js`?
2. Does the remote’s Network tab show `containerMFE` and `commonMFE` entries loading?
3. Is `state.auth.accessToken` present in Redux DevTools?
4. Are you accidentally running the remote standalone (`VITE_STAND_ALONE=true`) while expecting shell APIs?
5. After a shell expose rename, did every remote `vite-env.d.ts` and import path get updated?

## Related documents

- Store and APIs: [04-state-api-auth.md](04-state-api-auth.md)
- Domain flows: [08-domain-workflows.md](08-domain-workflows.md)
