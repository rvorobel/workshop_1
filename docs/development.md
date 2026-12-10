# Tests, CI and upgrades

## Test suites

| Suite | Where | Run all | Run one |
|---|---|---|---|
| Backend integration tests | `LeoHR.Server.IntegrationTests/` | `dotnet test LeoHR.Server.IntegrationTests -p:ShouldRunNpmInstall=false` | add `--filter "FullyQualifiedName~<ClassOrMethod>"` |
| Frontend unit tests (Vitest via `@angular/build:unit-test`) | `leohr.client/src/**/*.spec.ts` | `npm test -- --watch=false` (in `leohr.client/`) | `npx ng test --watch=false --include <path/to/file.spec.ts>` |
| End-to-end (Playwright) | `e2e/` | see `e2e/README.md` | `npx playwright test <file>` (in `e2e/`) |

- Plain `npm test` starts a watcher that never exits; always pass `--watch=false` outside an interactive session.
- The integration tests start their own Postgres with Testcontainers, so they need Docker running. When
  `LEOHR_TEST_CONNECTION_STRING` is set, `LeoHrApiFactory` uses that database instead.
- `-p:ShouldRunNpmInstall=false` stops the client `.esproj` from running `npm install` during a backend build.
- The e2e tests run against the deployed Test environment with a saved login session, not against a local build.

## Frontend checks that fail on a clean checkout

- `npm run format:check` fails on a clean checkout: on Windows with `core.autocrlf=true` almost every file fails on
  line endings, and about 15 files are unformatted regardless. Check only the files you changed:
  `npx prettier --check <files>`.
- `npm run lint` passes with 0 errors and about 50 existing warnings. Don't add new ones.

## CI (`.gitlab-ci.yml`)

- `develop` → build + deploy to Test (automatic). `master` → build + deploy to Production (manual gate).
- The build runs `dotnet format --verify-no-changes`; a formatting difference fails it. CI doesn't run the frontend
  lint or format check.
- The `integration-test` job runs on every MR, `develop` and `master`, against a `postgres:16` job service, because
  the runners can't run Docker inside a job. The MR is the gate: the Test deploy doesn't wait for the job, the
  Production deploy does.
- The job has no `retry:`, so a flaky test fails the pipeline instead of hiding.
- Don't switch it to Docker-in-Docker or a mounted Docker socket: both need a runner admin change and give every
  job control of the host.

## Upgrading .NET

Move `Npgsql.EntityFrameworkCore.PostgreSQL`, `EFCore.NamingConventions` and `Microsoft.EntityFrameworkCore.Tools`
to the matching major version in the same change. A C# version ahead of EF Core breaks queries at run time with no
build warning: C# 14 binds `array.Contains(x)` to the span overload, which EF Core 9 can't translate.
