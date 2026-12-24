# 10 — Interview questions

Use these to interview candidates **or** to rehearse a handover. Expected answers refer to this Modernize frontend, not generic React trivia.

Scoring hint: a strong candidate explains **runtime behavior** (who loads whom, where state lives, how a 401 is handled), not only library names.

---

## A. Architecture and Module Federation

**1. Why is this frontend split into multiple MFEs instead of one React SPA?**  
Expected: independent deploy of inventory, assessment, studio, admin; separate repos and teams; shell keeps auth/layout consistent; shared UI in Common. Tradeoff: runtime coupling through federation contracts and deploy order.

**2. What is the difference between the root MFE and the Common MFE?**  
Expected: Root is the container — routing, auth, store, APIs, i18n, dashboard, agents. Common is a component library remote (`commonMFE`) exposing atoms/molecules/organisms. The product dashboard lives in the shell, despite Common’s folder name.

**3. Explain `remoteEntry.js`.**  
Expected: Federation manifest the host loads first. It describes exposes and shared scopes. nginx caches it briefly so deploys are picked up; hashed chunks can be cached long-term.

**4. How does the shell decide the remote URL in local vs production?**  
Expected: `resolveRemote`: in Vite `development` mode, `http://localhost:<port>/assets/remoteEntry.js`; otherwise `VITE_MODERNIZE_HOST + VITE_*_MFE` path (`/app-scan/...`, `/assm-recom/...`, …).

**5. Why are React, ReactDOM, React-Redux, RTK, React Router, and i18next federation singletons?**  
Expected: one React runtime for hooks; one Redux context; one router history; one i18n instance. Duplicate React → invalid hook call.

**6. The shell loads Assessment, and Assessment loads `containerMFE/StoreProvider`. Is that a circular dependency? Why does it work?**  
Expected: yes, bidirectional federation. Each side loads the other’s `remoteEntry` and then the expose. It works if singletons and URLs are correct.

**7. What does a remote’s `main.tsx` do in production when the user is on the shell?**  
Expected: nothing. The shell lazy-imports `assessment/App` (the expose). `main.tsx` runs only when the remote origin is opened directly.

**8. What is `VITE_STAND_ALONE`?**  
Expected: standalone remote boot with a local store and often a local router, versus federated boot that uses the shell store. Production hosts containing `cmodernize.com` force federated routing in some remotes.

**9. Why does the production build set `renderBuiltUrl` to relative?**  
Expected: a remote chunk executed on the shell page must resolve sibling assets against the remote’s URL, not the shell’s `/assets`.

**10. Why is `modulePreload` disabled?**  
Expected: the shell cannot know remote chunk graphs at its own build time; incorrect preloads 404.

**11. Name the six remotes/shell ports and production path prefixes.**  
Expected: 3000 `/`, 9001 `/common`, 9002 `/app-scan`, 9003 `/assm-recom`, 9004 `/admin`, 9005 `/studio`.

**12. Assessment exposes both `./App` and `./RecommendationApp`. Why?**  
Expected: shell routes `/assessment/*` and `/recommendations/*` separately, one deployable.

**12a. Applications `pnpm run dev` does not load localhost remotes. Why?**  
Expected: that script uses `--mode dev-local`. `resolveRemote` only returns localhost URLs when `mode === 'development'`. Use `devstart` or change the mode.

**13. What breaks if you deploy a remote that imports a new shell hook before the shell is deployed?**  
Expected: runtime failure loading the expose / undefined hook. Deploy shell (or common) first for additive contract changes.

**14. How does a hard refresh on `/assessment/xyz` still work?**  
Expected: shell nginx `try_files` to `index.html`; client router then mounts Assessment. Remote nginx proxies `/assessment/` to the shell.

---

## B. Communication and state

**15. How do MFEs share authentication state?**  
Expected: shell Redux `auth` slice, persisted, singleton `react-redux`. Remotes use the same Provider. Token also readable via `store-accessor`.

