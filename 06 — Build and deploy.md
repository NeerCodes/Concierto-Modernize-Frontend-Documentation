# 06 — Build and deploy

## Vite production build

Each MFE builds independently:

```bash
pnpm run build -- --mode production
```

Shared build traits:

- `target: 'esnext'`, output format `es` (federation requires ESM).
- `modulePreload: false` so the shell does not guess remote chunk graphs.
- `cssCodeSplit: false` keeps remote CSS together.
- Hashed filenames: `assets/[name]-[hash].js`.
- `renderBuiltUrl: { relative: true }` so chunks loaded from another origin still find their assets.
- Root and Common split heavy vendors (`charts`, `reports` / `vendor`).

`build:private` mode drops `console`/`debugger` in some remotes and can strip legal comments.

Output is always `dist/`. Federation emits `dist/assets/remoteEntry.js` plus exposed chunks.

`scripts/build-fix.js` exists in several repos to clean `dist` and rebuild when federation caches go stale.

## Docker image

Every MFE has a two-stage Dockerfile:

1. **Build:** Amazon Linux hardened image → Node 20 → pnpm → `pnpm install --frozen-lockfile` → `pnpm run build -- --mode production`.
2. **Serve:** nginx, copy `default.conf`, copy `dist` into a path prefix.

| MFE | Files copied to | Container port |
| --- | --- | --- |
| Root | `/usr/share/nginx/html` | 3000 |
| Common | `/usr/share/nginx/html/common` | 9001 |
| Applications | `/usr/share/nginx/html/app-scan` | 9002 |
| Assessment | `/usr/share/nginx/html/assm-recom` | 9003 |
| Administration | `/usr/share/nginx/html/admin` | 9004 |
| Studio | `/usr/share/nginx/html/studio` | 9005 |

The path prefix is why production `remoteEntry` URLs look like `/assm-recom/assets/remoteEntry.js`. The shell env vars must match these prefixes.

Images are built from an internal ECR Amazon Linux base. Pipeline definitions are **not** stored in these frontend repos; look in the Azure DevOps project for the actual CI YAML.

## nginx behavior

### Shell (`root` `default.conf`, port 3000)

- `/health` → `200 ok` (load balancer probe).
- `remoteEntry.js` → JavaScript, `Cache-Control: max-age=60, must-revalidate`.
- Hashed assets → one-year `immutable` cache.
- SPA routes (`/application/`, `/assessment/`, `/studio/`, `/login`, …) → `try_files … /index.html`.
- Security headers: HSTS, `X-Frame-Options: DENY`, CSP on `/`.
- gzip for text, JS, CSS, SVG, JSON.
- `client_max_body_size 500M` and long proxy timeouts for large uploads / reports.

### Remotes

Remotes serve their own assets under `/<prefix>/assets/` (via `alias`) and **proxy HTML navigations** (`/application/`, `/assessment/`, `/studio/`, …) to the shell. That way a user who hits a remote container URL still receives the shell `index.html`, which then loads remotes.

Most remotes proxy those navigations to `172.17.0.1:3000`. Studio’s `default.conf` currently proxies `/studio/` to `172.17.0.1:95` — confirm that mapping in the target environment.

Assessment uses stricter `remoteEntry.js` caching (`no-store`) than the others (`max-age=60`). After an Assessment deploy, clients should pick up the new entry quickly.

nginx configs in these repos do **not** set `Access-Control-Allow-*`. Local federation relies on Vite `cors: true`. Production assumes same-site path prefixes behind one public host.

## Deploy order and compatibility

Because remotes import shell exposes:

1. Deploy **shell** first when you add a new expose or RTK hook.
2. Deploy **common** first when you add a shared component export.
3. Deploy the **feature remote** after its dependencies.
4. If you remove or rename an expose, deploy remotes first (or ship a compatibility re-export).

`remoteEntry.js` short cache means browsers may keep the previous entry for up to a minute (Assessment: immediately stale). Hashed chunks can stay cached; that is safe because names change when content changes.

## Environment injection

Vite inlines `import.meta.env.VITE_*` at **build** time. Docker builds run `pnpm run build -- --mode production`. This checkout only has `.env` (no `.env.production`), so whatever `.env` is present in the build context is what gets baked in. CI may inject a different env file that is not committed.

Do not expect to change `VITE_MODERNIZE_HOST` by restarting nginx; rebuild the image.

## Health and operations

- Probe `GET /health` on each container.
- A shell that is up but remotes that are down yields a working login page and broken feature tabs.
- Large assessment / studio operations rely on nginx `proxy_read_timeout` of 1800s on shell, assessment, and studio.

## Related documents

- Federation URLs: [02-architecture-and-mfe.md](02-architecture-and-mfe.md)
- Local preview: [05-local-development.md](05-local-development.md)
