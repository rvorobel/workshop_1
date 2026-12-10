---
paths:
  - "LeoHR.Server/Features/OnboardingFlows/**"
  - "LeoHR.Server/Features/OnboardingSettings/**"
  - "leohr.client/src/app/onboarding/**"
---

# Flow warnings come from one place

Everything that says "this flow needs attention" uses `FlowWarnings.Build(flow, isCompleted, context)` with the
context from `OnboardingFlowData.LoadWarningContext()`:

- the flow list and detail (`warnings` on `OnboardingFlowDto`, via `OnboardingFlowMapper`);
- the banner and row icons on the Flows page, which read that same `warnings` array;
- the count in Onboarding Settings, through `IOnboardingFlowWarnings.CountFlowsWithWarningsAsync`
  (implemented by `OnboardingFlowWarningsService`).

Never count warnings with a separate query: it drifts from `FlowWarnings.Build` and the numbers disagree.
When the Employee API fails, `LoadWarningContext` logs a warning and returns an empty context: flows still load, with no warnings at all.