**16. List the main communication channels between MFEs.**  
Expected: shared store; federated imports; URL/router; localStorage + `modernize:language-changed`; shell layout/breadcrumbs. Not iframes, not a custom event bus as the primary path.

**17. Where should a new API call be implemented, and why?**  
Expected: root `src/services`, RTK Query, then federated export. Centralizes auth headers, refresh, language, and base URL.

**18. Why do many “GET” operations use `useXMutation` instead of `useXQuery`?**  
Expected: historical pattern in this codebase; explicit trigger, `unwrap()`, less tag-cache usage. A candidate should notice this rather than assume textbook Query usage.

**19. What is in `rootReducer` besides feature slices?**  
Expected: every RTK Query `reducerPath`. Middleware list must stay in sync.

**20. What does redux-persist store, and what is blacklisted?**  
Expected: localStorage key `root`; API caches such as login/register/user/tco are blacklisted so stale tokens/responses are not treated as source of truth the same way.

**21. How do breadcrumbs work across MFEs?**  
Expected: Common `useBreadcrumb`; remote sets items; shell header reads the shared hook/provider.

**22. How is language kept in sync?**  
Expected: localStorage + i18next singleton + `CustomEvent('modernize:language-changed')`. API `Accept-Language` reads the same keys. Catalogs live in the shell; remotes re-export `containerMFE/i18n`. Keys are English source strings.

---

## C. Auth and security

**23. Walk through login success.**  
Expected: tokens stored, JWT decoded to roles/permissions, tenants/portfolios loaded, remotes preloaded, navigate to first allowed sidebar route.

**24. How is the access token refreshed?**  
Expected: proactive timer 60s before `exp`; reactive 401 handler with 5s throttle; refresh failure → clear storage → `/login`. Original request is not automatically replayed.

**25. Why does `RootApp` remount `App` on token change, and when does it refuse to remount?**  
Expected: drop stale UI after identity change; skip remount on login/callback so `navigate()` is not destroyed mid-login.

**26. What is the difference between authentication and authorization in this UI?**  
Expected: token gates `PrivateRoute`; permission strings gate sidebar and some admin menus; `Default role` only → no-rule page.

**27. Where is the Bearer token attached?**  
Expected: `baseQueryWithAuth` `prepareHeaders` from `state.auth.accessToken`.

**28. What CSP / framing headers does nginx set, and why?**  
Expected: `frame-ancestors 'none'`, `X-Frame-Options: DENY` — remotes are not meant to be iframed; reduces clickjacking.

**29. Why is storing JWTs in persisted Redux / localStorage a risk?**  
Expected: any XSS in any MFE on the origin can steal the session. Federation increases the JS supply chain on that origin.

---

## D. React, routing, Vite

**30. Why splat routes like `/application/*`?**  
Expected: shell matches the prefix; remote owns nested routes.

**31. Why must remotes avoid creating a second `BrowserRouter` when hosted?**  
Expected: two routers desynchronize history. Assessment skips its own router on `cmodernize.com`.

**32. `dev` vs `devstart` — when do you use each?**  
Expected: `dev` = HMR. `devstart` = build + preview, more reliable federation `remoteEntry`. Preview does not hot-reload.

**33. What does Vite `base` and `server.origin` do for MFEs?**  
Expected: `base` prefixes asset URLs; `origin` makes dev asset URLs absolute to that MFE’s server so the shell can load them cross-port.

**34. How are SVGs imported?**  
Expected: `vite-plugin-svgr`, `?react` suffix; Jest maps those to mocks.

**35. Why pin dependency `overrides` in `package.json`?**  
Expected: CVE patches (lodash, braces, vite, ws, …) without waiting for every transitive bump.

---

## E. Testing and quality

**36. Why can’t Jest load `containerMFE/assessment-services` for real?**  
Expected: no federation runtime. `moduleNameMapper` points at `src/__mocks__`.

