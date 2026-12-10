---
paths:
  - "LeoHR.Server/Features/EmployeeActivities/**"
  - "LeoHR.Server/Features/Promotions/**"
---

# `CarriedFromPromotionId` has two meanings

Before changing code that reads or writes `EmployeeActivityEntity.CarriedFromPromotionId`, read `README.md` →
"Carry-over clones". The flag marks both carry-over clones and adopted pending activities, and the comments at the
read sites describe only the clones.
