---
paths:
  - "LeoHR.Server/Shared/Email/**"
  - "LeoHR.Server/Features/Notifications/**"
---

# Manager recipients are resolved by id

The Employee API returns `managerId` and `hrManagerId`; it matches the manager's name itself and leaves the id
empty when the name is ambiguous. LeoHR uses the ids only (`EmployeeJson` → `ApiEmployee` → `EmployeeRef`).
Names are kept for display, filters and the promotion's `HrManager` snapshot — never match a person by name.

- `EmailService` resolves the HR manager, the project manager and their managers through
  `IEmployeeLookup.GetByIdAsync`, which returns active employees only. No id, or a manager who has left → that
  role is dropped with the warning `Email {TemplateId} for employee {EmployeeId} is sent without {Role}`.
- If no To recipient is left, the send fails with a `BusinessRuleError` (400).
- Known gap: a renamed manager is still missed, because the HR spreadsheet behind the Employee API keeps the old
  name, so the API can't fill the id.