**37. What must a mock RTK mutation return in this codebase?**  
Expected: a tuple `[trigger, { isLoading }]`, trigger returns a thenable with `unwrap()`.

**38. How is `import.meta.env` handled in Jest?**  
Expected: AST transformer or mock-import-meta; otherwise CommonJS Jest throws.

**39. What coverage bar do most MFEs enforce?**  
Expected: 90% (Studio 70%). Coverage can fail CI even when tests pass.

**40. What does Sonar consume from the frontend pipeline?**  
Expected: `coverage/lcov.info` plus `sonar-project.properties`.

**41. What can Jest not prove about this architecture?**  
Expected: real remote loading, nginx fallbacks, cross-MFE navigation, singleton sharing. Need a federated smoke test.

**42. A test fails with `useFooMutation is not a function` after you added a hook. What did you forget?**  
Expected: update the remote mock (and often `vite-env.d.ts`).

---

## F. Domain and product flow

**43. Order the modernization journey.**  
Expected: login/context → inventory → scan → assess → recommend/approve → studio transform. Admin configures the rules of that journey.

**44. Which MFE owns scan launch? Which owns assessment reports? Which owns approvals?**  
Expected: Applications; Assessment App; Assessment RecommendationApp.

**45. Where do PPT assessment downloads get generated?**  
Expected: shell PPT modules exposed over federation; Assessment UI triggers them.

**46. What IDs scope list APIs after login?**  
Expected: tenant and selected portfolio (plus application/assessment ids on detail pages).

**47. Why do studio/assessment nginx configs raise proxy timeouts?**  
Expected: long-running scans, reports, transformations, uploads.

---

## G. Scenario / debugging (strong signal)

**48. User opens `/studio` and sees a loader forever. How do you debug?**  
Expected: shell running? studio `remoteEntry` 200? common/container entries? console federation errors? token present? studio built with matching shared versions?

**49. Works on localhost:3000, fails after deploy with 404 on `/assm-recom/assets/remoteEntry.js`.**  
Expected: Assessment image not deployed, wrong nginx alias, or shell env path mismatch.

**50. After deploy, some users still see old Assessment UI.**  
Expected: cached `remoteEntry.js` (up to ~60s) or a CDN ignoring cache headers. Hashed chunks alone are not the issue if the entry is stale.

**51. Remote page renders unstyled / missing table component.**  
Expected: Common MFE down or expose path wrong; CSS from remote not loaded (`cssCodeSplit` / relative assets).

**52. Infinite login redirect.**  
Expected: token not persisted, persist rehydrate race, 401 on a public endpoint mishandled, or clock skew on JWT `exp`.

**53. You need a new column on the assessment findings table and a new API field. Which repos change?**  
Expected: shell (API types/endpoint if new), assessment (UI), maybe common (table), root i18n if new labels.

**54. Candidate is asked to add Module Federation to a CRA app. What constraints from this project should they mention?**  
Expected: ESM build, singleton sharing, remoteEntry caching, CORS, relative asset URLs, TypeScript `declare module`, Jest mappers, independent deploys.

---

## H. Behavioral / handover

**55. You are leaving the team. What documentation must the next owner have?**  
Expected: repo map, federation contract, env vars, local boot order, deploy order, test/mocks, where APIs and translations live.

**56. A PR only changes Assessment UI but imports a hook that does not exist on production shell. What do you do as reviewer?**  
Expected: block merge or require coordinated shell release; check expose list and env compatibility.

**57. How would you onboard a developer in one day?**  
Expected: run all six MFEs, log in on :3000, trace one request from button → federated hook → RTK → API, run Jest in one remote, read federation config.

---

## Short oral exam (15 minutes)

1. Draw the shell and five remotes with ports.  
2. Explain one federated import from a report page.  
3. Explain 401 handling.  
4. Explain why Jest mocks `containerMFE`.  
5. Explain deploy order for a new expose.

If they can do those five from memory, they understand this frontend.
