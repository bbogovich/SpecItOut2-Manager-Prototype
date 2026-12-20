---
title: "Features: Correct"
def_version: 0.2.0
status: draft
updated: 2026-12-19
page_id: FEAT.COR
---

# Features: Correct

**App:** BuildItOut. **Stage:** Correct.

### F-COR-1 — Triage and diagnose bugs to the layer at fault

**Requires:** F-SUITE-1

**Problem.** A bug is fixed in the code even when the specification is what is wrong, so the fault returns.

**Change.** A bug is not fixed until someone has named the layer at fault with reasons.

**F-COR-1.UC-1 — Triage a bug**

**Actor:** PER-DEV

**Precondition:** A bug is at triage.

**Goal:** Confirm, prioritize and assign it.

**Outcome:** The bug is confirmed and in a work item, or rejected.

**F-COR-1.UC-2 — Record a diagnosis**

**Actor:** PER-DEV

**Precondition:** A confirmed bug has no diagnosis.

**Goal:** Name the layer at fault.

**Outcome:** The bug is diagnosed with its layer and analysis.

### F-COR-2 — Approve fixes and raise upstream corrections

**Requires:** F-SUITE-1

**Problem.** A fix for a bug caused by a wrong requirement either waits unnoticed or is made against the wrong text.

**Change.** The upstream correction is filed first, the bug waits visibly, and the fix is approved with a regression item.

**F-COR-2.UC-1 — Raise an upstream correction**

**Actor:** PER-DEV

**Precondition:** A bug is diagnosed to a layer above the code.

**Goal:** File the correction on that layer.

**Outcome:** The bug waits at spec-gap and cites the correction.

**F-COR-2.UC-2 — Approve a fix**

**Actor:** PER-DEV

**Precondition:** A fix is in review.

**Goal:** Approve the fix with its regression item.

**Outcome:** The fix is approved and the regression item exists.

## Revision history

| Version | Date | Change |
|---|---|---|
| 0.2.0 | 2026-12-19 | Page created |
