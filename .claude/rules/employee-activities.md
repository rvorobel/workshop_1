---
paths:
  - "LeoHR.Server/Features/EmployeeActivities/**"
  - "LeoHR.Server/Features/Promotions/**"
---

# `CarriedFromPromotionId` has two writers

`EmployeeActivityEntity.CarriedFromPromotionId` is set by two methods of `PromotionActivitiesService`, and the
comments at the read sites only describe the first:

- **Carry-over clone** (`AddCarryOverAsync`): surplus points copied onto the next promotion as a new row, always
  `Approved`.
- **Adopted pending activity** (`AdoptOrphanedAsync`): a `SelfReported` activity moved from a finished promotion to
  the new one. The flag is set so the promotion page shows it as carried (`PromotionMapper.IsCarriedOver`).

So:

- A read that filters `CarriedFromPromotionId == null` (the employee's own list in `EmployeeActivitiesService`,
  `EmployeeActivityData`) hides adopted activities as well as clones.
- To exclude only clones, check the status too: a clone is never `SelfReported` or `Planned`.
- Don't block a write on the flag alone; that blocks adopted activities. (`RevertApprovalAsync` refuses any flagged
  row.)
