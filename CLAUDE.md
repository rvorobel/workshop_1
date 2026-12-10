# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

LeoHR is an internal web app for HR staff (employee records, promotions, onboarding, activities).
**Frontend:** Angular 21 (`leohr.client/`). **Backend:** ASP.NET Core Web API, .NET 10 / C# 14 (`LeoHR.Server/`).
The user base is tiny — a single company's HR team. **Don't over-engineer:** no high-load caching, no
premature abstraction. Simple, readable code wins.

## Read when…

| Read | When |
|---|---|
| `README.md` | setting up, or working on the domain (promotions, activity windows, carry-over) |
| `LeoHR.Server/README.md` | adding a backend feature or use case; error handling (§11); calls from other apps |
| `docs/development.md` | running or adding tests, changing CI, upgrading .NET or EF Core |
| `e2e/README.md` | working on the Playwright tests |
| `.claude/rules/*.md` | loaded automatically for the files they cover |

## Commands

```bash
docker-compose up -d                                   # Postgres (5432) + pgAdmin (8080)
cd LeoHR.Server && dotnet run --launch-profile Test    # backend on https://localhost:7019
cd leohr.client && npm start                           # frontend on https://localhost:5002
```

Or open `LeoHR.slnx` in Visual Studio and press F5. The Angular dev server proxies `/api` to the backend and the
token endpoints under `/connect/*` to the identity server (`src/proxy.conf.js`); run alone, it proxies `/api` to the
deployed Test API.

```bash
dotnet build LeoHR.Server/LeoHR.Server.csproj                                         # a warning fails the build
dotnet format LeoHR.Server/LeoHR.Server.csproj --verify-no-changes --severity warn   # CI enforces this
dotnet ef migrations add <Name> --project LeoHR.Server                               # design-time via LeoHrDbContextFactory
dotnet test LeoHR.Server.IntegrationTests -p:ShouldRunNpmInstall=false                # needs Docker; one test: --filter
```

```bash
npm install                          # CI uses: npm ci --legacy-peer-deps
npm run lint                         # 0 errors expected; ~50 existing warnings
npx prettier --check <changed files> # npm run format:check fails on a clean checkout, see docs/development.md
npm test -- --watch=false            # plain `npm test` never exits; one file: npx ng test --watch=false --include <file>
npm run build                        # add -- --configuration=test for the Test build
```

Migrations are applied on startup (`db.Database.MigrateAsync()` in `Program.cs`); seed data lives in migrations
(rule 9). A husky `pre-commit` hook runs `lint-staged` (prettier + `eslint --fix` on staged files).

## Definition of done

Run the checks for what you changed and report each command with its result. If one can't run (no Docker, no
network), say so and why; never report a check you didn't run.

- **Backend:** `dotnet build`, `dotnet format --verify-no-changes`, and the integration tests for the area you
  touched (add or update one when behaviour changes).
- **Frontend:** `npm run lint` with no new warnings, `npx prettier --check` on the changed files,
  `npm test -- --watch=false`, `npm run build`.
- **Docs:** when a change makes a rule or doc line wrong, fix it in the same change; delete wrong lines rather than
  marking them outdated.

## Architecture at a glance

- **Data:** one database, PostgreSQL via `LeoHrDbContext` (snake_case, EF migrations). Employee data comes from
  the Employee API (`Shared/Employees/`), never from a database. Enum columns are stored as strings, so a new enum
  value needs no migration.
- **Config:** `appsettings.{Environment}.json` is committed; `secrets.{Environment}.json` is gitignored (Employee
  API secret, SMTP credentials) — copy `secrets.template.json`. Environments: **Test** (local dev and the test
  server) and **Production**.
- **Auth:** OIDC against Leobit IdentityServer; `angular-oauth2-oidc` on the client, JwtBearer on the server. The
  policies are in `Shared/Extensions/Authentication/Policies.cs`; `Policies.Default` (signed in) is the fallback,
  so an endpoint without its own policy still requires sign-in. Pick the narrowest existing policy.
- **Deployment:** `dotnet publish` runs the Angular build and serves the SPA and `/api` from one ASP.NET process
  (Nginx on EC2). `develop` deploys to Test, `master` to Production — see `docs/development.md`.

### Frontend

- **NgModule-based**, not standalone: components declare `standalone: false`. This overrides the "standalone
  always" guidance in the `angular21-best-practices` skill — do **not** convert to standalone components.
