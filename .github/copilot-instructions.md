# CAS2 HDC – Home Detention Curfew accommodation UI – Copilot instructions

Express + TypeScript + Nunjucks (GOV.UK Frontend) app, built on the HMPPS TypeScript template. The backend is the shared CAS API (`hmpps-approved-premises-api`); this UI calls endpoints under `/cas2-hdc/**`. Trust these instructions and only search the codebase if something here is missing or wrong.

## Quick orientation

| Path | Purpose |
|---|---|
| `server/paths/api.ts` | **All** upstream CAS API paths (`static-path`). Other `server/paths/*` files are UI routes. |
| `server/data/*Client.ts` | The only code that calls the API, via `RestClient` (`config.apis.approvedPremises`). |
| `server/data/index.ts` | Client builders (`(token) => new XClient(token)`). |
| `server/services/` | Business logic; wired up in `server/services/index.ts`. |
| `server/controllers/`, `server/routes/` | Request handlers and route registration (with audit events). |
| `server/views/` | Nunjucks templates. Keep data shaping in `server/utils/`, not templates. |
| `server/form-pages/` | Multi-page application forms (decorator-defined pages). |
| `server/@types/shared/` | **Generated** API types – never edit by hand. |
| `server/@types/ui/` | Hand-written UI types. |
| `server/testutils/factories/` | fishery + faker test data factories. |
| `integration_tests/` | Cypress tests; wiremock stubs in `integration_tests/mockApis/`, registered in `cypress.config.ts`. |

## Adding or changing an API call

1. If the API changed, run `npm run generate-types` (pulls `/v3/api-docs/CAS2` from the dev API; pass a URL such as `http://localhost:8080/v3/api-docs/CAS2` to `script/generate-types` to use a local API). Commit the generated changes.
2. Add or reuse a path in `server/paths/api.ts`.
3. Add a method to the relevant `server/data/*Client.ts` and a Pact test in its `.test.ts` (`describeClient`).
4. Expose it through a service, then a controller/route and view.
5. Add a Cypress stub in `integration_tests/mockApis/` (and register new stub files in `cypress.config.ts`) if integration tests exercise it.

When **removing** an API call, remove all of these: client method + Pact test, `api.ts` path, Cypress stubs, factories/imports that become unused.

## Testing

- Client tests are Pact tests. `server/testutils/jest.setup.ts` validates every generated pact against the dev API OpenAPI spec (`CAS2`), so it **needs network access** and fails if the endpoint isn't deployed to dev yet.
- Unit tests sit next to the code (`*.test.ts`). Use factories from `server/testutils/factories` rather than inline fixtures.
- Integration tests need Docker (wiremock on port 9999) and run the app with `feature.env` on port 3007.

## Commands

```bash
npm run setup                     # npm ci + script allowlist (use after pulling lockfile changes)
npm run lint                      # eslint, zero warnings allowed (prettier enforced via eslint)
npm run lint:fix
npm run typecheck                 # tsc for app and integration_tests
npm test                          # jest; run one file with: npx jest path/to/file.test.ts
npm run test:integration       # Cypress against wiremock (needs Docker); `test:integration:ui` for interactive
npm run test:e2e:local          # Playwright (`e2e-tests/`) against a local ap-tools stack; `test:e2e` targets dev
```

Build: `npm run build` (sass + `tsc` + copy views – no esbuild). Dev server: `npm run start:dev` (tsc/sass/views watchers + nodemon). Run the full local stack (API, Postgres, Redis, wiremock) with `ap-tools` from `hmpps-approved-premises-tools`.

Before finishing a change, run `npm run lint`, `npm run typecheck` and the jest tests for touched files. If type or test errors mention missing modules or faker APIs, `node_modules` is stale: run `npm ci`.

## CAS2 HDC specific notes

- Not to be confused with `hmpps-community-accommodation-tier-2-bail-ui`, which is CAS2 (v2) and uses the `/cas2` API prefix. In `ap-tools` this service is `--cas2`.
- The Pact/OpenAPI check in `server/testutils/jest.setup.ts` uses `CAS2_API_SPEC_URL` if set (e.g. a locally running API), otherwise the dev spec.
- `npm run checks` (`script/checks`) and `npm run test:full` (`script/test`) wrap the common pre-push checks.
- Views are copied into `dist/` by the build. If a template change doesn't show up, re-run `npm run copy-views`.
- See `doc/` for the task list system and how-tos (e.g. removing old answers from an application).

## Conventions

- Node and npm versions come from `package.json` `engines` and `.node-version`.
- Branch from `main`. Commit titles normally start with the Jira key (e.g. `FM-1234 Add X` or `SAS-1234 Add X`).
- PRs use `.github/PULL_REQUEST_TEMPLATE.md` (Context, Changes in this PR, Screenshots, Release checklist).
- ESLint (shared `@ministryofjustice/eslint-config-hmpps`) failures are commonly prettier formatting, `lines-between-class-members` and unused imports. Use the lint fix script.
