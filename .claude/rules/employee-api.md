---
paths:
  - "LeoHR.Server/Shared/Employees/**"
  - "LeoHR.Server/Features/**/*Service.cs"
---

# Employee API list is cached

`EmployeeApiClient.GetAllAsync` returns the whole employee list. With the `EmployeeDataCache` feature flag on
(`appsettings.json`, so Production) it is cached in `IMemoryCache` for `EmployeeApi:CacheExpirationMinutes`,
refreshed in the background by `EmployeeCacheRefresher` at half that interval, and a stale copy is kept 12 hours
and served (with a warning) when a fetch fails. Test and Development turn the flag off: the list is then fetched
once per request (the client is scoped).

- Calling `GetAllAsync` (or an `IEmployeeLookup` method) several times in one request is cheap. Don't thread an
  already fetched list through services to save a call.
- `GetByIdAsync` returns `null` both for an unknown id and when the API is unreachable with no cached copy.
- `IEmployeeLookup` methods return active employees only, except `GetNamesByIdsAsync` and
  `GetActiveFlagsByIdAsync`, which include leavers for history screens.
