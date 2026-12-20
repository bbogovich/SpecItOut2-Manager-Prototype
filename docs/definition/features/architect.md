---
title: "Features: Architect bridge"
def_version: 0.2.0
status: draft
updated: 2026-12-19
page_id: FEAT.ARC
---

# Features: Architect bridge

**App:** ArchItOut. **Stage:** Architect.

### F-ARC-1 — Give the verdict and allocation

**Requires:** F-SUITE-1

**Problem.** Designs reach the Product Owner before anyone has asked whether they can be built.

**Change.** The architect's verdict comes first and is recorded; the design then waits for the Product Owner.

**F-ARC-1.UC-1 — Work the architect queue**

**Actor:** PER-ARC

**Precondition:** Items exist that wait on the architect.

**Goal:** See what waits and pick the next.

**Outcome:** The architect knows what to do next.

**F-ARC-1.UC-2 — Give a verdict and allocation**

**Actor:** PER-ARC

**Precondition:** A design awaits a verdict.

**Goal:** Judge feasibility and allocate components.

**Outcome:** The verdict is recorded and the design moves on.

### F-ARC-2 — Architect review of flagged features

**Requires:** F-ARC-1

**Problem.** Requirements derived from a feature can break the architecture before anyone notices.

**Change.** The architect reviews the impact before specification starts and approves the requirements together with the architecture change.

**F-ARC-2.UC-1 — Run the architect review**

**Actor:** PER-ARC

**Precondition:** A feature is flagged for architect review.

**Goal:** Start the review.

**Outcome:** An impact analysis exists.

**F-ARC-2.UC-2 — Review the impact summary**

**Actor:** PER-ARC

**Precondition:** The impact analysis has run.

**Goal:** Judge whether the architecture holds.

**Outcome:** The architect knows what to fix or approve.

**F-ARC-2.UC-3 — Approve or send feedback**

**Actor:** PER-ARC

**Precondition:** The impact summary has been read.

**Goal:** Decide.

**Outcome:** The requirements are approved or returned.

### F-ARC-3 — Architecture items and the upstream watch

**Requires:** F-ARC-1

**Problem.** Architecture drifts when upstream changes go unseen and when spec-ready is declared on faith.

**Change.** Drafts, a watch since the last look, and a spec-ready declaration that checks each target.

**F-ARC-3.UC-1 — Edit architecture items**

**Actor:** PER-ARC

**Precondition:** An architecture item needs a change.

**Goal:** Change an item as a draft and record it.

**Outcome:** The item is recorded.

**F-ARC-3.UC-2 — Watch upstream**

**Actor:** PER-ARC

**Precondition:** The architect has looked before.

**Goal:** See what changed since.

**Outcome:** The watch pointer moves.

**F-ARC-3.UC-3 — Declare spec-ready**

**Actor:** PER-ARC

**Precondition:** Requirements are applied in the targets.

**Goal:** Declare ready per target.

**Outcome:** Spec-ready is recorded.

## Revision history

| Version | Date | Change |
|---|---|---|
| 0.2.0 | 2026-12-19 | Page created |
