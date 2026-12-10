# LeoHR

Internal web app for a single company's HR team: employee records, promotions, onboarding, and
promotion activities. **Angular 21** frontend (`leohr.client/`) + **.NET 10** ASP.NET Core API
(`LeoHR.Server/`). The user base is tiny — favour simple, readable code over abstraction and caching.

## Architecture

The backend follows **Vertical Slice Architecture**: one folder per feature under `Features/`, one
service per feature, thin controllers, DTO validation via `DataAnnotations`, cross-cutting code
behind interfaces in `Shared/`. Services return `Result`/`Result<T>` (FluentResults); controllers
call `.ToActionResult()`. Slices never reference each other: a slice reads other slices' tables straight
from `LeoHrDbContext` and writes to them only through the owning slice. Full guide and rationale:
[`LeoHR.Server/README.md`](LeoHR.Server/README.md); the enforced rules are in
[`CLAUDE.md`](CLAUDE.md).

### Data sources

- **`LeoHrDbContext`** — PostgreSQL (local Docker in dev): read/write, snake_case, EF migrations applied on startup.
- **Employee API** (`Shared/Employees/`, `EmployeeApi:BaseUrl` in `appsettings.{Environment}.json`) — the source of
  employee data, read over HTTP with a client-credentials token. LeoHR never writes to it.

`LeoHrDbContext.SaveChangesAsync` fills audit fields (`CreatedAt`/`CreatedById`/`UpdatedAt`/`UpdatedBy`)
for `BaseAuditableEntity` — never set them by hand. Enum columns use `HasConversion<string>()`, so a
new enum value needs no migration.

### Config, secrets, auth

`appsettings.{Environment}.json` is committed; `secrets.{Environment}.json` is gitignored and holds
the Employee API client secret and SMTP credentials (see "Set up secrets" below). Environments are **Test**
(local dev and the test server) and **Production**. Auth is OIDC against Leobit IdentityServer. The
authorization policies are defined in `LeoHR.Server/Shared/Extensions/Authentication/Policies.cs` and registered
in `Program.cs`; `Policies.Default` (signed in) is also the fallback, so an endpoint is public only with
`[AllowAnonymous]`.

## Domain model

### Activities and promotions

- **Activity** (`ActivityEntity`) — a catalogue entry an employee can complete for points toward a
  promotion. Has an `ActivityCategory`, a point value, and an `ActivityPeriod` (`WithinPeriod`) that
  decides which time window the completion must fall in: `SixMonths`, `TwelveMonths`, `OverallActive`
  (any time while active), or `OverallInLevel` (since the employee entered the current level).
- **EmployeeActivity** (`EmployeeActivityEntity`) — one activity attached to one employee. Status
  goes `Planned → SelfReported → Approved`. `PointsSnapshot` freezes the catalogue points at
  approval. May be linked to a `Promotion`. An activity edit with "Preserve history" on adds a new version of
  the activity: `Planned` and `SelfReported` records outside `Sent` promotions move to it,
  the rest keep the old version.
- **Promotion** (`PromotionEntity`) — an employee's move from one role/level to the next: a checklist
  of steps, a `Status` (`InProgress ⇄ Ready → Sent`),
  a `ReferenceDate` (set when it is sent), `IsDeleted` (a soft delete, see below), and `LevelStartDate` — a **snapshot** of when the employee
  entered the level, taken when the promotion is created and never moved afterwards. It reads its level's active
  promotion criteria, unless `PromotionCriteriaId` links it to an older version: a criteria edit with "Preserve
  history" on links the promotions using the old version to it before the new version replaces it.

### Automatic promotions

Every active employee keeps one open promotion toward the next level their technology has. A technology's
levels are its active promotion criteria (seniority + sub-level), so they differ per technology and HR changes
them in the admin UI; an employee with no configured level above their own gets no promotion until HR adds one.
`MissingPromotionsJob` creates missing promotions at startup and then daily; sending a promotion creates the
next one straight away. New promotions start `InProgress`. Employees whose `Profile` doesn't map to a
`Technology`, or whose seniority can't be read, are skipped. On the same run the job soft-deletes (`IsDeleted`)
the open promotion of every employee who is no longer active and deletes all its activities; a query filter
hides deleted promotions everywhere, and the promotion list and pending approvals show active employees only.
HR can still create a promotion by hand for an employee without an open one — one the job skipped, or after
deleting the automatic one.

### The activity window

An `OverallInLevel` activity counts toward a promotion only if its `AccomplishedOn` is on or after
that promotion's `LevelStartDate` and on or before its reference date
(`PromotionRules.GetValidApprovedActivities` / `PassesWindow`). `LevelStartDate` is snapshotted per
promotion precisely so a later promotion advancing the "level start" can't retroactively drop
activities out of an earlier one.

