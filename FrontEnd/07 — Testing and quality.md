# 07 — Testing and quality

## Test stack

| Tool | Role |
| --- | --- |
| Jest 29 or 30 | Runner |
| `jest-environment-jsdom` | Browser-like DOM |
| ts-jest | Transform TypeScript / TSX |
| babel-jest | Transform ESM packages such as `react-router` v8 |
| `@testing-library/react` | Render components |
| `@testing-library/user-event` | Clicks, typing |
| `@testing-library/jest-dom` | DOM matchers |
| identity-obj-proxy / file mocks | CSS and static assets |

Vitest appears in some `devDependencies` (root, studio) but the **scripts and configs that gate the repos are Jest**.

Test file counts in this workspace (`.test.ts(x)` / `.spec.ts(x)`):

| MFE | Test files |
| --- | --- |
| Root | 435 |
| Assessment | 425 |
| Studio | 355 |
| Applications | 178 |
| Administration | 161 |
| Common | 159 |
| **Total** | **1713** |

Tests live next to source (`Component.test.tsx`) or under `__tests__/`.

## Commands

```bash
pnpm test                  # watch or single run depending on repo defaults
pnpm run test:watch
pnpm run test:coverage
pnpm run test:ci           # where defined (root, common, studio)
```

Applications uses `jest.config.coverage.js` for `test:coverage`. Assessment also has `jest.config.recommendation.js` for a recommendation-focused coverage slice.

## Coverage thresholds

| MFE | Global threshold |
| --- | --- |
| Root | statements 90%, lines 90% |
| Applications | 90% branches/functions/lines/statements (`test:coverage` config uses 70%) |
| Assessment | 90% all four |
| Administration | 90% all four, with per-file overrides |
| Common | 90% all four |
| Studio | 70% all four, with per-file overrides |

Coverage reporters are typically `lcovonly`, `json-summary`, `text-summary` so Sonar can read `coverage/lcov.info`.

Root excludes some trees from coverage collection (`src/component/agent/**`, dashboard, services) via `jest.coverage-excludes.json` alignment with Sonar. Read `jest.config.js` before assuming a folder is gated.

## Why federation mocks exist

Jest cannot load `remoteEntry.js`. Every federated import is rewritten in `moduleNameMapper`:

```js
'^containerMFE/(.*)$': '<rootDir>/src/__mocks__/containerMFE/$1.js',
'^commonMFE/(.*)$': '<rootDir>/src/__mocks__/commonMFE/$1.js',
'^application/App$': '<rootDir>/src/__mocks__/applicationApp.ts',
```

Shell tests stub remote apps (`assessmentApp.ts`, `studioMFEApp.ts`, …). Remote tests stub shell services with fake RTK hooks:

```js
const createMock = (data = {}) => {
  const fn = jest.fn(() => {
    const result = { data, status: 'SUCCESS', ... };
    const promise = Promise.resolve(result);
    return {
      then: promise.then.bind(promise),
      unwrap: jest.fn(() => Promise.resolve(result)),
    };
  });
  return [fn, { isLoading: false }];
};
```

That matches production call sites that use either `await hook().unwrap()` or treat the return value as a thenable.

When you add `useNewThingMutation` to the shell, add the same export to the remote mock or tests fail with `is not a function`.

## `import.meta.env` in Jest

Vite code reads `import.meta.env`. Jest runs CommonJS. Each repo solves this differently:

- ts-jest AST transformer (`src/__mocks__/import-meta-transform.cjs`)
- `ts-jest-mock-import-meta` (Applications)
- custom transformer (Common Header)

If a new file uses `import.meta` and tests explode with `Cannot use 'import.meta' outside a module`, the transformer is not applied to that path.

## Typical component test shape

```tsx
jest.mock('containerMFE/assessment-services', () => ({
  useGetVersionUpgradeDashboardDataMutation: () => [
    jest.fn(() => ({ unwrap: () => Promise.resolve({ data: [] }) })),
    { isLoading: false },
  ],
}));

render(
  <Provider store={store}>
    <MemoryRouter>
      <VersionUpgrade />
    </MemoryRouter>
  </Provider>,
);

expect(await screen.findByText('...')).toBeInTheDocument();
```

Prefer Testing Library queries (`getByRole`, `findByText`) over implementation details. Mock network at the hook boundary, not with a live backend.

## What is not covered by Jest

- Real Module Federation loading
- nginx / Docker
- Cross-MFE navigation in a browser
- Visual regression (Storybook exists for Common and Studio, Chromatic addon is present, but Jest is the merge gate)

Manual federated testing on `localhost:3000` is still required for expose/path changes.

## ESLint

Flat config (`eslint.config.js`) in every MFE:

- `@eslint/js` recommended
- `typescript-eslint` recommended
- `eslint-plugin-react-hooks`
- `eslint-plugin-react-refresh`
- Studio / Common also lint Storybook files

Only Common defines `"lint": "eslint ."` in `package.json`. Other repos still contain the config for editor / pipeline use. Run `pnpm exec eslint .` if the script is missing.

## Prettier

`.prettierrc.json`: 4-space indent, single quotes, trailing commas, import sorting (`@trivago/prettier-plugin-sort-imports` + `prettier-plugin-organize-imports`). `pnpm run format` writes the tree.

## SonarQube

Each repo has `sonar-project.properties`:

- `sonar.sources=src`
- tests identified by `*.test.ts(x)` and `__tests__`
- coverage from `coverage/lcov.info`
- exclusions for mocks, stories, entry files, declaration files

CI is expected to run Jest coverage, then the Sonar scanner. Pipeline YAML is outside these repos. Studio currently has **no** `sonar-project.properties` in this checkout; the other five MFEs do.

Root Jest maps `studio/App`, but the runtime import is `studioMFE/App`. If a shell test starts loading the real studio expose, fix that mapper first.

## Storybook

- Common: `pnpm run storybook` on port 6006 — design-system workshop.
- Studio: Storybook 9 for studio components.
- Assessment lists Storybook packages; confirm scripts before relying on them.

## Quality workflow for a pull request

```text
1. pnpm run format
2. pnpm exec eslint .
3. pnpm test
4. pnpm run test:coverage   # must clear thresholds
5. Federated smoke test on localhost:3000 if federation contracts changed
6. PR into the MFE repo (and sibling repos if the contract changed)
```

## Related documents

- How to add a test: [09-developer-handbook.md](09-developer-handbook.md)
- Interview questions on testing: [10-interview-questions.md](10-interview-questions.md)
