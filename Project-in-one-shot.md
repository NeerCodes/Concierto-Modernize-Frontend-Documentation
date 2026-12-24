# Concierto Modernize: Front-End Documentation

How the frontend is built, how the micro frontends (MFEs) work together, and how state, linting and testing are set up. Written from the source code as of 24 December 2026.

## Contents

1. [The project in one minute](#1-the-project-in-one-minute)
2. [Technology stack](#2-technology-stack)
3. [Architecture](#3-architecture)
4. [Application workflow](#4-application-workflow)
5. [How the MFEs communicate](#5-how-the-mfes-communicate)
6. [Redux store](#6-redux-store)
7. [RTK Query: calling the backend](#7-rtk-query-calling-the-backend)
8. [Linting and formatting](#8-linting-and-formatting)
9. [Testing with Jest](#9-testing-with-jest)
10. [Running, building and deploying](#10-running-building-and-deploying)
11. [How-to recipes](#11-how-to-recipes)
12. [Known gaps and things to watch](#12-known-gaps-and-things-to-watch)
13. [Glossary](#13-glossary)

---

## 1. The project in one minute

Concierto Modernize helps a company modernize its existing applications and databases. A user registers an application, scans it, reviews an assessment, approves a recommended modernization path, and then carries out the transformation.

The user sees **one website**, but it is made of **six separate React projects**. Each has its own Git repository, build and tests. One of them, the **Root MFE**, is the "shell": it handles login, layout, routing and shared data, and loads the others in the browser when they are needed.

> **Analogy:** the Root MFE is a shopping mall. It provides the entrance, corridors and security. The other MFEs are shops inside it. They are built separately but use the mall's shared services.

Three ideas explain most of the codebase:

- **Module Federation** lets one project import code from another project *at runtime*.
- **One Redux store**, created by Root, is shared by every MFE.
- **RTK Query services** live mostly in Root, and the other MFEs import the ready-made hooks.

---

## 2. Technology stack

### Frontend

| Area | Technology | Used for |
|---|---|---|
| UI | React 19, TypeScript | Components and type safety |
| Build tool | Vite (v7; Studio uses v6) | Dev server and production bundles |
| Micro frontends | `@originjs/vite-plugin-federation` | Sharing code between projects at runtime |
| Routing | React Router 8 | Pages and navigation |
| State | Redux Toolkit, React Redux | Shared application state |
| API calls | RTK Query (part of Redux Toolkit) | HTTP requests and generated hooks |
| Persistence | redux-persist | Keeping state after a page refresh |
| Styling | Tailwind CSS | v3 in Root, Applications, Assessment, Studio; v4 in Administration, Common |
| Forms | Formik, Yup | Form state and validation |
| Languages | i18next, react-i18next | English and Spanish |
| Charts | Nivo, D3, Highcharts, ECharts | Varies by MFE |
| Reports | pptxgenjs, jsPDF | PowerPoint and PDF exports |
| Testing | Jest, React Testing Library | Unit and component tests |
| Code quality | ESLint 9, Prettier, SonarQube config | Linting, formatting, analysis |
| Hosting | Docker, Nginx | Serving the built files |

### Related backend projects in this workspace

| Folder | Technology | Purpose |
|---|---|---|
| `modernize-assessment-agentic-ai` | Python, FastAPI, LangGraph, LangChain | AI chat assistant used by the agent screens |
| `ai-scanner` | Python | AI code scanning: code quality, cloud readiness, containerization, open-source vulnerabilities |

Other backend services (admin, auth, scanning, assessment) are called over HTTP. Their code is not in this workspace.

---

## 3. Architecture

### The six MFEs

| Project folder | Federation name used by others | Port | Responsibility |
|---|---|---|---|
| `concierto-modernize-root-MFE` | `containerMFE` | 3000 | Shell: login, layout, routing, dashboard, store, API services, translations, AI agent screens |
| `concierto-modernize-common-Dashboard-MFE` | `commonMFE` | 9001 | Shared UI library: buttons, tables, modals, breadcrumb, header title |
| `concierto-modernize-applications-MFE` | `application` | 9002 | Application and database inventory, scanning |
| `concierto-modernize-assessment-MFE` | `assessment` | 9003 | Assessment reports **and** recommendations |
| `concierto-modernize-administration-MFE` | `adminMFE` | 9004 | Tenants, portfolios, users, roles, repositories, rules, configuration |
| `concierto-modernize-studio-MFE` | `studioMFE` | 9005 | Design Studio: upgrade, containerize, modernize databases |

### The big picture

```mermaid
flowchart TB
    User([User browser]) --> Root

    subgraph Shell["Root MFE - containerMFE"]
        Root["Login, layout, routes"]
        Store[("Redux store")]
        Services["RTK Query services"]
        I18n["Translations"]
    end

    Root -->|"/application"| App["Applications MFE"]
    Root -->|"/assessment and /recommendations"| Assess["Assessment MFE"]
    Root -->|"/administration"| Admin["Administration MFE"]
    Root -->|"/studio"| Studio["Studio MFE"]

    App & Assess & Admin & Studio -.->|"store, API hooks, i18n"| Shell
    App & Assess & Admin & Studio & Root -.->|"UI components"| Common["Common MFE"]

    Services --> API["Backend services"]
```

Solid arrows from Root mean "loads this page". Dotted arrows mean "imports shared code from".

**The relationship goes both ways.** Root loads the feature MFEs, and the feature MFEs import the store hooks and API services back from Root. As a result, a feature MFE normally cannot run properly unless Root and Common are also available.

### Folder layout of the Root MFE

```text
src/
  main.tsx            Starts the app: StoreProvider > RootApp
  root-app.tsx        Remounts the app when the token or language changes
  App.tsx             All top-level routes
  routes/             Page wrappers and PrivateRoute (login guard)
  component/
    layout/           Sidebar and Header
    mfe/              Lazy loaders for the remote MFEs, plus the dashboard
    agent/            AI agent screens
    Login/            Login and password screens
  redux/              Store, root reducer, middleware, slices
  services/           RTK Query APIs, one folder per domain
  store/              Typed hooks and store access from outside React
  i18n/               English and Spanish translations
  __mocks__/          Fake modules used by Jest
```

---

## 4. Application workflow

### 4.1 Business workflow

```mermaid
flowchart LR
    A["1. Log in"] --> B["2. Pick tenant and portfolio"]
    B --> C["3. Add application or database"]
    C --> D["4. Scan"]
    D --> E["5. Review assessment"]
    E --> F["6. Approve recommendation"]
    F --> G["7. Transform in Studio"]
    G --> H["8. Reports and dashboard"]
```

| Step | Owned by |
|---|---|
| 1, 2 and the dashboard | Root |
| Tenant, portfolio, user and repository setup | Administration |
| 3 and 4 | Applications |
| 5 and 6 | Assessment |
| 7 | Studio |

### 4.2 What happens when the site opens

1. `main.tsx` renders `StoreProvider`, which creates the Redux store.
2. `PersistGate` waits until saved state has been restored from `localStorage`.
3. `RootApp` renders `App`, which matches the URL to a route.
4. `PrivateRoute` checks for `auth.accessToken`. Without one, the user is sent to `/login`.
5. If the user is logged in, `PrivateRoute` draws the sidebar and header around the page.
6. The page's MFE is downloaded with `React.lazy` and rendered in the content area.

### 4.3 Login

```mermaid
sequenceDiagram
    actor U as User
    participant L as Login page
    participant API as Backend
    participant S as Redux store

    L->>L: Preload all feature MFEs
    L->>API: Get realm configuration
    alt External identity provider
        API-->>L: Keycloak URL
        L->>U: Redirect to Keycloak
        U->>L: Return to /keycloak-callback with a code
        L->>API: Exchange the code for tokens
    else Internal login
        U->>L: Enter email and password
        L->>API: Login request
    end
    API-->>S: loginSuccess saves user and tokens
    L->>API: Get tenants, then portfolios
    API-->>S: Save lists, select the first of each
    L->>U: Open the first page the user may access
```

Roles and permissions are read from the JWT access token. The sidebar uses permissions such as `APP_VIEW` and `ASSESSMENT_VIEW` to decide which menu items to show.

### 4.4 Keeping the user logged in

- `useAuthRefreshInterval` refreshes the token **one minute before it expires**.
- If an API still returns 401, the base query also triggers a refresh, at most once every 5 seconds.
- If the refresh itself is rejected with a 401, `localStorage` is cleared and the user returns to `/login`.
- When a new token arrives, `RootApp` remounts the app so that permissions are re-evaluated.

---

## 5. How the MFEs communicate

There are five mechanisms. The first two do most of the work.

| # | Mechanism | Use it for |
|---|---|---|
| 1 | Module Federation | Sharing code: pages, components, hooks |
| 2 | Shared Redux store | Sharing data: user, tenant, portfolio, selected application |
| 3 | URL and route props | Deciding which page is showing |
| 4 | Browser custom events | Breadcrumb, header title and language changes |
| 5 | Browser storage | Surviving a refresh |

### 5.1 Module Federation

Each project's `vite.config.ts` states what it **exposes** and which **remotes** it uses. The build creates `remoteEntry.js`, a small index of the exposed modules.

**The Assessment MFE exposes its pages:**

```ts
federation({
    name: 'assessment',
    exposes: {
        './App': './src/App',
        './RecommendationApp': './src/RecommendationApp',
        './tableActions': './src/components/table-actions/index',
    },
    // remotes and shared omitted
});
```

**Root lists it as a remote and loads it on demand:**

```tsx
const AssessmentMfe = lazy(() => import('assessment/App'));

export default function Assessment() {
    return <AssessmentMfe />;
}
```

```mermaid
sequenceDiagram
    actor U as User
    participant R as Root
    participant A as Assessment server
    U->>R: Open /assessment
    R->>A: Fetch remoteEntry.js
    A-->>R: List of exposed modules
    R->>A: Fetch the App code
    A-->>R: JavaScript chunks
    R->>U: Show the page inside the Root layout
```

**What each project offers:**

| Project | Main exposed modules |
|---|---|
| Root | `StoreProvider`, `StoreHooks`, `redux-slices`, `*-services`, `studio-actions`, `i18n`, `loader`, PowerPoint report modules |
| Common | `components/atoms`, `components/molecules`, `components/organisms`, `components/templates`, `hooks/breadcrumb`, `hooks/header-title`, `utils` |
| Applications | `App`, `component/Application` |
| Assessment | `App`, `RecommendationApp`, `tableActions` |
| Administration | `App`, `mspsSlice` |
| Studio | `App` |

**Shared libraries.** All six configs mark these as `singleton`: `react`, `react-dom`, `react-redux`, `@reduxjs/toolkit`, `react-router`, `react-inlinesvg`, `i18next`, `react-i18next`. This matters because React context only works across MFEs when they all use the *same copy* of the library. Two copies of `react-redux`, for example, would mean a remote could not see Root's store.

### 5.2 The shared Redux store

Root loads each remote's `App`, **not** its `main.tsx`. The remote is therefore rendered inside Root's `<Provider>` and automatically uses Root's store.

```tsx
// In the Applications MFE
import { useFetchComponentsMutation } from 'containerMFE/application-services';
import { setSelectedApplication } from 'containerMFE/application-slices';

const permissions = useSelector((state: RootState) => state.auth.permissions);
dispatch(setSelectedApplication(application));
```

If Applications saves the selected application, any other MFE can read it immediately from `state.applicationData.selectedApplication`.

Each remote's `main.tsx` is only used when that project is opened on its own. It then loads `containerMFE/StoreProvider`. Administration, Applications and Assessment can also use a local store when `VITE_STAND_ALONE=true`.

### 5.3 Routing

Root owns the single `BrowserRouter` and the first part of the URL. Each remote defines only the `<Routes>` below it.

| URL | Handled by |
|---|---|
| `/dashboard` | Root |
| `/application/*` | Applications |
| `/assessment/*` | Assessment (`App`) |
| `/recommendations/*` | Assessment (`RecommendationApp`) |
| `/administration/*` | Administration |
| `/studio/*` | Studio |
| `/agentic`, `/assessment-agent`, `/tco-agent` | Root (AI agent screens) |

### 5.4 Browser events

| Event | Sent by | Effect |
|---|---|---|
| `breadcrumbsChanged` | Common's breadcrumb hook | Updates the breadcrumb wherever it is displayed |
| `headerTitleChanged` | Common's header-title hook | Updates the page title in the header |
| `modernize:language-changed` | Root's i18n module | Keeps the language in sync |
| `errorBoundaryToast` | Administration | Shows an error toast (used inside Administration only) |

### 5.5 Translations

Root owns every translation file. Other MFEs re-export `containerMFE/i18n`, so all of them share one language setting. API calls also send the chosen language in the `Accept-Language` header.

---

## 6. Redux store

### 6.1 The concept

Redux keeps shared data in one central object, the **store**.

```mermaid
flowchart LR
    C["Component"] -->|"dispatch(action)"| R["Reducer in a slice"]
    R -->|"new state"| S[("Store")]
    S -->|"useSelector"| C
```

| Term | Meaning |
|---|---|
| Store | The object holding all shared state |
| Slice | One section of the store plus the functions that change it |
| Action | A message describing what happened |
| Reducer | The function that applies an action to the state |
| Selector | A function that reads a value from the state |
| Middleware | Code that runs between dispatching an action and the reducer |

### 6.2 Files

| File in the Root MFE | Role |
|---|---|
| `src/redux/store.ts` | Creates the store and sets up persistence |
| `src/redux/root-reducer.ts` | Combines all slices and API reducers |
| `src/redux/cutom-middleware.ts` | Lists the RTK Query middleware (the filename has a typo) |
| `src/redux/store-provider.tsx` | React component that supplies the store |
| `src/redux/slices/` | The slices |
| `src/store/hooks.ts` | Typed `useAppSelector` and `useAppDispatch` |
| `src/store/store-accessor.ts` | Reads the token outside React, for example in the chat stream |

### 6.3 What is in the store

| State key | Contents |
|---|---|
| `auth` | User, access and refresh tokens, roles, permissions |
| `tenant` | Tenant list and selected tenant |
| `portfolio` | Portfolio list, selected portfolio, pagination |
| `applicationData` | Selected application, application being edited, questionnaire |
| `studio` | Application details, versions, jobs, database details |
| `dashboard` | Dashboard data |
| `logo`, `detailLogo` | Branding |
| `applicationsApi`, `assessmentApi`, and others | 25 RTK Query API sections |

### 6.4 Example slice

This is shortened from `authSlice.ts`:

```ts
const authSlice = createSlice({
    name: 'auth',
    initialState,
    reducers: {
        loginSuccess(state, action) {
            const { user, accessToken, refreshToken } = action.payload;
            const tokenData = decodeTokenData(accessToken);

            state.user = { ...user, fullName: tokenData.fullName };
            state.accessToken = accessToken;
            state.refreshToken = refreshToken;
            state.isLoggedIn = true;
            state.permissions = tokenData.permissions;
        },
    },
});
```

It looks as if the state is modified directly. Redux Toolkit uses the Immer library to turn this into a safe, immutable update.

### 6.5 Persistence

`redux-persist` saves the store to `localStorage` and restores it after a refresh.

- `registerApi`, `loginApi`, `userApi` and `tcoApi` are excluded. Everything else is saved.
- On restore, `authSlice` checks the token. If it has expired, the auth state is reset.
- `studio.appDetails` is also copied to `sessionStorage`, because `localStorage` is shared between browser tabs and another tab could overwrite it.

---

## 7. RTK Query: calling the backend

### 7.1 Why it is used

Without RTK Query, each API call needs its own `fetch`, loading flag, error handling and token header. With RTK Query you describe the endpoint once and it **generates a React hook** that does all of this.

### 7.2 Structure of a service

```text
src/services/
  query-url.ts          Shared base query: host, token, language, 401 handling
  methods.ts            GET, POST, PUT, DELETE, PATCH
  applications/
    endpoints.ts        URLs
    types.ts            Request and response types
    index.ts            createApi and exported hooks
```

A complete small example, slightly trimmed from the tenant service:

```ts
const tenantApi = createApi({
    reducerPath: 'tenantApi',        // its key in the store
    baseQuery: baseQueryWithAuth,    // adds the token
    endpoints: ({ mutation }) => ({
        getTenantDropdown: mutation({
            query: () => ({
                url: '/modernize-admin/api/v1/tenants/dropdown',
                method: METHODS.GET,
            }),
        }),
    }),
});

export const { useGetTenantDropdownMutation } = tenantApi;
```

The hook name is generated: `use` + `GetTenantDropdown` + `Mutation`.

### 7.3 The life of a request

```mermaid
sequenceDiagram
    participant C as Component in any MFE
    participant H as Generated hook
    participant B as baseQueryWithAuth
    participant API as Backend
    participant S as Store

    C->>H: fetchData(params)
    H->>S: Pending, isLoading is true
    H->>B: Build the request
    B->>S: Read the access token
    B->>API: Send with Authorization and Accept-Language
    alt Success
        API-->>S: Fulfilled, save the result
    else 401 Unauthorized
        API-->>B: 401
        B->>S: Start a token refresh
        B-->>S: Rejected, save the error
    end
    S-->>C: Re-render with data or error
```

After a 401 the token is refreshed, but **the failed request is not sent again automatically**.

There are two base queries:

- `baseQueryWithAuth` adds the bearer token. Use it for almost everything.
- `baseQueryWithoutAuth` is for login and similar public calls.

### 7.4 Query or mutation?

| | Query | Mutation |
|---|---|---|
| Runs | Automatically when the component renders | When you call the function |
| Cached | Yes | No |
| Normally used for | Reading data | Creating, updating, deleting |

**Project convention to know:** most endpoints here are declared as mutations, *including many that only read data*. The Root services contain roughly 426 mutations and 57 queries. This gives developers manual control over when a call happens, but those reads get no caching or automatic refetching. For new read endpoints, consider `query`.

Typical usage:

```tsx
const [getPortfolioList, { isLoading }] = useGetPortfolioListMutation();

const load = async () => {
    try {
        const result = await getPortfolioList({ tenantId }).unwrap();
        dispatch(setPortfolios(result.data));
    } catch (error) {
        // show a toast
    }
};
```

`.unwrap()` returns the data directly and throws on failure, so `try/catch` works as expected.

### 7.5 Slices that react to API calls

A slice can listen for an API result without the component doing anything:

```ts
builder.addMatcher(
    applicationsApi.endpoints.fetchApplicationById.matchFulfilled,
    (state, action) => {
        state.selectedApplication = action.payload?.data;
    },
);
```

### 7.6 The exception: AI chat streaming

The AI assistant sends its answer piece by piece, so `services/agent/stream-chat.ts` uses `fetch` with Server-Sent Events instead of RTK Query. The backend sends `delta` events with text, then `done`, or `error`.

---

## 8. Linting and formatting

Three tools do three different jobs:

| Tool | Question it answers | Config |
|---|---|---|
| ESLint | Is this code likely to be wrong? | `eslint.config.js` |
| Prettier | Is this code formatted consistently? | `.prettierrc.json` |
| TypeScript | Are the types correct? | `tsconfig.app.json` |

### 8.1 ESLint

All six projects use essentially the same ESLint 9 "flat" config for `.ts` and `.tsx` files:

| Rule set | What it catches |
|---|---|
| `@eslint/js` recommended | Common JavaScript mistakes |
| `typescript-eslint` recommended | Unsafe or unused TypeScript, such as `any` |
| `react-hooks` recommended | Hooks called conditionally, missing `useEffect` dependencies |
| `react-refresh` | Exports that break hot reload (warning only) |
| `storybook` | Story file problems (Studio only) |

### 8.2 Prettier

Shared style: semicolons, single quotes, 4-space indentation, 100-character lines, trailing commas. Import statements are sorted automatically.

### 8.3 Commands

```bash
pnpm format                                      # format all files (every project)
pnpm lint                                        # Common MFE only
pnpm exec eslint .                               # all other projects
pnpm exec eslint . --fix                         # fix what can be fixed automatically
pnpm exec tsc -p tsconfig.app.json --noEmit      # type check
```

Nothing runs these for you: there are no Git pre-commit hooks, and `vite build` does not check types. Run them before opening a pull request.

---

## 9. Testing with Jest

### 9.1 The tools

| Tool | Role |
|---|---|
| Jest | Finds and runs tests, provides `expect` and mocks |
| `ts-jest` | Converts TypeScript so Jest can run it |
| `jsdom` | Simulates a browser inside Node.js |
| React Testing Library | Renders components and finds elements as a user would |
| `user-event` | Simulates clicks and typing |
| `jest-dom` | Adds checks such as `toBeInTheDocument()` |

### 9.2 What happens when you run `pnpm test`

```mermaid
flowchart TD
    A["pnpm test"] --> B["Read jest.config.js"]
    B --> C["Find *.test.ts and *.test.tsx files"]
    C --> D["ts-jest converts TypeScript and import.meta.env"]
    D --> E["Replace remote MFEs, CSS and images with mocks"]
    E --> F["Run setupTests.ts"]
    F --> G["Run tests in jsdom"]
    G --> H["Pass or fail report"]
```

### 9.3 Three problems the setup solves

**1. Remote MFEs do not exist during tests.** `commonMFE/components/atoms` is only available in a browser. `moduleNameMapper` replaces it with a local fake:

```js
moduleNameMapper: {
    '^commonMFE/components/atoms$': '<rootDir>/src/__mocks__/commonMFE/components/atoms.tsx',
    '^assessment/App$': '<rootDir>/src/__mocks__/assessmentApp.ts',
    '\\.(css|less|scss|sass)$': 'identity-obj-proxy',
}
```

Each project can therefore be tested alone, with no other MFE running.

**2. Jest does not understand `import.meta.env`.** This is Vite syntax. A small transformer rewrites it to `process.env`.

**3. jsdom lacks some browser features.** `setupTests.ts` supplies fakes for `matchMedia`, `ResizeObserver`, `IntersectionObserver`, `localStorage` and `sessionStorage`.

### 9.4 Examples from the project

**Testing a slice.** Give the reducer a state and an action, then check the result:

```ts
it('updates user.tenantId when user is set', () => {
    const state = { ...initialState, user: { id: '1', tenantId: 'old-tenant' } as any };

    const result = reducer(state, updateTenantId({ tenantId: 'new-tenant' }));

    expect(result.user).toEqual({ id: '1', tenantId: 'new-tenant' });
});
```

**Testing an RTK Query API.** Mock the base query so no real request is sent:

```ts
const mockBaseQuery = jest.fn().mockResolvedValue({ data: {} });

jest.mock('../../query-url', () => ({
    baseQueryWithAuth: (...args: any[]) => mockBaseQuery(...args),
}));

it('calls the base query', async () => {
    const store = buildStore(); // small store with only this API
    await store.dispatch(tenantApi.endpoints.getTenantDropdown.initiate(undefined));
    expect(mockBaseQuery).toHaveBeenCalled();
});
```

**Testing a component.** Render it and check what the user sees:

```tsx
it('renders a public page when not authenticated', () => {
    render(
        <MemoryRouter initialEntries={['/login']}>
            <Routes>
                <Route
                    path="/login"
                    element={
                        <PrivateRoute isPublic>
                            <div data-testid="public-child">Login Page</div>
                        </PrivateRoute>
                    }
                />
            </Routes>
        </MemoryRouter>,
    );
    expect(screen.getByTestId('public-child')).toBeInTheDocument();
});
```

For components that need Redux, `src/test-utils/test-utils.tsx` in Root provides a custom `render`, `createMockStore` and `createMockAuthStore`.

### 9.5 Test files and coverage targets

| Project | Test files | Jest | Global coverage target |
|---|---|---|---|
| Root | 435 | 29 | 90% statements and lines |
| Assessment | 425 | 30 | 90% |
| Studio | 358 | 29 | 70% |
| Applications | 178 | 30 | 90% in `jest.config.js`; 70% in the config used by `test:coverage` |
| Administration | 161 | 30 | 90% |
| Common | 159 | 30 | 90% |

These are the configured targets, not measured results. Some files have their own thresholds, and some folders are excluded. Root, for example, excludes `src/services` and `src/component/agent` from coverage.

### 9.6 Commands

```bash
pnpm test                         # run everything once
pnpm test:watch                   # re-run on save
pnpm test:coverage                # run and check coverage targets
pnpm test authSlice               # only files whose path matches "authSlice"
pnpm test -t "logout"             # only tests whose name matches "logout"
```

---

## 10. Running, building and deploying

### 10.1 Run locally

In **each** of the six project folders, in its own terminal:

```bash
pnpm install
pnpm devstart
```

Then open `http://localhost:3000`.

`devstart` builds the project and serves the result. This is needed because the federation plugin only generates `remoteEntry.js` during a build, so a remote started with plain `pnpm dev` cannot be loaded by the others. After changing a remote, run its `devstart` again.

**To work on one feature without starting everything,** use a mode other than `development`. Remotes are then loaded from the server in `VITE_MODERNIZE_HOST`. The `dev` scripts in Applications and Studio already do this with `--mode dev-local`.

### 10.2 Environment variables

| Variable | Purpose |
|---|---|
| `VITE_MODERNIZE_HOST` | Base address for APIs and deployed remotes |
| `VITE_COMMON_MFE`, `VITE_CONTAINER_MFE`, and similar | Path to each remote's `remoteEntry.js` |
| `VITE_APP_*_SERVICE_URL` | Backend service paths |
| `VITE_STAND_ALONE` | `true` runs an MFE without the shell; currently `false` |
| `VITE_PORT` | Dev server port |

`VITE_` values are built into the public JavaScript. **Never put secrets in them.**

### 10.3 Deployment

```mermaid
flowchart LR
    A["Azure DevOps repository"] --> B["Docker: pnpm install and build"]
    B --> C["Nginx image with the dist folder"]
    C --> D["Served on port 3000"]
```

This describes the Root MFE's Dockerfile and Nginx config. The caching rules are important for MFEs:

- `remoteEntry.js` is cached for only 60 seconds, so new releases are picked up quickly.
- Files with a hash in their name are cached for a year, because their name changes when their content does.

Because each MFE is built separately, one can be released without rebuilding the others, as long as its exposed modules stay compatible.

---

## 11. How-to recipes

### Add an API endpoint

1. Add the URL to the domain's `endpoints.ts` in `root-MFE/src/services/`.
2. Add request and response types to `types.ts`.
3. Add the endpoint in `index.ts` and export its hook.
4. Export the hook from the domain's parent `index.ts` if it has one.
5. For a **new API**, add its reducer to `root-reducer.ts` **and** its middleware to `cutom-middleware.ts`.
6. Rebuild Root, then import the hook from `containerMFE/<domain>-services`.
7. Add the hook to the consuming MFE's Jest mock and, where used, its `vite-env.d.ts` types.

### Add a slice

1. Create it with `createSlice` in `root-MFE/src/redux/slices/`.
2. Add it to `root-reducer.ts`.
3. Expose it in Root's `vite.config.ts` if other MFEs need its actions.
4. Decide whether it should be persisted. It will be, unless you add it to the blacklist.

### Add a new MFE

1. Copy the federation setup from an existing MFE and choose a free port.
2. Expose `./App`, keeping the same `shared` list.
3. Add it to `remotes` in Root's `vite.config.ts`, with its path variable in `.env`.
4. Create a lazy wrapper in `src/component/mfe/` and a route in `App.tsx`.
5. Add the sidebar item and permission, the preload entry, a Jest mock and an Nginx route.

### Troubleshooting

| Symptom | Likely cause |
|---|---|
| `Failed to fetch dynamically imported module` | That remote is not running, or was started with `dev` instead of `devstart` |
| `Invalid hook call` or missing Redux context | Two copies of React or React Redux; compare the `shared` lists and versions |
| Your change does not appear | The remote was not rebuilt, or `remoteEntry.js` is cached |
| `isLoading` never becomes true | The API's reducer is not in `root-reducer.ts` |
| Jest: `Cannot find module 'containerMFE/...'` | Add a mock and a `moduleNameMapper` entry |
| Strange old data after an update | Clear `localStorage`, which holds the persisted store |

---

## 12. Known gaps and things to watch

Found while reading the code for this document. None were changed.

**Worth fixing**

| Finding | Effect |
|---|---|
| Seven APIs are not registered in the store: `realmApi`, `llmConfigApi`, `logoApi`, `mspsApi`, `graphdbConfigurationApi`, `applicationApi`, `adminTenantApi` | Requests are sent, but `isLoading` and similar flags never update. `Users.tsx` in Administration relies on this flag for `realmApi`. RTK also throws an error about this in development mode. |
| `dashboardApi` has middleware but no reducer | Same loading-flag problem. The dashboard currently uses only the trigger function, so it is not affected today. |
| `assessment-slice` is exposed but not in the root reducer | `setSelectedAssessment` has no effect, and `state.assessment` is always empty in the Assessment MFE. |
| Requests that fail with 401 are not retried after the refresh | The user may see an error and need to repeat the action. |

**Worth knowing**

- **Tokens are in `localStorage`**, because the `auth` slice is persisted. Any script running on the page could read them, so preventing cross-site scripting is especially important.
- **Most API state is persisted too**, since only four APIs are excluded. This can use up storage or restore stale data.
- **`providesTags` on mutations does nothing**, as in the portfolio service. Tags only work on queries.
- **Root's `TESTING.md` is outdated.** It describes Vitest, but the project runs Jest.
- **`services/middleware.ts` is unused** outside its own test.
- **Only Common has a `lint` script**, and no pre-commit hooks or pipeline files are stored in the six repositories. Checks may still be configured in Azure DevOps itself.
- **Tool versions differ** between MFEs (Tailwind 3 and 4, Jest 29 and 30, Vite 6 and 7, federation plugin 1.3.6 and 1.4).

---

## 13. Glossary

| Term | Meaning |
|---|---|
| MFE | Micro frontend: an independently built part of the website |
| Shell, host or container | The Root MFE, which loads the others |
| Remote | An MFE loaded by another one |
| `remoteEntry.js` | The index file listing what a remote exposes |
| Singleton | A library of which only one copy may be loaded |
| RTK | Redux Toolkit, the standard way to write Redux |
| RTK Query | The part of RTK that handles API calls |
| Tenant | A customer organization |
| Portfolio | A group of applications within a tenant |
| Realm | A login domain in Keycloak |
| Pathway | A recommended way to modernize an application |
| JWT | The signed login token that carries roles and permissions |
| SSE | Server-Sent Events, used to stream AI answers |
| TCO | Total cost of ownership |