- Feature folders under `src/app/<feature>/` (`components/`, `services/`, `models/`, `<feature>.module.ts`,
  `<feature>-routing.module.ts`); app-wide singletons in `src/app/core/`; reusable UI in `src/app/shared/`.
- `inject()`, `signal()`/`computed()`, `ChangeDetectionStrategy.OnPush`, `takeUntilDestroyed`, RxJS streams over
  imperative code; `input()`/`output()`/`model()` instead of decorators; `effect()` only for an unavoidable side
  effect. Built-in control flow only — `*ngIf`/`*ngFor` are lint errors; don't import `CommonModule`.
- Another feature module's service is called only to read; changes go through the owning feature.
- Tailwind v4 utilities in templates; colors as CSS variables in `:root` (`styles.css`); component CSS only when
  unavoidable.

---

# LeoHR — Architecture Rules

Backend follows **Vertical Slice Architecture (VSA)** with plain controllers and **one service per feature**. No MediatR, no FluentValidation (use `DataAnnotations`), no CQRS, no per-use-case handler classes, no repository pattern. Full guide: `LeoHR.Server/README.md`.

```
LeoHR.Server/
  Features/<FeatureName>/        ← controller, I<FeatureName>Service, <FeatureName>Service, Dto/
  Shared/<Concern>/              ← cross-feature services and types used by 2+ slices
  Models/Entities/               ← EF Core entities (shared across slices)
```

1. **One feature = one folder** under `Features/`: controller, `I<Feature>Service`, `<Feature>Service`, `Dto/`. A new use case is a new method on that service, not a new class.
2. **Thin controllers:** one action = one service call, no business logic. Validate DTOs with `DataAnnotations`.
3. **Slices never reference each other** — not directly, and not through a `Shared/` interface resolved to another slice's main service.
   - Read another slice's tables straight from `LeoHrDbContext` (`.AsNoTracking()` unless attached to an entity you save).
   - Write only your own entities. A write to another slice goes through a `Shared/` interface on a dedicated `<Purpose>Service` in the owning slice (e.g. `IPromotionActivities` → `PromotionActivitiesService`); wrap both saves in a transaction when they must land together.
   - Fix a violation in the MR that meets it.
4. **`Shared/`** holds cross-cutting infra (DbContext, email, auth, Employee API) and types used by 2+ slices. Entities live in `Models/Entities/`.
5. **Register in `Program.cs`** as `AddScoped<IXxx, XxxService>()`. Never forward a `Shared/` interface with `GetRequiredService<…Service>()`.
6. **Results, not exceptions:** services return `Result`/`Result<T>`; controllers call `.ToActionResult()`. Which error gives which status code (409 is for duplicates only): `LeoHR.Server/README.md` §11.
7. **Audited entities inherit `BaseAuditableEntity`**; `SaveChangesAsync` fills its fields — never set them by hand.
8. **Comments:** one line for a non-obvious *why*. Never describe UI behaviour.
9. **HR-editable seed data** goes in raw SQL in a migration's `Up()`, not `HasData` (a later seed change overwrites HR's edits). `HasData` is only for read-only lists.
10. **API timestamps are UTC `DateTime`:** a moment in time (`CreatedAt`, `DoneAt`) is a `DateTime` in UTC (ISO 8601 with `Z`); the client converts it to local time for display. A calendar day with no time of day (a start date, a due date) is a `DateOnly` (`"2026-11-19"`), never shifted to local time — as midnight UTC it shows as the day before west of UTC.
11. **Growing lists are paged:** an endpoint over a list that keeps growing (employees, promotions) takes a filter model derived from `BaseFilterModel` (`PageNumber`, `PageSize`) `[FromQuery]` and returns `PagedResult<T>` (`Shared/Models/Filter/`). A list that stays short returns a plain `List<T>`: one bounded by a parent record (the flows of one onboarding type), by a fixed date window (flows starting in the next 7 days), or a work queue that empties as HR acts on it (overdue evaluations).
12. **"Today" comes from the browser:** an endpoint that filters or counts relative to today (Overdue, Due today) takes the client's local date as a required `[FromQuery, BindRequired] DateOnly today`. The server runs in UTC, so its own date disagrees with the page's status pills for a few hours after local midnight. `OnboardingTaskFilterModel.Today` is optional and falls back to the UTC date; don't copy that fallback.
13. **Employee data is personal data (GDPR):** never put names or emails in logs or error messages; treat logging, exports and new endpoints as sensitive; flag any change that widens who can see employee data.