### Carry-over clones

When a promotion closes successfully with more approved points than required, the surplus is carried
onto the next promotion as **cloned** `EmployeeActivity` rows with `CarriedFromPromotionId` set.
These are per-promotion accounting artefacts, not activities the employee owns:

- They are excluded everywhere an employee's own activities are listed or edited — the filter is
  `CarriedFromPromotionId == null` (see `EmployeeActivitiesService`, `EmployeeActivityData`).
- When `MissingPromotionsJob` soft-deletes a leaver's promotion it deletes all its activities, clones included,
  so the `ON DELETE SET NULL` foreign key can't strip `CarriedFromPromotionId` and turn clones back into
  standalone activities.

**The same flag also marks adopted activities.** When a new promotion is created,
`PromotionActivitiesService.AdoptOrphanedAsync` moves the employee's pending (`SelfReported`) activities from a
finished promotion onto it and sets `CarriedFromPromotionId` to the old promotion, so the promotion page shows
them as carried (`PromotionMapper.IsCarriedOver`). These are real activities the employee owns, so:

- the `CarriedFromPromotionId == null` filter above hides them from the employee's own list as well;
- to exclude only clones, also check the status: a clone is always `Approved`, never `SelfReported` or `Planned`;
- don't refuse a write on the flag alone, or adopted activities are refused too. `RevertApprovalAsync` currently
  refuses any flagged row, so an adopted activity approved later can't be reverted.

## Prerequisites

- [.NET 10 SDK](https://dotnet.microsoft.com/download)
- [Node.js 20+](https://nodejs.org/)
- [Docker Desktop](https://www.docker.com/products/docker-desktop/)

## Getting started

### 1. Start the database

    docker-compose up -d

This starts a local PostgreSQL instance (port 5432) and pgAdmin (port 8080) for the LeoHR database. Data is persisted in a Docker volume so it survives restarts.

### 2. Install frontend dependencies

    cd leohr.client
    npm install

### 3. Set up secrets

Non-sensitive settings (`Logging`, `IdentityServer.Authority`, the LeoHR DB connection string) are stored in `appsettings.{Environment}.json` and committed to git.  
Sensitive values (the Employee API client secret, SMTP credentials, and the LeoHR connection string outside local dev) are stored in **`secrets.{Environment}.json`** files — these are **gitignored** and must be created manually.

#### Where to get credentials

Credentials are stored in the team password manager (TeamPass).  
If you don't have access, ask a teammate or the project lead.

#### Create the files

Copy the template and fill in the real values:

```powershell
Copy-Item LeoHR.Server\secrets.template.json LeoHR.Server\secrets.Test.json
Copy-Item LeoHR.Server\secrets.template.json LeoHR.Server\secrets.Production.json
```

Then open each file and fill in the real values (`secrets.template.json` shows every key):

```json
{
  "ConnectionStrings": { "LeoHr": "Host=...;Port=5432;Database=leohr;Username=...;Password=..." },
  "EmployeeApi": { "Auth": { "ClientSecret": "..." } },
  "Email": { "Credentials": { "Username": "...", "Password": "..." } }
}
```

The `LeoHr` connection string is already pre-configured in `appsettings.Test.json` and points to the local Docker container — no manual setup needed.

#### Verify the files are ignored by git

After creating the files, confirm they are not tracked:

```powershell
git status
```

`secrets.Test.json` and `secrets.Production.json` must **not** appear in the output.

### 4. Run (recommended — Visual Studio)

Open `LeoHR.slnx` in Visual Studio and press **F5**.

Visual Studio will:
1. Start the .NET backend on `https://localhost:7019`
2. Automatically start the Angular dev server on `https://localhost:5002`
3. Open the browser

### Run (manual — two terminals)

**Terminal 1 — backend:**

    cd LeoHR.Server
    dotnet run --launch-profile Test

**Terminal 2 — frontend:**

    cd leohr.client
    npm start

Then open `https://localhost:5002` in the browser.

## Environment summary

| Environment | `ASPNETCORE_ENVIRONMENT` | Identity Server | Employee API |
|---|---|---|---|
| Local dev / Test server | `Test` | test.identity.leobit.co | test.api.employee.leobit.co |
| Production | `Production` | identity.leobit.co | api.employee.leobit.co |

## Angular builds

| Command | Description |
|---|---|
| `ng serve` | Local dev (uses `environment.ts`) |
| `ng build` | Production build (uses `environment.prod.ts`) |
| `ng build --configuration=test` | Test build (uses `environment.test.ts`) |

